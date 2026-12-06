# rtl8192cu
rtl8192cu Linux driver sources (RTL8188CUS / RTL8192CU USB adapters).
Added support for N150MA, ISY, HWNUM-300V2, Sitecom WLA-2100 and D-link DWA-131 (H/W Ver. B1) devices.
Patched for Linux kernels up to 6.18.
No debug patch.

## What changed in this version

**cfg80211 / nl80211 instead of Wireless Extensions.** `CONFIG_IOCTL_CFG80211` is on in `include/autoconf.h`. The driver works with NetworkManager and `wpa_supplicant -D nl80211`, and on distributions whose kernels no longer ship Wireless Extensions (WEXT). `iwpriv` no longer works.

**Wi-Fi Direct (P2P) on its own interface.** The P2P group (GO or client) runs on a second interface, `p2p-0`, created through nl80211. It is switched by `CONFIG_RTW_P2P_GROUP_IFACE`, which turns on `CONFIG_CONCURRENT_MODE`. The station link on `wlan0`/`wlx…` stays up while the group runs. Both share the one radio, so they share a channel.

**Kernel compatibility** for 6.1 to 6.18: the timer API, `eth_hw_addr_set`, `timer_container_of`, and cfg80211 API changes in 6.1, 6.7, 6.14 and 6.17.

**Fixes:**
- As P2P GO, the beacon TIM is updated on every new buffered frame for a sleeping client. Ping from GO to phone dropped from ~870 ms to ~110 ms.
- Scans honor the requested channel list, so P2P find scans only the social channels.
- `del_station` with the broadcast address removes all stations, so GO teardown deauthenticates clients.
- Disconnects are reported based on cfg80211's own state. Before, a reconnect after a failed roam could fail with `-EALREADY`.
- `del_virtual_intf` removes only interfaces the driver created (monitor, P2P group), never the main one.
- TKIP MIC failure events report the right key type.
- WEXT build (cfg80211 off): `wireless_send_event` is back, and the device is typed `wlan` so NetworkManager sees it as Wi-Fi.

## Tested

Hardware: RTL8188CUS (`0bda:8176`) on Debian 13, kernel 6.12, wpa_supplicant 2.10, NetworkManager, and an Android phone as the peer. Module options were `rtw_power_mgnt=0 rtw_enusbss=0`.

| Test | Result |
|------|--------|
| Station (WPA2-PSK) through NetworkManager | pass |
| P2P find, standalone wpa_supplicant and NetworkManager | pass |
| P2P as GO and as client | pass |
| Station + P2P group at the same time, GO and client | pass; the group uses the station's channel |
| `rmmod` with a P2P group up | clean |
| Throughput on a 72.2 Mbit/s HT20 link | ~6.3 MB/s TX, ~6.8 MB/s RX, the same as the old WEXT driver |

The build has 0 errors against 6.1, 6.12, 6.17 and 6.18, and also with cfg80211 off, with and without `CONFIG_CONCURRENT_MODE`.

Not tested: autonomous GO (`p2p_group_add`).

## Build

You need the headers for your kernel (Debian/Ubuntu: `linux-headers-$(uname -r)`), `make`, and the compiler your kernel was built with.

```sh
make -j"$(nproc)"
```

To build for another kernel: `make KVER=<version> KSRC=/lib/modules/<version>/build`.

Block the in-kernel rtlwifi driver, which claims the same USB IDs, and set the tested module options:

```sh
printf 'blacklist rtl8192cu\nblacklist rtl8192c_common\n' | sudo tee /etc/modprobe.d/blacklist-rtl8192cu.conf
echo 'options 8192cu rtw_power_mgnt=0 rtw_enusbss=0' | sudo tee /etc/modprobe.d/8192cu.conf
```

To try the module without installing it:

```sh
sudo modprobe cfg80211
sudo rmmod rtl8192cu 8192cu 2>/dev/null
sudo insmod 8192cu.ko rtw_power_mgnt=0 rtw_enusbss=0
```

To install for the running kernel:

```sh
sudo make install
sudo modprobe 8192cu
```

### DKMS (rebuilds on kernel updates)

From a clean checkout:

```sh
sudo mkdir -p /usr/src/8192cu-1.00
sudo cp -r core hal include os_dep Makefile dkms.conf /usr/src/8192cu-1.00/
sudo dkms add 8192cu/1.00
sudo dkms install 8192cu/1.00
sudo modprobe -r 8192cu; sudo modprobe 8192cu
```

To update an existing DKMS install, copy the sources again, then run `sudo dkms remove 8192cu/1.00 --all` and repeat `dkms install`.

### Old WEXT interface

Comment out `#define CONFIG_IOCTL_CFG80211 1` in `include/autoconf.h` and rebuild. This turns off the P2P group interface too.

## Known limits

- The chip is 2.4 GHz only and 1T1R, so the maximum is 150 Mbit/s with HT40.
- With one radio, a P2P group and the station link must share a channel. If the peer GO picks a different channel, the connection can fail.
- With NetworkManager and wpa_supplicant 2.10, a station scan during P2P find can stall the find or make the next `nmcli con up` of a P2P profile fail. This is a wpa_supplicant bug, not a driver bug: NM's scan replaces the P2P scan handler. To recover, run `nmcli radio wifi off && nmcli radio wifi on`.
- NetworkManager's P2P GO uses 10.42.0.0/24. If the station network uses the same subnet, set `ipv4.addresses` on the P2P profile.
- NetworkManager leaves the P2P device name empty, so peers show the adapter's MAC address.
- Continuous P2P find on a very weak station link can trip the driver's link check and drop the station.
- Each interface down sends a spurious connect-failure event. The in-tree rtl8723bs driver does the same.
