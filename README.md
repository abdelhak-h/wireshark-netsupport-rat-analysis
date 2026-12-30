# Incident Report: NetSupport RAT Infection

PCAP analysis with Wireshark of the "Lucky Turkey" training exercise from malware-traffic-analysis.net. All company, user and host names belong to the exercise.

## Summary

On November 10, 2026, a Windows host used by `edward.winslow` began communicating with a NetSupport RAT server. The traffic confirms the SOC alert. Just before it, the host resolved a suspicious domain and downloaded a file named `5555.mp4`.

## Affected host

| Item | Value |
|---|---|
| IP address | `10.11.10.147` |
| MAC address | `00:12:f0:e5:17:43` |
| Host name | `DESKTOP-5OMVI3L` |
| User account | `edward.winslow` |
| Domain | `THELUCKYTURKEY.COM` |

## Timeline (UTC)

| Time / packet | Event |
|---|---|
| 18:21:49 (packet 11072) | DNS query for `vericheckusgo[.]com`, answered with `96.62.224[.]200` |
| packet 11092 | Web page received from `vericheckusgo[.]com` |
| packet 24634 | `5555.mp4` (6 MB) from `96.62.224[.]200` |
| 18:22:07 (packet 24672) | First connection to `93.152.209[.]36:443` |
| afterwards | Repeated HTTP POST to `/fakeurl.htm`, later about every 60 seconds (beaconing) |

## Evidence

### 1. Start of the RAT traffic
Plain HTTP on port 443, a mismatch worth alerting on.

![First connection to the RAT server](screenshots/01-rat-first-connection.png)

### 2. DNS resolution of the suspicious domain
![DNS response](screenshots/02-dns-vericheckusgo.png)

### 3. HTTP objects
![HTTP object list](screenshots/03-http-objects.png)

### 4. Host name, MAC and IP address
![Browser protocol announcements](screenshots/04-hostname-mac-ip.png)

### 5. User account (Kerberos)
![Kerberos CNameString](screenshots/05-kerberos-user.png)

## Indicators of compromise

| Type | Value | Confidence |
|---|---|---|
| IP | `93.152.209[.]36` (port 443) | Confirmed: NetSupport RAT server |
| URL path | `/fakeurl.htm` | Confirmed: RAT traffic |
| Domain | `vericheckusgo[.]com` | Suspected |
| IP | `96.62.224[.]200` | Suspected |
| File | `5555.mp4` | Suspected |

`5555.mp4` is identified as a real MP4 and had no VirusTotal detections on its hash. That does not clear it: the RAT connection started right after the download, and this capture alone does not show how the RAT was launched.

## Recommendations

1. Isolate `DESKTOP-5OMVI3L` from the network.
2. Reset the password of `edward.winslow` and end active sessions.
3. Block both IP addresses and the domain.
4. Search logs for other hosts contacting these indicators.
5. Reimage the host after collecting evidence.

## Skills practiced

Wireshark display filters, DNS, HTTP and Kerberos analysis, HTTP object export, file hashing, VirusTotal lookup, incident reporting.

*Completed as a guided learning exercise with AI assistance.*
