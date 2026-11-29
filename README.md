# Packet Tracer Home Network Build

One project: build a home network in Cisco Packet Tracer from the ISP cable down to the devices, configure the DHCP router, add a wireless laptop, then test it with ping and a web browser. The screenshots are numbered **01 to 36** in the order the story reads, and `-annotated` or `-circled` files are the same screenshots with labels added.

## About this project
- The lab task is **DHCP connectivity**: a DHCP-enabled wireless router gives addresses to the devices, and I test that they can reach each other.
- I had already built a home network and configured a DHCP router before this repo. I chose to **redo it** to practise and document it properly.
- The **wireless laptop with the WPC300N module** is **my own extra**, not part of the lab instructions.
- The screenshots come from several Packet Tracer sessions (10, 28 and 29 Nov 2026) of the same home network, so small details differ between them, for example the PCs' addresses in the 28 Nov "first attempt" at the end.
- I changed the Wi-Fi passphrase on the router and typed it on the laptop. The passphrase in 15 is redacted.

## The network
```
Internet -- coax --> Cable splitter -- coax --> TV
                          |
                       coax
                          v
                     Cable modem -- Ethernet --> Home Wireless Router (192.168.0.1, DHCP, Wi-Fi 2.4 GHz)
                                                    |-- Ethernet --> PC0, PC1, PC2, PC3
                                                    '-- Wi-Fi (WPC300N) --> Laptop0
```
DHCP pool: `192.168.0.100` to `192.168.0.149`.

## 1. Design: logical and physical views
| # | File | What it shows |
|---|------|---------------|
| 01 | `01-logical-view-home-network.png` | Logical view: server, cloud, splitter, TV, cable modem, router, PCs |
| 02 | `02-logical-view-home-network-annotated.png` | Same view with devices and cable types labelled |
| 03 | `03-physical-view-home-network.png` | Physical view: the rooms and where each device sits |

## 2. Cabling from the ISP
| # | File | What it shows |
|---|------|---------------|
| 04 | `04-cable-splitter-three-coax-ports.png` | Cable splitter with three coax ports |
| 05 | `05-cable-modem-coax-in-ethernet-out.png` | Cable modem: coax in, Ethernet out |
| 06 | `06-cable-modem-annotated.png` | Cable modem ports labelled |
| 07 | `07-router-back-internet-and-lan-ports.png` | Router back: Internet port and LAN ports in use |
| 08 | `08-router-back-annotated.png` | Router ports labelled |

## 3. Router setup and login
| # | File | What it shows |
|---|------|---------------|
| 09 | `09-router-login-prompt-from-laptop.png` | Logging into the router from **Laptop0** (admin login prompt) |
| 10 | `10-router-setup-dhcp-pool-100-149-from-laptop.png` | Router setup page opened from Laptop0 over Wi-Fi: DHCP enabled, pool 100-149 |
| 11 | `11-router-dhcp-pool-100-149-settings.png` | DHCP settings in the router's own GUI |
| 12 | `12-router-wireless-security-wpa2.png` | 2.4 GHz wireless security: WPA2 Personal, AES |

## 4. The wireless laptop (my own extra)
| # | File | What it shows |
|---|------|---------------|
| 13 | `13-laptop-wpc300n-module-installed.png` | Laptop Physical tab with the WPC300N wireless module fitted |
| 14 | `14-laptop-wireless-network-list-myhome.png` | Wireless monitor listing the network `MyHome` |
| 15 | `15-laptop-wpa2-key-prompt-redacted.png` | WPA2-Personal key prompt (key redacted) |
| 16 | `16-laptop-wireless-connected-to-router.png` | Wireless monitor: connected to the access point |

## 5. DHCP addresses and ping tests
| # | File | What it shows |
|---|------|---------------|
| 17 | `17-topology-4-pcs-1-wireless-laptop.png` | Router, 4 wired PCs, 1 wireless laptop |
| 18 | `18-topology-annotated.png` | Same topology, labelled |
| 19 | `19-pc1-ipconfig-and-pings-100-101.png` | PC1 `ipconfig` (192.168.0.102), ping .100 and ping .101 |
| 20 | `20-pc1-ping-101-unreachable-circled.png` | **The .101 ping circled: unreachable** |
| 21 | `21-pc1-pings-102-to-105.png` | PC1 pings .102 to .105 |
| 22 | `22-pc1-pings-102-to-105-annotated.png` | Same pings, labelled |

From PC1: `.100`, `.102` (PC1's own address), `.103`, `.104` and `.105` all gave 4/4 replies. `.101` gave **0/4**.

## 6. Side note: why did `.101` not answer?
- **The failed ping (20):** from PC1, `192.168.0.101` timed out on all four attempts, while `.100`, `.102`, `.103`, `.104` and `.105` replied.
- **First guess:** nothing was using `.101`.
- **Router's DHCP client list (23, 24):** `.101` **was** in the list, with MAC `00:10:11:DD:45:D9`. `.102` matches PC1: its IPv6 address `FE80::205:5EFF:FEDB:4609` derives to MAC `00:05:5E:DB:46:09`.
- **Later check (25, 26):** PC0's IP configuration shows `192.168.0.101`. PC0's IPv6 address `FE80::201:C7FF:FEBC:520A` derives to MAC `00:01:C7:BC:52:0A`, which the router had listed at `.104`. So PC0 moved from `.104` to `.101` after the list was taken.
- **Re-test (27):** PC2 pings `.101` and gets 4/4 replies, so `.101` is reachable now.
- **Likely trigger (my recollection, not confirmed):** while pinging, I switched one or two devices to static and back to DHCP. Switching back makes a device ask the router for an address again, and it can come back with a different one.
- **Conclusion:** DHCP addresses are not fixed. A device can end up with a different address when it requests one again, so `.101` belonged to different devices at different times. That is the most likely reason the earlier ping failed. I have not established which device holds `00:10:11:DD:45:D9`, or which one had `.105` at the time.

| # | File | What it shows |
|---|------|---------------|
| 23 | `23-router-dhcp-client-list.png` | Router DHCP client list: .100 to .104 |
| 24 | `24-router-dhcp-client-list-annotated.png` | `.101` circled, `.102` matched to PC1 |
| 25 | `25-pc0-ip-config-address-101.png` | PC0 IP configuration: DHCP, `192.168.0.101` |
| 26 | `26-pc0-ip-config-annotated.png` | Same, with PC0's MAC traced back to `.104` in the router list |
| 27 | `27-pc2-ping-101-reply.png` | PC2 pings `.101`: 4/4 replies |

**What I learned:** a failed ping to one address does not mean something is broken. Check the router's DHCP client list, match MAC addresses to devices, and remember that DHCP addresses can change. If a device needs the same address every time, use a **DHCP reservation** on the router or a static IP.
**Still to check:** a refreshed client list, and `ipconfig /all` on each device taken together, so every MAC maps to one device and one address.

## 7. Reaching a web server
Using PC0 (`192.168.1.100`) to reach the Learn IP web server at `172.33.100.50` across the Internet cloud.

| # | File | What it shows |
|---|------|---------------|
| 28 | `28-learnip-topology.png` | PC0, Internet cloud, Learn IP web server |
| 29 | `29-pc0-ping-learnip-server.png` | Ping to the web server: first request timed out, then 3 replies |
| 30 | `30-pc0-ping-learnip-annotated.png` | Same ping, labelled (also shows "Invalid Command" when I typed the IP without `ping`) |
| 31 | `31-pc0-browser-learnip-site.png` | The "Welcome to the Learn IP Web Site" page loaded in PC0's browser |

## 8. First attempt (28 Nov)
My first run of the DHCP section, with a different pool (192.168.0.1 to 10) and 3 PCs, before the redo above.

| # | File | What it shows |
|---|------|---------------|
| 32 | `32-first-attempt-topology-3-pcs-1-laptop.png` | Topology: 3 PCs and the laptop |
| 33 | `33-first-attempt-router-dhcp-pool-1-10.png` | DHCP pool 192.168.0.1-10 |
| 34 | `34-first-attempt-pc2-dhcp-lease.png` | PC2 DHCP lease |
| 35 | `35-first-attempt-pc0-dhcp-lease.png` | PC0 DHCP lease |
| 36 | `36-first-attempt-pc1-dhcp-lease.png` | PC1 DHCP lease |

## Skills practised
Home network design (coax and Ethernet), DHCP on a SOHO router, router login and passphrase changes, straight-through cabling, adding hardware modules, wireless setup and WPA2, reading `ipconfig` and ping output, troubleshooting an unanswered ping with the router's DHCP client list, testing reachability with ping and a browser.
