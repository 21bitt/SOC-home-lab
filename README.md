# H1 Sandbox

**Isolated Docker cybersecurity lab** — two Ubuntu workstations, one known-vulnerable Apache Solr target, documented for a job-application portfolio.

This is an **authorized homelab**. Nothing here is a scan of, or an attack against, a system I do not own.

---

## Purpose

Build a disposable lab where I can practice Linux networking, container isolation, and inspecting a real application — without putting the rest of my machine (or anyone else’s) in the blast radius.

## Goals

**Now**

| Goal | Why it matters |
| --- | --- |
| Keep two Linux workstations on a private bridge (`h1-sandbox`) | Practice host-to-host checks inside a fence, not on the LAN |
| Add a **known-vulnerable** Solr 8.11.0 instance from Vulhub as the target | Study a published CVE class on a box I control |
| Publish Solr’s Admin UI on host port **8983** | See the service the way an operator would (browser + HTTP) |

**Next**

- Attach `solr-lab` to `h1-sandbox` so the Ubuntu workstations reach Solr by name, not only through the host port
- Inventory what Solr listens on (Admin UI / API on 8983) and record it as a lab note
- Choose the tighter bind (`127.0.0.1:8983`) when the UI only needs to be local; keep `0.0.0.0` only when a preview portal must reach it
- Stop and remove the target when a session ends so a vulnerable service is not left published
Standing Solr up is **environment setup**. It is not the same as exploiting the service. This README does not include exploit steps.

## Reasoning

| Choice | Reasoning |
| --- | --- |
| **Docker instead of a full VM farm** | Fast to rebuild, easy to tear down, same ideas as a segmented lab |
| **Two Ubuntu containers, not one** | East-west traffic is real: ping, interfaces, and name resolution between hosts |
| **Custom network `h1-sandbox`** | Workstations are not dropped onto the default Docker bridge with everything else |
| **Vulhub Solr instead of a homemade “vulnerable app”** | The image matches a public, documented vulnerability set (including Log4Shell / [CVE-2021-44228](https://nvd.nist.gov/vuln/detail/CVE-2021-44228) on Solr 8.11.0 + Log4j 2.14.1) |
| **`-p 8983:8983`** | Port **publish** so I can open Solr Admin from a browser. This is not Docker `--link` |
| **Small Ubuntu image** | Only the tools needed to inspect a network and talk HTTP |

---

## Topology

```mermaid
flowchart TB
  subgraph host["Docker host"]
    browser["Browser / curl<br/>localhost:8983"]
  end

  browser -->|"-p 8983:8983<br/>host port publish"| solr

  solr["solr-lab<br/>vulhub/solr:8.11.0<br/>default bridge"]

  subgraph sandbox["h1-sandbox  ·  custom bridge"]
    a["ubuntu-container<br/>workstation A"]
    b["ubuntu-container-2<br/>workstation B"]
    a <--> b
  end
```

```
                    Docker host
              browser / curl → :8983
                         │
              -p 8983:8983  (publish)
                         ▼
                    solr-lab
              vulhub/solr:8.11.0
               default bridge *
                         │
     * not on h1-sandbox unless connected

         ┌──────────────────────────┐
         │       h1-sandbox         │
         │      (bridge net)        │
         │                          │
         │   ubuntu-container  ⇄  ubuntu-container-2
         └──────────────────────────┘
```

| Name | Type | Role |
| --- | --- | --- |
| `ubuntu-container` | Container | Workstation A — Linux shell on the sandbox |
| `ubuntu-container-2` | Container | Workstation B — second host for east-west checks |
| `h1-sandbox` | Docker bridge | Isolated network for A and B |
| `solr-lab` | Container | Vulnerable Apache Solr 8.11.0 target |
| host `:8983` | Port publish | Browser / API access to Solr Admin |

`solr-lab` was started with `docker run` and **no** `--network h1-sandbox`, so it sits on Docker’s default bridge. The Ubuntu pair can reach each other by name. Solr is reached from the Docker host through the published port until it is attached:

```bash
docker network connect h1-sandbox solr-lab
```

---

## Tools

| Tool | Role |
| --- | --- |
| **Docker** | Runs workstations and the Solr target as containers |
| **Docker network** | `h1-sandbox` for workstation traffic; default bridge for Solr until it is joined |
| **Ubuntu 24.04** | OS inside each workstation |
| **Bash** | Interactive shell (`CMD ["/bin/bash"]`) |
| **Vulhub** | Public images of software with **known, documented** vulnerabilities, for local study |
| **Apache Solr 8.11.0** | Search server used as the target. HTTP Admin / API on port **8983** |

## Packages (Ubuntu workstations)

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y curl vim iputils-ping net-tools && \
    apt-get clean

CMD ["/bin/bash"]
```

| Package | Commands | Purpose |
| --- | --- | --- |
| `vim` | `vim` | Edit notes and files inside the container |
| `curl` | `curl` | HTTP checks (headers, Solr on 8983) |
| `iputils-ping` | `ping` | ICMP reachability between hosts |
| `net-tools` | `ifconfig`, `netstat` | Interface, address, and connection inspection |

---

## How the target is run

```bash
docker pull vulhub/solr:8.11.0

docker run -d --name solr-lab -p 8983:8983 vulhub/solr:8.11.0
```

| Flag | Meaning |
| --- | --- |
| `-d` | Run in the background |
| `--name solr-lab` | Stable container name |
| `-p 8983:8983` | Publish container 8983 → host 8983 |

That mapping is how a browser opens Solr Admin (`http://localhost:8983` or a forwarded preview URL). It does **not** put Solr on `h1-sandbox`.

### Localhost vs a tighter bind

`http://localhost:8983` and `http://127.0.0.1:8983` are the same **client** destination (loopback). That is how I choose to connect. It does not change where Docker **listens**.

| Publish flag | Where Docker listens | Who can reach Solr |
| --- | --- | --- |
| `-p 8983:8983` (same as `0.0.0.0:8983:8983`) | Every host interface | Me via localhost, **and** anyone who can hit this host’s other IPs on 8983 |
| `-p 127.0.0.1:8983:8983` | Loopback only | Only processes on this machine |

Opening the UI at localhost does not create the tighter bind. The bind is set when the container starts. A preview portal needs the `0.0.0.0` publish; a laptop-only session should use `127.0.0.1`.

---

## Day-to-day commands

Workstations:

```bash
docker exec -it ubuntu-container bash
docker exec -it ubuntu-container-2 bash
```

Inside a workstation:

```bash
ifconfig
ping -c 4 ubuntu-container-2
```

From the Docker host:

```bash
docker ps
docker network inspect h1-sandbox
curl -I http://127.0.0.1:8983
```

End a Solr session:

```bash
docker stop solr-lab
```

---

## Skills this demonstrates

- Docker image use, container naming, and host port publishing
- Custom bridge networks vs the default bridge
- Linux host inspection (`ping`, `ifconfig`, `curl`)
- Safe lab design: disposable workstations, a published CVE target, and an exposure model I can explain
- Clear written documentation for technical interviews

## Responsible use

- Only this local lab, or other systems with written permission
- Vulhub exists to **reproduce published CVEs** in isolation — not to attack Solr (or anything else) on the internet
- Do not leave `solr-lab` published on a shared or public interface after a session

## Author

**Eric Lee** · cybersecurity student  
University of Arkansas-Pulaski Technical College
