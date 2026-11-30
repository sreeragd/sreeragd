<div align="center">

<img src="assets/hero.svg" alt="Sreerag D, Jr. Linux engineer, typing at a laptop while a whoami terminal, a 'my world' window and an 'about me' checklist pop out around him" width="860"/>

<img src="assets/ticker.svg" alt="Scrolling list of technologies" width="860"/>

</div>

## 👋 Who I am

I'm **Sreerag D**, a **Jr. Linux engineer**. I like machines that stay up and documentation
that tells the truth. My day is Linux servers, containers, storage and networks, and my habit is to turn every
repeated fix into a script or a runbook, so the next person (usually me, at 3 a.m.) can just follow it.

I got into this work because I enjoy the moment a messy system becomes calm: the alerts go quiet, the graphs go flat,
and everything just works. I'm early in my career, and I'm learning fast by working on real infrastructure, breaking
things safely in test, and writing down what I find.

* 🐧 **Linux first.** Servers, patching, access, monitoring, backups.
* ☸️ **Platforms.** Kubernetes / OKD, Harvester virtualization, Podman and Docker.
* 💾 **Storage.** Ceph and Rook: health, capacity, and the OSD add and remove procedure.
* 🤖 **Curious about AI.** I helped teach a system to search by sight: people, objects, even sentences.
* 🖥️ **Dashboards and tools.** I build web tools for operations teams (Go on the back end, React and TypeScript on the front).
* 📝 **I write things down.** Every step, with the reason for each one.
* ⚡ **My motto.** With great power comes great uptime.

<div align="center">

<img src="assets/journey.svg" alt="Animated journey: a paper plane flies through five stations: servers, OKD, Ceph storage, AI search and runbooks" width="860"/>

</div>

## 🧭 What I've been working on

| | Area | What it looked like in practice |
|---|---|---|
| 🐧 | **Linux servers** | Keeping a fleet patched, reachable and monitored; learning what "normal" looks like so I can spot "not normal" early |
| ☸️ | **OKD / Kubernetes** | Running workloads on an OKD cluster, learning how nodes fail and recover, and how to roll changes out one node at a time |
| 💾 | **Ceph storage** | Reading cluster health, checking capacity, and documenting the full add and remove procedure for storage disks (OSDs) so it can be done safely |
| 🤖 | **AI search** | Working on a platform that finds people and objects by sight: detection, vector search, queues and a small API, all in containers |
| 🖥️ | **Web tools** | Building features for an operations dashboard: Go services, a React and TypeScript front end, and a container build that checks both |
| 📝 | **Runbooks** | Turning "I just know how to do it" into step-by-step procedures that explain *why* each step exists |

<details>
<summary><b>📋 Sample of how I write a runbook (click to open)</b></summary>

<br/>

Every runbook I write has the same shape: **step, why, command**. For example, removing a storage disk safely:

| # | Step | Why | Command |
|---|---|---|---|
| 1 | Check the cluster is healthy | Never remove a disk during recovery | `ceph -s` |
| 2 | Check it is safe to stop | Do not take down data that has no other copy | `ceph osd ok-to-stop <id>` |
| 3 | Check there is room for its data | The data moves to the other disks on the same host | `ceph osd df tree` |
| 4 | Drain it first | Ceph copies the data elsewhere, so no redundancy is lost | `ceph osd out <id>` |
| 5 | Wait until it is empty | Only then is it safe to destroy | `ceph osd safe-to-destroy <id>` |
| 6 | Remove it, then clean the disk | Free the id and make the disk reusable | `ceph osd purge <id> --yes-i-really-mean-it` |
| 7 | Verify | Confirm the cluster is clean again | `ceph -s` |

The rule behind it: **check before, change one thing, check after, and know how to undo it.**

</details>

## 🧰 Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=linux,ubuntu,bash,python,go,kubernetes,docker,podman,git,github,prometheus,grafana,mongodb&perline=13&theme=dark" alt="Tools"/>

</div>

| Area | What I work with |
|---|---|
| **Linux** | Ubuntu and RHEL-family systems, systemd, SSH, patching, access control |
| **Platforms** | Kubernetes / OKD, Harvester virtualization, Podman, Docker |
| **Storage** | Ceph and Rook: OSDs, pools, capacity, health |
| **Networking** | VLANs, DNS, DHCP, load balancing, firewall basics |
| **Automation** | Bash, Python, Go, Git, GitHub Actions |
| **Web** | Go services, React, TypeScript, MongoDB |
| **Observability** | Prometheus, Grafana, alerting, log analysis |

<div align="center">

<img src="assets/terminal.svg" alt="Animated terminal that types who Sreerag is" width="760"/>

</div>

## 🏆 Highlights

* 📝 **Wrote a complete, safe procedure for adding and removing Ceph storage disks (OSDs):** every step with its reason and command, checked against how the real clusters are laid out.
* 🤖 **Helped build an AI search platform:** object and person detection, vector search, queues and a small API, running in containers.
* 🖥️ **Built features for an operations dashboard:** Go services, a React and TypeScript front end, and a container build that checks both halves.
* ☸️ **Learned to change platforms safely:** one node at a time, with a check before, a check after and a rollback plan.
* 🧯 **Turned fixes into runbooks:** so the next incident takes minutes to follow, not hours to rediscover.

## 🔭 Now and next

| ⏳ Now | 🚀 Next |
|---|---|
| Ceph recovery and BlueStore internals | Infrastructure as code: rebuild a whole environment from a repository |
| OKD / Kubernetes upgrades and failure modes | Better alerting: fewer, clearer, earlier |
| Writing runbooks as I learn | Deeper networking: routing, VLAN design, packet-level debugging |

## 🎯 Goals

* Grow from Jr. Linux engineer into someone people trust with the hard problems.
* Get comfortable running Kubernetes and Ceph through upgrades and failures, not only through quiet days.
* Move from scripts to infrastructure as code, so a whole environment can be rebuilt from a repository.
* Share what I learn: clear runbooks, honest write-ups of what went wrong and what fixed it.

## 🎮 Fun corner

<div align="center">
<table>
  <tr>
    <td align="center"><img src="https://user-images.githubusercontent.com/74038190/212749447-bfb7e725-6987-49d9-ae85-2015e3e7cc41.gif" width="400" alt="A person working at two terminal screens"/><br/><sub><b>me, watching the dashboards</b></sub></td>
    <td align="center"><img src="https://user-images.githubusercontent.com/74038190/212749695-a6817c5a-a794-462b-afca-1b5ce7dd5e63.gif" width="400" alt="A night desk with a glowing monitor"/><br/><sub><b>night shift, quiet alerts</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://user-images.githubusercontent.com/74038190/212748830-4c709398-a386-4761-84d7-9e10b98fbe6e.gif" width="400" alt="Pixel-art character at a computer at night"/><br/><sub><b>writing the runbook at 3 a.m.</b></sub></td>
    <td align="center"><img src="https://user-images.githubusercontent.com/74038190/225813708-98b745f2-7d22-48cf-9150-083f1b00d6c9.gif" width="400" alt="Pixel-art room with a glowing monitor, shelves and a neon sign"/><br/><sub><b>my happy place: a terminal and a good shelf</b></sub></td>
  </tr>
</table>
<sub>GIFs from <a href="https://github.com/Anmol-Baranwal/Cool-GIFs-For-GitHub">Cool-GIFs-For-GitHub</a>, artwork by their original creators.</sub>
</div>

## 🕸️ How I work

* **One change at a time.** Check the system before and after.
* **Script it, then document it.** A runbook beats a hero.
* **Plan the rollback first.** Always know how to undo.
* **Alert before the users notice.** Quiet shifts are good shifts.
* **Be honest in write-ups.** Say what was measured and what was only expected.
* **Ask early.** A five-minute question beats a five-hour guess.

## ⚡ Quick facts

| | |
|---|---|
| 📍 **Based in** | Kollam, Kerala, India |
| 💼 **Role** | Jr. Linux engineer |
| 🔭 **Currently** | Learning Kubernetes and Ceph in depth, and writing runbooks as I go |
| 💬 **Ask me about** | Linux basics, Ceph disk procedures, runbooks, setting up a clean dark-theme profile 😄 |
| 🕷️ **Motto** | With great power comes great uptime |
| 🧠 **Fun fact** | I would rather automate a boring task once than do it ten times by hand |

## 🐍 My contribution snake

<div align="center">
<img src="https://raw.githubusercontent.com/sreeragd/sreeragd/output/github-snake-dark.svg" alt="A snake eating my GitHub contribution graph" width="860"/>
</div>

## 🤝 Let's connect

I'm always happy to talk about Linux, storage, infrastructure and documentation, and to learn from people who have
run these systems for years. Follow me here or open an issue on any of my repositories to say hi.

<div align="center">

<img src="https://img.shields.io/github/followers/sreeragd?label=Follow&style=for-the-badge&logo=github&color=22386a&labelColor=050a16" alt="Follow on GitHub"/>

<sub>🕸️ Thanks for stopping by. May your alerts stay quiet.</sub>

</div>
