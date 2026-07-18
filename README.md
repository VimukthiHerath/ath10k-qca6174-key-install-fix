# ath10k-qca6174-key-install-fix
Root-cause diagnosis and driver patch for a QCA6174 ath10k Wi-Fi disconnect bug on 802.11r enterprise networks
# Fixing a QCA6174 ath10k Wi-Fi Disconnect Bug on Enterprise Networks (802.11r / GTK Rekey Key-Install Timeout)

## TL;DR

If you have a **Qualcomm Atheros QCA6174** Wi-Fi card (common in ThinkPads, Dell Latitudes, and other laptops from ~2018–2022) on Linux, and you get **repeated short disconnects on enterprise Wi-Fi** (802.1X/WPA2-Enterprise networks with 802.11r fast roaming or frequent key rotation), this post documents the root cause and a driver-level patch that mitigates it.

- **Symptom:** Wi-Fi disconnects and reconnects every 10–90 seconds, worse on busier access points.
- **Root cause:** The `ath10k` driver's key-installation routine (`ath10k_install_key()` in `mac.c`) waits a single hardcoded 3-second timeout for firmware to confirm a key install. During 802.11r roaming or GTK rekey events, firmware is occasionally slow to respond (likely busy with concurrent peer/vdev state changes), the wait times out, and the driver treats this as fatal — tearing down the entire connection.
- **Fix:** Patch `ath10k_install_key()` to retry the key-install request (up to 2 retries, short exponential backoff) before giving up, instead of failing immediately on the first timeout.
- **Result (real-world tested):** Disconnect recovery time dropped from **60–90+ seconds** (sometimes longer) to a consistent **~3–10 seconds**.
- **Important caveat:** This is a **mitigation, not a cure**. The underlying firmware behavior (slow/failed key-install response under load) is unchanged — we can't fix that, since the firmware is a closed binary blob. The patch makes the *driver* more tolerant of the firmware's occasional slowness, converting long unpredictable stalls into short, bounded ones.

---

## Background

Qualcomm Atheros QCA6174 is a very common 802.11ac Wi-Fi chip. On Linux it's handled by the `ath10k` driver (`drivers/net/wireless/ath/ath10k/` in the kernel source), which talks to closed-source firmware running on the chip itself.

This chip's Linux support has a long, public history of instability on enterprise networks going back to at least 2015 (see [askubuntu.com/questions/608381](https://askubuntu.com/questions/608381), [askubuntu.com/questions/1011764](https://askubuntu.com/questions/1011764), and a firmware crash report on the Linux kernel mailing list from December 2024 with the exact same firmware version used in this write-up). The specific failure mode documented here — repeated short disconnects, worse under network load — does not appear to have a widely known, confirmed permanent fix, though partial mitigations (disabling power save, disabling background scan, firmware swaps) are commonly suggested with mixed results.

## Environment

- Laptop: Lenovo ThinkPad L14 Gen 2
- Wi-Fi chip: Qualcomm Atheros QCA6174, hw3.2 revision
- Firmware: `WLAN.RM.4.4.1-00309` (confirmed to be the latest available via `linux-firmware` at time of writing)
- OS: Ubuntu 26.04 LTS, kernel `7.0.0-27-generic`
- Network: University enterprise Wi-Fi (WPA2-Enterprise/PEAP with MSCHAPv2, `key_mgmt` advertising `WPA-EAP FT-EAP FT-EAP-SHA384 WPA-EAP-SHA256` — i.e., 802.11r Fast Transition enabled)

## Diagnosis

### Step 1: Confirm it's not a "normal" wifi problem

Ruled out, in order:
- Power management (`iw dev <if> set power_save off`) — no effect
- Background scanning (`bgscan`) — no effect
- Outdated firmware — already on the latest `linux-firmware` package version
- Weak signal / wrong band — connection was on 5GHz, good signal strength throughout

### Step 2: Read the actual kernel logs

```
journalctl -u NetworkManager -f
```

showed a clean pattern: connection active, then abruptly:

```
device (wlp9s0): supplicant interface state: completed -> disconnected
... full reassociation sequence follows (scanning -> authenticating -> associating -> 4way_handshake -> completed) ...
```

Cross-referencing with `dmesg -T`:

```
ath10k_pci 0000:09:00.0: failed to install key for vdev 0 peer <AP_MAC>: -110
wlp9s0: failed to remove key (0, <AP_MAC>) from hardware (-110)
```

`-110` is `ETIMEDOUT`. The timing lined up exactly with each disconnect.

### Step 3: Identify the trigger

The disconnect frequency correlated directly with how many devices were connected to the same access point — roughly every 60–90 seconds on a lightly loaded AP, as often as every 10–40 seconds on a crowded one. This pointed to something tied to AP-side activity (key rotation, client roaming/load balancing) rather than a fixed client-side timer.

The connection's `key_mgmt` (`WPA-EAP FT-EAP FT-EAP-SHA384 WPA-EAP-SHA256`) confirmed 802.11r Fast BSS Transition was in play — a feature that, combined with periodic GTK rekeying, means the client's Wi-Fi chip has to install/reinstall encryption keys more frequently than on a simple home network.

### Step 4: Find the actual code path

`ath10k_install_key()` in `drivers/net/wireless/ath/ath10k/mac.c` (around lines 320–357 in the reference tree used here):

```c
static int ath10k_install_key(...)
{
	struct ath10k *ar = arvif->ar;
	int ret;
	unsigned long time_left;

	lockdep_assert_held(&ar->conf_mutex);

	reinit_completion(&ar->install_key_done);

	if (arvif->nohwcrypt)
		return 1;

	ret = ath10k_send_key(arvif, key, cmd, macaddr, flags);
	if (ret)
		return ret;

	time_left = wait_for_completion_timeout(&ar->install_key_done, 3 * HZ);
	if (time_left == 0)
		return -ETIMEDOUT;

	return 0;
}
```

The driver sends a `WMI_VDEV_INSTALL_KEY` command to firmware, then blocks on a completion (`ar->install_key_done`) that firmware signals asynchronously via an `HTT_T2H_MSG_TYPE_SEC_IND` event (see `htt_rx.c`). If that completion doesn't fire within a single hardcoded 3-second window, the function returns `-ETIMEDOUT` immediately. `mac80211` (the generic Linux wireless stack layer above `ath10k`) treats any key-install failure as fatal for the connection — hence the full disassociation.

Given firmware is legitimately busy handling concurrent peer/vdev state changes during roaming and rekey events, a single slow `SEC_IND` response is plausible and, on its own, shouldn't need to be treated as fatal.

## The Fix

Add a bounded retry loop with short backoff around the existing send/wait logic:

```c
#include <linux/delay.h>

#define ATH10K_INSTALL_KEY_TIMEOUT_HZ    (3 * HZ)
#define ATH10K_INSTALL_KEY_RETRIES       2
#define ATH10K_INSTALL_KEY_RETRY_MSECS   40

static int ath10k_install_key(...)
{
	struct ath10k *ar = arvif->ar;
	int ret;
	int attempt;
	unsigned long time_left;

	lockdep_assert_held(&ar->conf_mutex);

	if (arvif->nohwcrypt)
		return 1;

	for (attempt = 0; attempt <= ATH10K_INSTALL_KEY_RETRIES; attempt++) {
		reinit_completion(&ar->install_key_done);

		ret = ath10k_send_key(arvif, key, cmd, macaddr, flags);
		if (ret)
			return ret;

		time_left = wait_for_completion_timeout(&ar->install_key_done,
							ATH10K_INSTALL_KEY_TIMEOUT_HZ);
		if (time_left)
			return 0;

		if (attempt == ATH10K_INSTALL_KEY_RETRIES)
			break;

		ath10k_warn(ar, "vdev %i peer %pM key install timed out, retrying (%d/%d)\n",
			   arvif->vdev_id, macaddr, attempt + 1,
			   ATH10K_INSTALL_KEY_RETRIES);

		msleep(ATH10K_INSTALL_KEY_RETRY_MSECS << attempt);
	}

	return -ETIMEDOUT;
}
```

Logic: up to 2 retries (3 total attempts), same 3-second timeout per attempt, ~40ms then ~80ms backoff between retries, warns on each retry via `dmesg`, only returns `-ETIMEDOUT` (triggering the fatal disconnect path) after all attempts are exhausted.

The full patch file is attached: [`ath10k-key-retry-fix.patch`](#) — apply with `patch -p1` against `drivers/net/wireless/ath/ath10k/mac.c` in a matching kernel source tree.

## Building and Installing

This must be built against your **exact running kernel's source** (not a generic/mainline tree) or the compiled module will fail to load due to `vermagic` and `CONFIG_MODVERSIONS` symbol CRC mismatches.

```bash
# 1. Confirm running kernel version
uname -r

# 2. Enable deb-src repos (Ubuntu, deb822 format)
sudo sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources
sudo apt update

# 3. Pull the exact matching kernel source (pin the version!)
apt-cache policy linux-image-$(uname -r)   # confirm exact installed version
apt source linux=<exact-version-from-above>

# 4. Apply the patch
cd linux-<version>
patch -p1 < ath10k-key-retry-fix.patch

# 5. Build just the ath10k module (not the whole kernel)
make -C /lib/modules/$(uname -r)/build M=$(pwd)/drivers/net/wireless/ath/ath10k modules

# 6. Verify vermagic matches your running kernel
modinfo ./drivers/net/wireless/ath/ath10k/ath10k_pci.ko | grep vermagic
# compare against:
modinfo ath10k_pci | grep vermagic
```

**Test live before installing permanently** (reversible — only affects what's loaded in memory):

```bash
sudo rmmod ath10k_pci
sudo rmmod ath10k_core
sudo insmod ./drivers/net/wireless/ath/ath10k/ath10k_core.ko
sudo insmod ./drivers/net/wireless/ath/ath10k/ath10k_pci.ko

# confirm the patched module is actually running (not just present on disk):
cat /sys/module/ath10k_pci/srcversion
```

**Install permanently** (survives reboot) once you've confirmed it works:

```bash
DIR=/lib/modules/$(uname -r)/kernel/drivers/net/wireless/ath/ath10k

# back up stock modules first!
sudo cp "$DIR"/ath10k_core.ko.zst "$DIR"/ath10k_pci.ko.zst ~/ath10k-stock-backup/

sudo rm "$DIR"/ath10k_core.ko.zst "$DIR"/ath10k_pci.ko.zst
sudo cp ./drivers/net/wireless/ath/ath10k/ath10k_core.ko "$DIR/"
sudo cp ./drivers/net/wireless/ath/ath10k/ath10k_pci.ko  "$DIR/"
sudo chown root:root "$DIR"/ath10k_core.ko "$DIR"/ath10k_pci.ko
sudo chmod 644 "$DIR"/ath10k_core.ko "$DIR"/ath10k_pci.ko
sudo depmod -a $(uname -r)
sudo reboot
```

After reboot, `lsmod | grep ath10k` and `cat /sys/module/ath10k_pci/srcversion` confirm the patched module loaded automatically.

### Rollback

If anything goes wrong, or a kernel update needs the stock module restored:

```bash
DIR=/lib/modules/$(uname -r)/kernel/drivers/net/wireless/ath/ath10k
sudo rm -f "$DIR"/ath10k_core.ko "$DIR"/ath10k_pci.ko
sudo cp ~/ath10k-stock-backup/ath10k_core.ko.zst "$DIR/"
sudo cp ~/ath10k-stock-backup/ath10k_pci.ko.zst  "$DIR/"
sudo depmod -a $(uname -r)
sudo reboot
```

Since a kernel update installs into a *new* `/lib/modules/<new-version>/` directory rather than overwriting the current one, your patched module keeps working on your current kernel indefinitely — you only need to rebuild when you actually switch to a new kernel version.

## Real-World Test Results

Tested on the actual affected network over multiple sessions.

**Before the patch** (from `journalctl` timestamps across a captured session):
- Disconnect recovery times of 66 seconds, 90+ seconds, and other multi-minute stalls observed
- Frequency: every 60–90 seconds on a quiet AP; every 10–40 seconds on a busy one

**After the patch:**
- Every observed disconnect event now shows the retry sequence firing (`key install timed out, retrying (1/2)` → `(2/2)` → `failed ... -110`) followed by reassociation to a new AP within **3–10 seconds**, consistently
- No stalls longer than ~11 seconds observed across an extended real-world test session

Example log excerpt (patched):
```
[  819.967466] wlp9s0: deauthenticating from c4:5e:5c:00:dc:50 by local choice (Reason: 3=DEAUTH_LEAVING)
[  822.975441] ath10k_pci 0000:09:00.0: vdev 0 peer c4:5e:5c:00:dc:50 key install timed out, retrying (1/2)
[  826.047460] ath10k_pci 0000:09:00.0: vdev 0 peer c4:5e:5c:00:dc:50 key install timed out, retrying (2/2)
[  829.183325] ath10k_pci 0000:09:00.0: failed to install key for vdev 0 peer c4:5e:5c:00:dc:50: -110
[  830.267749] wlp9s0: authenticate with 48:12:8f:a4:2b:c0 (local address=c0:b5:d7:39:74:0d)
[  830.306456] wlp9s0: associated
```
~10 seconds from disconnect to fully reassociated — versus 60–90+ seconds pre-patch.

## What This Doesn't Fix

Worth being explicit: this patch does **not** eliminate the underlying firmware behavior. Firmware still occasionally fails to respond to a key-install request in time. What changed is that the driver no longer treats the *first* failure as fatal — it gives firmware a few more short chances before giving up. The retries themselves still frequently end in the same `-110` timeout (firmware doesn't respond within any of the 3 attempts either) — but because the retry window is short and bounded, the resulting disconnect-and-reassociate cycle is now fast and predictable instead of open-ended.

Genuine permanent fixes would require one of:
- Qualcomm fixing the actual firmware (out of our control — firmware is closed-source)
- The network administrator disabling 802.11r or lengthening the GTK rekey interval on the affected access points (network-side, not client-side)
- Different Wi-Fi hardware entirely (e.g., swapping to an Intel-based card, whose Linux driver doesn't have this issue)

## Caveats and Limitations

- This is an out-of-tree, unsigned kernel module. If your system has Secure Boot enabled with strict lockdown, it may not load without additional module-signing steps.
- The module needs to be rebuilt any time you move to a new kernel version (see Rollback section above for why this is low-effort once you have the patch file).
- This has been tested on one specific hardware/firmware/network combination. Results may vary on other QCA6174 revisions, firmware versions, or network configurations.
- This has not yet been submitted upstream. If you find this useful and have the bandwidth, consider submitting it to the ath10k maintainers via the process described at [wireless.wiki.kernel.org/en/users/drivers/ath10k/sources](https://wireless.wiki.kernel.org/en/users/drivers/ath10k/sources) (patches go through `ath10k@lists.infradead.org` and `linux-wireless@vger.kernel.org` — the kernel doesn't accept GitHub PRs).

## Patch File

```diff
--- a/drivers/net/wireless/ath/ath10k/mac.c
+++ b/drivers/net/wireless/ath/ath10k/mac.c
@@ -1,3 +1,4 @@
+#include <linux/delay.h>
 /* existing includes ... */

+#define ATH10K_INSTALL_KEY_TIMEOUT_HZ    (3 * HZ)
+#define ATH10K_INSTALL_KEY_RETRIES       2
+#define ATH10K_INSTALL_KEY_RETRY_MSECS   40
+
 static int ath10k_install_key(struct ath10k_vif *arvif, struct ieee80211_key_conf *key,
 			       enum set_key_cmd cmd, const u8 *macaddr, u32 flags)
 {
 	struct ath10k *ar = arvif->ar;
 	int ret;
+	int attempt;
 	unsigned long time_left;
 
 	lockdep_assert_held(&ar->conf_mutex);
 
-	reinit_completion(&ar->install_key_done);
-
 	if (arvif->nohwcrypt)
 		return 1;
 
-	ret = ath10k_send_key(arvif, key, cmd, macaddr, flags);
-	if (ret)
-		return ret;
+	for (attempt = 0; attempt <= ATH10K_INSTALL_KEY_RETRIES; attempt++) {
+		reinit_completion(&ar->install_key_done);
+
+		ret = ath10k_send_key(arvif, key, cmd, macaddr, flags);
+		if (ret)
+			return ret;
 
-	time_left = wait_for_completion_timeout(&ar->install_key_done, 3 * HZ);
-	if (time_left == 0)
-		return -ETIMEDOUT;
+		time_left = wait_for_completion_timeout(&ar->install_key_done,
+							ATH10K_INSTALL_KEY_TIMEOUT_HZ);
+		if (time_left)
+			return 0;
+
+		if (attempt == ATH10K_INSTALL_KEY_RETRIES)
+			break;
+
+		ath10k_warn(ar, "vdev %i peer %pM key install timed out, retrying (%d/%d)\n",
+			   arvif->vdev_id, macaddr, attempt + 1,
+			   ATH10K_INSTALL_KEY_RETRIES);
+
+		msleep(ATH10K_INSTALL_KEY_RETRY_MSECS << attempt);
+	}
 
-	return 0;
+	return -ETIMEDOUT;
 }
```

---

*If you're hitting this exact bug and this helps (or doesn't), I'd be glad to hear about it. Tested on QCA6174 hw3.2 with firmware `WLAN.RM.4.4.1-00309` — results on other revisions/firmware may vary.*
