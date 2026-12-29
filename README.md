<p align="center">
  <img src="media/lure-intro.gif" alt="LURE intro animation: the hexagon logo draws itself and the team names appear" width="760">
</p>

<h1 align="center">LURE</h1>
<p align="center"><b>Deception-based lateral movement detection, with automatic forensic evidence.</b><br>
Graduation Project 2 · King Abdullah II School for Information Technology (KASIT) · The University of Jordan · 2026</p>

---

## Someone is already inside your network. Would you know?

On average, a break-in goes unnoticed for **241 days** (181 days to find it, 60 more to contain it). Once inside, attackers move quietly from computer to computer looking for passwords and data, and their activity looks a lot like normal IT work, so security tools either miss it or bury analysts in false alarms.

**LURE turns that around.** It plants traps that only an intruder would ever touch: fake admin accounts, a password left "by mistake" in a script, a share full of tempting backup files. Real staff have no reason to go near them, so the moment one is touched, it is almost certainly an attacker. LURE then:

1. **Detects** the touch within seconds and names the attack technique (MITRE ATT&CK).
2. **Collects** evidence from the affected computer automatically, 1–2 seconds after the first alert.
3. **Seals** that evidence with SHA-256 fingerprints and a chain-of-custody record, so nobody can quietly change it.
4. **Alerts** the team on Discord and builds an incident report.
5. **Scores** how dangerous the activity looks with a machine-learning model (0–100).

## How it works

<p align="center"><img src="media/architecture.png" alt="Architecture: KALI attacker, WS01 workstation and DC01 domain controller in the lab network; Wazuh, a responder, Velociraptor, an ML scorer and the LURE dashboard in the SOC; alerts to Discord" width="900"></p>

A small Active Directory lab (a domain controller, a workstation and an attacker machine) runs on one laptop, with the security operations centre (SOC) beside it:

| Part | What it does |
|---|---|
| **Decoys and honeytokens** | 7 traps in Active Directory and on the workstation, none with any real rights |
| **Wazuh** | 8 custom detection rules turn any decoy touch into a high-level alert, each tagged with its ATT&CK technique |
| **Responder + Velociraptor** | Opens an incident, starts evidence collection on the host, then hashes and seals the results |
| **Machine learning** | A RandomForest model scores the risk of each incident from the surrounding Windows events |
| **LURE dashboards** | The **Deception Console** (defender) and the **Red Bench** (attack launcher for demos), with Replay, Reports and a Developer view showing the real code behind every button |
| **Discord** | Instant alert and "evidence sealed" messages |

LURE is built on free, open-source tools (Wazuh, Velociraptor, Sysmon, Python, scikit-learn, Impacket), with Windows evaluation licences for the lab machines.

## See it

| Deception Console | Red Bench |
|---|---|
| <img src="media/console.jpg" alt="Deception Console: network map with tripped decoys, ML risk score and evidence chain" width="440"> | <img src="media/red-bench.jpg" alt="Red Bench: list of attacks and the LAUNCH button" width="440"> |

| Discord alert | Sealed incident report |
|---|---|
| <img src="media/discord-alert.jpg" alt="Discord: decoy touched alert and evidence sealed message" width="300"> | <img src="media/incident-report.jpg" alt="Incident report with file hashes and chain of custody" width="560"> |

<p align="center"><img src="media/replay.jpg" alt="Replay mode playing back a recorded attack" width="760"><br><i>Replay plays a recorded attack back at its real timing, clearly marked as a replay.</i></p>

## Results

| | |
|---|---|
| Recorded tests | **59 of 59 passed** (6 test phases) |
| Alert → evidence collection starts | **1–2 s** |
| Alert → first incident sealed | **34–86 s** |
| False decoy alerts in 95.7 min of normal activity | **0** |
| ML risk model (cross-validation) | precision 0.80, recall 0.76, ROC-AUC 0.967 (below our 0.85 / 0.90 targets: it grades risk, the decoys do the detecting) |
| Usability (SUS, 3 participants) | **82.5** mean, above the average of 68 |

<p align="center"><img src="media/sus.png" alt="SUS scores: 90, 90 and 67.5 against an average of 68" width="520"></p>

## Limits and next steps

- A small lab on one laptop; results may differ on a large, busy network.
- Only traps that are touched raise alarms: reconnaissance that avoids them (a plain port scan) does not.
- Next: internet-facing honeytokens, more decoy types, memory images, more ML training data, optional automatic containment with analyst approval, and a dashboard with login and TLS.

## Team

**Mohamed Yacoub · Mahmoud Atiya · Ismail Obeidat · Ahmad Abazied**
Supervised by **Dr. Ahmad Al-Hwaitat**, King Abdullah II School for Information Technology, The University of Jordan.

---

**About this repository.** This is the public showcase of LURE. The source code, lab scripts and full test evidence are kept in the team's private repository and are handed to the department with the project. © 2026 the LURE team. All rights reserved: see [LICENSE](LICENSE).
