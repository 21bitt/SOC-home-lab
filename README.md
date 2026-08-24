# H1 Sandbox

**Isolated Docker cybersecurity lab** — Ubuntu workstations, a Kali **attacker** workstation, and a known-vulnerable Apache Solr target. Written up for a job-application portfolio.

This is an **authorized homelab**. Nothing here is a scan of, or an attack against, a system I do not own.

---

## Purpose

Stand up a disposable lab where I can practice Linux networking, container isolation, and inspecting a real application — without putting the rest of my machine (or anyone else’s) in the blast radius.

The hiring question this lab is built to answer: *can I draw the network path, say what is exposed, and prove two containers can reach each other for a reason I can explain?*

## Goals

**Now**

| Goal | Why it matters |
| --- | --- |
| Keep two Ubuntu workstations on a private bridge (`h1-sandbox`) | East-west checks inside a fence, not on the LAN |
| Run a Kali **attacker** image as its own container | Separate “operator” box from generic Linux workstations |
| Keep a **known-vulnerable** Solr 8.11.0 target from Vulhub | Study a published CVE class on a box I control |
| Publish Solr Admin on host port **8983** | See the service the way an operator would (browser + HTTP) |
| Reach Solr from `attacker` by **container IP**, then confirm with `ping` | Prove connectivity from facts (`docker inspect`), not guesswork |
| Document topology and Docker defaults in this README | Explain the work accurately in interviews |

**Next**

- Attach `attacker` and `solr-lab` to `h1-sandbox` **on purpose** if the whole lab should share one name-resolving network
- Inventory what Solr listens on (Admin UI / API on 8983) and record it as a lab note
- Bind Solr to `127.0.0.1:8983` when the UI only needs to be local
- Stop the target when a session ends so a vulnerable service is not left published

Standing Solr up, building Kali, and pinging the target IP is **environment setup and connectivity verification**. It is not the same as exploiting the service. This README does not include exploit steps.

## Reasoning

| Choice | Reasoning |
| --- | --- |
| **Docker instead of a full VM farm** | Fast to rebuild, easy to tear down, same ideas as a segmented lab |
| **Ubuntu pair on `h1-sandbox`** | A custom bridge so those hosts are not mixed with every other `docker run` |
| **Kali as `attacker`** | Familiar operator distro; tools I choose are pinned in the Dockerfile instead of “the whole Kali toolbox” |
| **Vulhub Solr** | Public, documented vulnerability set (including Log4Shell / [CVE-2021-44228](https://nvd.nist.gov/vuln/detail/CVE-2021-44228) on Solr 8.11.0 + Log4j 2.14.1) |
| **Inspect IP, then ping** | Connectivity is an address on a Docker network, not magic from the container name |
| **Small images** | Only the packages needed for this stage of the lab |

---

## Topology

`docker run` with **no** `--network` does **not** join `h1-sandbox`. It joins Docker’s default network, named `bridge`.

`solr-lab` and `attacker` were both started that way, so they share `bridge`. That is why `attacker` could ping Solr’s container IP without `--network h1-sandbox`. The Ubuntu pair is a separate island on `h1-sandbox`.

```mermaid
flowchart TB
  subgraph host["Docker host"]
    browser["Browser / curl<br/>localhost:8983"]
  end

  browser -->|"-p 8983:8983"| solr

  subgraph defbridge["bridge  ·  Docker default"]
    attacker["attacker<br/>kali image"]
    solr["solr-lab<br/>vulhub/solr:8.11.0"]
    attacker -->|"ping container IP"| solr
  end

  subgraph sandbox["h1-sandbox  ·  custom bridge"]
    a["ubuntu-container"]
    b["ubuntu-container-2"]
    a <--> b
  end
```

```
                         Docker host
                   browser / curl → :8983
                              │
                   -p 8983:8983  (publish)
                              ▼
         ┌─────────────────────────────────────┐
         │     bridge  (Docker default)        │
         │                                     │
         │   attacker  ── ping IP ──►  solr-lab
         │   (Kali)                    :8983
         └─────────────────────────────────────┘

         ┌─────────────────────────────────────┐
         │          h1-sandbox                 │
         │         (custom bridge)             │
         │                                     │
         │   ubuntu-container  ⇄  ubuntu-container-2
         └─────────────────────────────────────┘
```

| Name | Type | Network | Role |
| --- | --- | --- | --- |
| `ubuntu-container` | Container | `h1-sandbox` | Workstation A |
| `ubuntu-container-2` | Container | `h1-sandbox` | Workstation B |
| `h1-sandbox` | Custom bridge | — | Isolated path for the Ubuntu pair |
| `attacker` | Container | `bridge` (default) | Kali operator workstation |
| `solr-lab` | Container | `bridge` (default) | Vulnerable Solr 8.11.0 target |
| host `:8983` | Port publish | host | Browser access to Solr Admin |

Confirm networks instead of assuming them:

```bash
docker inspect -f '{{range $name, $conf := .NetworkSettings.Networks}}{{$name}} {{end}}' attacker
docker inspect -f '{{range $name, $conf := .NetworkSettings.Networks}}{{$name}} {{end}}' solr-lab
docker inspect -f '{{range $name, $conf := .NetworkSettings.Networks}}{{$name}} {{end}}' ubuntu-container
```

To put the operator and target on the sandbox **explicitly**:

```bash
docker network connect h1-sandbox attacker
docker network connect h1-sandbox solr-lab
```

---

## Why `attacker` reached Solr with no `--network`

| Expectation | What Docker actually does |
| --- | --- |
| “It must have used `h1-sandbox` because I already created that network” | Custom networks are opt-in. `docker run` does not pick them up automatically |
| `docker run -it --name attacker kali` | Attaches to **`bridge`**, the engine default |
| `docker run -d --name solr-lab -p 8983:8983 ...` | Also attaches to **`bridge`** (publish is extra, on the host) |
| Ping of Solr’s **container IP** from `attacker` succeeds | Same L2/L3 Docker network (`bridge`), so those IPs are reachable |
| Ubuntu containers cannot assume they can ping that same IP | They live on `h1-sandbox`, a different bridge |

User-defined networks also get **embedded DNS** (container name → IP). The default `bridge` does not do that the same way, which is why this step used `docker inspect` for the IP instead of `ping solr-lab`.

---

## Tools

| Tool | Role |
| --- | --- |
| **Docker** | Builds images and runs every lab container |
| **Docker networks** | `h1-sandbox` for Ubuntu; default `bridge` for `attacker` and `solr-lab` until joined on purpose |
| **Ubuntu 24.04** | Generic Linux workstations |
| **Kali Linux** (`kalilinux/kali-last-release`) | Operator / attacker workstation image |
| **Vulhub** | Known-vulnerable application images for local study |
| **Apache Solr 8.11.0** | Target. HTTP Admin / API on port **8983** |
| **Bash** | Default command on Ubuntu and Kali images (`CMD ["/bin/bash"]`) |

## Packages

### Ubuntu workstations

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y curl vim iputils-ping net-tools && \
    apt-get clean

CMD ["/bin/bash"]
```

| Package | Commands | Purpose |
| --- | --- | --- |
| `vim` | `vim` | Edit files inside the container |
| `curl` | `curl` | HTTP checks |
| `iputils-ping` | `ping` | ICMP reachability |
| `net-tools` | `ifconfig`, `netstat` | Interface and connection inspection |

### Attacker (Kali)

Built from a project directory as image tag `kali`:

```dockerfile
FROM kalilinux/kali-last-release:latest

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && apt upgrade -y && \
    apt install -y \
        curl \
        iputils-ping \
        nmap \
        netcat-traditional && \
    apt clean && \
    rm -rf /var/lib/apt/lists/*

CMD ["/bin/bash"]
```

| Package | Commands | Purpose in this lab |
| --- | --- | --- |
| `curl` | `curl` | HTTP checks against lab services |
| `iputils-ping` | `ping` | Confirm the target IP is reachable |
| `nmap` | `nmap` | Installed for **authorized** lab host/service discovery later — not used in this write-up |
| `netcat-traditional` | `nc` | Installed for **authorized** lab TCP/UDP checks later — not used in this write-up |

`DEBIAN_FRONTEND=noninteractive` stops `apt` from prompting during the image build.

---

## How the pieces were brought up

### 1. Solr target (Vulhub)

```bash
docker pull vulhub/solr:8.11.0

docker run -d --name solr-lab -p 8983:8983 vulhub/solr:8.11.0
```

| Flag | Meaning |
| --- | --- |
| `-d` | Run in the background (Solr stays up without a shell attached) |
| `--name solr-lab` | Stable container name |
| `-p 8983:8983` | Publish container 8983 → host 8983 (not a Docker `--link`) |

### 2. Attacker image and container

```bash
docker build -t kali .

docker run -it --name attacker kali
```

| Piece | Meaning |
| --- | --- |
| `-t kali` | Tag the image `kali` so `docker run` can refer to it |
| `-it` | Interactive + TTY so the Kali `CMD` bash is a usable prompt |
| `--name attacker` | Stable container name |
| no `--network` | Default `bridge` — same as `solr-lab` |

`CMD ["/bin/bash"]` is what `docker run` starts as PID 1. This `docker run -it` *is* that shell. A later `docker exec -it attacker /bin/bash` would start a **second** shell in the same container.

### 3. Find Solr’s address and prove reachability

From the Docker host:

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' solr-lab
```

That Go template walks each attached network and prints the container IP. With a single network (`bridge`), that is Solr’s address on `bridge`.

From inside `attacker`:

```bash
ping -c 4 <solr-lab-container-ip>
```

A reply means: attacker and Solr share a Docker network path (here, default `bridge`). It does not mean they are on `h1-sandbox`, and it does not mean Solr was exploited.

---

### Localhost vs a tighter Solr bind

`http://localhost:8983` and `http://127.0.0.1:8983` are the same **client** destination. That is how the browser connects. It does not change where Docker **listens**.

| Publish flag | Where Docker listens | Who can reach Solr on 8983 |
| --- | --- | --- |
| `-p 8983:8983` (same as `0.0.0.0:8983:8983`) | Every host interface | Localhost **and** other addresses on this host |
| `-p 127.0.0.1:8983:8983` | Loopback only | Only this machine |

A preview portal needs the open bind. A laptop-only session should use `127.0.0.1`.

---

## Day-to-day commands

```bash
docker exec -it ubuntu-container bash
docker exec -it ubuntu-container-2 bash
docker exec -it attacker /bin/bash
```

From the Docker host:

```bash
docker ps
docker network inspect h1-sandbox
docker network inspect bridge
curl -I http://127.0.0.1:8983
```

End a Solr session:

```bash
docker stop solr-lab
```

---

## Skills this demonstrates

- Building a custom Kali image and running it as a named container
- Default `bridge` vs a user-defined network (`h1-sandbox`)
- Why `--network` is required to join a custom network
- Recovering a peer IP with `docker inspect` and verifying with `ping`
- Host port publishing vs container-to-container traffic
- Written topology an interviewer can follow without overstating the work

## Responsible use

- Only this local lab, or other systems with written permission
- Vulhub exists to **reproduce published CVEs** in isolation — not to attack Solr (or anything else) on the internet
- Tools on the Kali image stay inside this lab
- Do not leave `solr-lab` published on a shared or public interface after a session

## Author

**Eric Lee** · cybersecurity student  
University of Arkansas-Pulaski Technical College '26
