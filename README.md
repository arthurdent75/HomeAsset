# HomeAsset — user guide

HomeAsset keeps an inventory of the devices on your home network and watches
the ones you care about. It scans the network at regular intervals, collects
whatever information is available about each device (manufacturer, name,
operating system, open ports…) and lets you add your own data: name,
location, owner, notes.

It can be used in two ways:

- as a **Home Assistant add-on** (Home Assistant OS or Supervised);
- **without Home Assistant**, with Docker on a Linux server.

In both cases the machine running HomeAsset must be connected to the same
network as the devices you want to check.

## Installing as a Home Assistant add-on

Requirements: Home Assistant OS or Supervised, on an **amd64** or
**aarch64** processor (e.g. Raspberry Pi 4/5 with a 64-bit system).

1. *Settings → Add-ons → Add-on store → ⋮ (top right) → Repositories*
2. Add `https://github.com/arthurdent75/HomeAsset`
3. *⋮ → Check for updates*, then open **HomeAsset** and click *Install*
4. Start the add-on and open it from the sidebar (**HomeAsset**)

From the sidebar you are logged in automatically: no login is needed.

### Add-on options

Set them in the *Configuration* tab; restart the add-on after a change.

| Option | Meaning |
|---|---|
| `log_level` | log detail: `debug`, `info`, `warning`, `error` |
| `lan_access` | off (default): the interface only opens from the Home Assistant sidebar. On: it is also reachable at `http://<home-assistant-ip>:8099`, with the HomeAsset username and password |
| `adguard_username`, `adguard_password` | AdGuard Home credentials, only if you use the DHCP integration |

The add-on uses the host network and extra network permissions: they are
needed to see MAC addresses and the devices on the LAN. For this reason
Home Assistant gives it a lower security rating: this is expected.

## Installing without Home Assistant (Docker)

Requirements: a **Linux** server with Docker and Docker Compose. Docker
Desktop on Mac or Windows will not work: its "host" network lives inside a
virtual machine and cannot see the LAN.

Create a folder (e.g. `homeasset/`) with these two files.

`docker-compose.yml`:

```yaml
services:
  homeasset:
    image: ghcr.io/arthurdent75/homeasset:latest
    container_name: homeasset
    # required: without the host network it cannot see MAC, ARP, mDNS and UPnP on the LAN
    network_mode: host
    # permissions for network scans ("privileged" is not needed)
    cap_add:
      - NET_RAW
      - NET_ADMIN
    env_file: .env
    volumes:
      - ./data:/data
    restart: unless-stopped
```

`.env`:

```bash
# web interface port (with the host network it opens directly on the server)
WEB_PORT=8099
# to listen on a single server address only, e.g. the LAN one
BIND_ADDRESS=0.0.0.0
TZ=Europe/Rome
LOG_LEVEL=INFO

# DHCP integration with AdGuard Home (optional)
ADGUARD_USERNAME=
ADGUARD_PASSWORD=

# Home Assistant persistent notifications (optional):
# Home Assistant URL and a long-lived access token
# (Home Assistant user profile -> Security)
HA_URL=
HA_TOKEN=
```

Start and update:

```bash
docker compose up -d           # start
docker compose logs -f         # logs
docker compose pull && docker compose up -d   # update
```

The interface is at `http://<server-ip>:8099`. The first login is
**admin / admin**: a warning stays visible until you change it in
**Settings → Access**.

## Getting started

On first start HomeAsset suggests a range to scan by itself: the network of
the machine it runs on (at most 254 addresses). Check it on the
**Ranges & Areas** page, then wait for the first scan: devices appear as
they are found.

### Ranges and areas

- **Ranges**: the addresses to scan. You can have more than one, even
  non-contiguous, each with its own scan interval.
- **Areas**: groups of addresses with a color and tags (e.g. "IoT",
  "Guests"). Devices get their area from their IP, or you can assign it by
  hand. Two areas cannot share addresses.

How to write addresses:

```
192.168.1.0/24              whole network (network and broadcast addresses excluded)
192.168.1.10-192.168.1.50   range
192.168.1.10-50             short range
192.168.1.7                 single address
!192.168.1.1                exclusion
```

### Devices

Click a device to see its details and edit its data. What you enter always
takes precedence: scans never overwrite it.

In the list of open ports, those of the most common services (web pages,
SSH, SMB shares, RDP/VNC remote desktop, FTP, Telnet) are links: web pages
open in the browser, the others with the program your system associates
with that kind of address (if any).

The device type can be detected automatically or chosen by hand; the type
menus (table filter and device details) show the icon of each type.

Each device is identified by its **MAC address**. Smartphones and tablets
often use a "private Wi-Fi address" that changes over time: in that case they
show up as new devices. For your home devices it is best to turn off the
private address for your Wi-Fi network.

### Monitoring and notifications

Turn on **monitoring** for the devices you want to be alerted about:
HomeAsset notifies you when they go offline (after a few failed checks in a
row), when they come back online and when their IP address changes. The
online/offline status in the table is updated for all devices; monitoring
only decides which ones send notifications (and keeps checking a device even
if its IP is outside the ranges). For devices that do not answer ping you
can set a TCP port to check.

You can turn it on in three ways:

- **one device**: from its details, *Monitor* checkbox, or with a click in
  the eye column, the last one in the table;
- **several devices at once**: tick the boxes on the left of the table (the
  box at the top selects all the devices visible with the current filters,
  for example all the devices of an area) and use *Enable monitoring* or
  *Disable monitoring* in the bar that appears;
- **a whole area**: on the **Ranges & Areas** page, *Monitor all* or
  *Don't monitor* on the area card. It applies to the devices present at
  that moment; devices found later must be enabled separately.

Notifications appear:

- in the HomeAsset page (bell and pop-up alerts);
- as browser notifications, if you enable them in **Settings →
  Notifications** (only while a HomeAsset tab is open);
- in **Home Assistant**, as persistent notifications: in **Settings →
  Notifications in Home Assistant** choose which events to send and try it with
  *Send test notification* (it applies to all monitored devices). "Offline"
  and "back online" for the same device replace each other. As an add-on it
  works out of the box; with Docker you need `HA_URL` and `HA_TOKEN` in the
  `.env` file.

Alerts for **new devices** found on the network do not depend on
monitoring.

### DHCP integration (AdGuard Home)

If your home DHCP server is AdGuard Home, HomeAsset can read its leases:

1. enter the AdGuard Home username and password (add-on options, or
   `ADGUARD_USERNAME` / `ADGUARD_PASSWORD` in the `.env` file) and restart;
2. in **Settings → DHCP integration** enter the AdGuard Home address (e.g.
   `http://192.168.1.2:3000`), click *Test connection* and then *Save*.

**Reserved** addresses appear in the inventory even when the device is off
and are never shown as free. HomeAsset only reads: it never changes anything
in AdGuard Home.

## Language

By default the language is chosen automatically (**Settings → Language →
Automatic**):

1. the language of **Home Assistant** (add-on, or Docker with `HA_URL` and
   `HA_TOKEN`), checked again every 30 minutes;
2. without Home Assistant, the language of the **browser**: each person sees
   HomeAsset in the language of their own browser;
3. **English**, if neither is available.

You can also choose a fixed language in **Settings → Language**: English,
Italiano, Français, Deutsch, Español and Português are included. A fixed
language applies to everyone using HomeAsset. The language also applies to
error messages and to the notifications sent to Home Assistant (with
*Automatic* and no Home Assistant language, notifications are in English).
Settings show which language was detected and where it comes from.

### Custom translations

You can fix a translation or add a missing language with a file of your own,
without waiting for a new version:

1. open the `translations` folder inside the data folder (add-on:
   `addon_configs/<prefix>_homeasset/translations`, reachable from Samba or
   the File editor add-on; Docker: `data/translations`);
2. copy `example.json.example` to `<code>.json`, where `<code>` is the
   language code: `it.json` to change some Italian texts, `nl.json` or
   `pt-BR.json` to add a new language;
3. translate the texts you want and delete the others; for a new language
   also set `_meta.name` (the name shown in the menu) and `_meta.locale`
   (used for dates and numbers);
4. reload the page: no restart is needed. A new language appears in
   **Settings → Language**.

Rules:

- for an included language, only the texts in your file replace the
  built-in ones; everything else stays as it is, and new texts added by
  future versions keep working;
- in a new language, missing texts are shown in English; the settings show
  how much of it is translated;
- keep the words in braces, such as `{count}` or `{ip}`, unchanged: they are
  replaced with the actual values. Keys ending in `_one` / `_other` are the
  singular and plural forms;
- `example.json.example` is rewritten at every start with all the texts of
  the installed version: do not edit it, copy it;
- a file with errors is ignored and the problem is shown in
  **Settings → Language**.

## Data and backup

All data is stored as JSON files:

- **add-on**: in the `addon_configs/<prefix>_homeasset` folder, reachable
  from the Samba share or with the File editor add-on; it is included in the
  add-on backup;
- **Docker**: in the `data/` folder next to `docker-compose.yml`; to back it
  up, just copy it.

## Forgotten password

With the add-on, you can always get in from the Home Assistant sidebar
without a password: change it in **Settings → Access**.

Otherwise stop HomeAsset, delete the `auth.json` file from the data folder
and restart: the login goes back to **admin / admin**.
