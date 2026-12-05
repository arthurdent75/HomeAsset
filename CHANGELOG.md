**Version 0.2.2**
- Device type icons are now Material Design Icons (the same as Home Assistant) instead of emoji
- The device type selectors (table filter and device details) show the icon next to each type
- Monitoring now simply means "notify me": the separate per-device notification switch is gone. Devices that were monitored with notifications off become unmonitored (no alerts, as before)
- New "monitored" column in the device table (eye icon): click to toggle, sortable
- Open ports of known services (web, SSH, SMB, RDP, VNC, FTP, Telnet) are clickable links in the device details
- Monitoring can be enabled or disabled on several devices at once (multiple selection in the device table) or on a whole area
- Fix: "nullnull" shown in the device details
- Data is now stored in the add-on configuration folder (`addon_configs/<slug>_homeasset`, reachable from Samba / File editor); existing data is moved there automatically

**Version 0.2.0**
- First release as a Home Assistant add-on (ingress, options from the add-on configuration)
- Home Assistant persistent notifications for new devices, offline / online, IP changes and DHCP errors
- Prebuilt multi-arch image (amd64, aarch64) on GitHub Container Registry
- Default web port is now 8099, also in standalone Docker
