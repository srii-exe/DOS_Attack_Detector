# Wi-Fi deauthentication detector

A Python project that uses Scapy to examine 802.11 traffic for repeated deauthentication frames. I built it to explore how a network event can become a lead for a SOC analyst.

## What the detector observes

[Deauth_Attack_Detector.py](Deauth_Attack_Detector.py) examines wireless frames and counts deauthentication activity. A burst of these frames can coincide with clients losing connectivity.

## Interpreting the signal

A high count alone cannot establish intent. A normal client disconnect can also produce a deauthentication frame. An analyst can compare the timing with access point logs, affected devices and reports of connectivity loss.

## Scope and limitations

- The project focuses on Wi-Fi deauthentication, one possible cause of denial of service.
- It provides a detection signal. It does not establish that an attack was blocked.
- Use only traffic you have permission to monitor.
