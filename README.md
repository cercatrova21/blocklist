# 🍯 Blocklist – Fresh From the Honeypot

---

## What is this?

An automatically updated list of IP addresses that apparently have nothing better to do than attack my honeypot.

These addresses have voluntarily – and with impressive consistency – decided to attack a server that **exists solely to be attacked**. Congratulations. 🎉

---

## How does it work?

```
Attacker:   "I'm gonna hack this server!"
Honeypot:   *notes down IP address*
Attacker:   *feels like a hacker*
Honeypot:   "Thank you for your submission. Have a lovely day."
```

This list is automatically updated every 60 minutes. The entries come from an Elasticsearch server that diligently logs all connection attempts from the past 7 days. Somewhere out there, a Russian port scanner is unknowingly contributing to an open-source project.

---

## What do I do with this list?

I block all these IPs on my production servers via nginx. But the list is also perfect for use in firewall solutions like **pfSense** or **OPNsense** – see below.

---

## Files

| File | Contents |
|---|---|
| `attacker_ips.txt` | The Hall of Shame – updated fresh daily |

---

## Using this list in pfSense

pfSense can automatically fetch and block IP lists using the **pfBlockerNG** package.

**1. Install pfBlockerNG**
Navigate to `System → Package Manager → Available Packages`, search for `pfBlockerNG` and install it.

**2. Add a new IP feed**
Go to `Firewall → pfBlockerNG → IP → IPv4` and click **Add**.

**3. Configure the feed**

| Field | Value |
|---|---|
| Name | `HoneypotBlocklist` |
| Description | `Fresh honeypot attacker IPs` |
| Source URL | `https://raw.githubusercontent.com/cercatrova21/blocklist/main/attacker_ips.txt` |
| Format | `Auto` |
| Action | `Deny Both` (or `Deny Inbound`) |

**4. Apply**
Go to `Firewall → pfBlockerNG → Update` and run a forced update. The IPs will now be blocked automatically and refreshed on your chosen schedule.

---

## Using this list in OPNsense

OPNsense handles IP blocklists natively through its built-in **Alias** and **Firewall Rule** system – no extra package needed.

**1. Create an Alias**
Go to `Firewall → Aliases` and click **+Add**.

| Field | Value |
|---|---|
| Name | `HoneypotBlocklist` |
| Type | `URL Table (IPs)` |
| URL | `https://raw.githubusercontent.com/cercatrova21/blocklist/main/attacker_ips.txt` |
| Refresh Interval | `1` (in days, or set to your preference) |
| Description | `Fresh honeypot attacker IPs` |

Click **Save** and then **Apply**.

**2. Create a Firewall Rule**
Go to `Firewall → Rules → WAN` and click **+Add**.

| Field | Value |
|---|---|
| Action | `Block` |
| Interface | `WAN` |
| Source | `HoneypotBlocklist` |
| Description | `Block honeypot attacker IPs` |

Click **Save** and **Apply Changes**. OPNsense will now automatically fetch the latest list and block all listed IPs at the firewall level.

---

## Frequently Asked Questions

**Is my IP in here?**
If you're asking, probably not. If you're *not* asking but still want to know: `grep "your.ip.here" attacker_ips.txt`

**Can I use this list?**
Please do. The more people block these IPs, the more frustrated the operators of these port scanners will be. That's the whole point.

**Are real humans being blocked?**
Possibly. But anyone with a legitimate reason to scan my honeypot is welcome to get in touch.

**How often is the list updated?**
Every 60 minutes. The attackers never sleep, so neither does the cronjob.

---

## IP Count Over Time

<!-- CHART_START -->
```mermaid
xychart-beta
    title "Blocklist IP Count Over Time"
    x-axis ["12-01 00:00", "12-01 01:00", "12-01 02:00", "12-01 03:00", "12-01 04:00", "12-01 05:00", "12-01 06:00", "12-01 07:00", "12-01 08:00", "12-01 09:00", "12-01 10:00", "12-01 11:00", "12-01 12:00", "12-01 13:00", "12-01 14:00", "12-01 15:00", "12-01 16:00", "12-01 17:00", "12-01 18:00", "12-01 19:00", "12-01 20:00", "12-01 21:00", "12-01 22:00", "12-01 23:00", "12-02 00:00", "12-02 01:00", "12-02 02:00", "12-02 03:00", "12-02 04:00", "12-02 05:00", "12-02 06:00", "12-02 07:00", "12-02 08:00", "12-02 09:00", "12-02 10:00", "12-02 11:00", "12-02 12:00", "12-02 13:00", "12-02 14:00", "12-02 15:00", "12-02 16:00", "12-02 17:00", "12-02 18:00", "12-02 19:00", "12-02 20:00", "12-02 21:00", "12-02 22:00", "12-02 23:00"]
    y-axis "IP Count" 0 --> 30000
    line [12832, 11343, 11421, 11476, 11548, 11607, 11661, 11729, 11784, 11841, 11900, 11950, 12008, 12075, 12142, 12190, 12257, 12340, 12428, 12503, 12605, 12648, 12684, 12720, 12768, 10311, 10370, 10417, 10477, 10535, 10592, 10653, 10710, 10772, 10818, 10871, 10917, 10958, 11001, 11043, 11081, 11119, 11153, 11218, 11253, 11277, 11323, 11364]
```

> **Current count:** 11364 IPs &nbsp;|&nbsp; **Tracking since:** 2026-12-01 00:00 &nbsp;|&nbsp; **Change (period):** -1468
