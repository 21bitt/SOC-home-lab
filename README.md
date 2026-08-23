# SOC-home-lab

# H1 Sandbox

Isolated two-host cybersecurity lab running on Docker.

Two Ubuntu 24.04 containers sit on a private bridge network so host-to-host networking, connectivity checks, and Linux tooling can be practiced without touching the rest of the machine.

## Tools

| Tool | Role |
| --- | --- |
| **Docker** | Builds the Ubuntu image and runs both lab hosts as containers |
| **Docker network** | Provides the isolated `h1-sandbox` bridge that connects the two hosts |
| **Ubuntu 24.04** | Base operating system inside each container |
| **Bash** | Interactive shell used to work inside each host (`CMD ["/bin/bash"]`) |

## Packages installed

The image starts from `ubuntu:24.04` and installs a small set of lab tools:

| Package | Commands | Purpose |
| --- | --- | --- |
| `vim` | `vim` | Edit files and notes inside the container |
| `curl` | `curl` | HTTP requests, headers, and simple service checks |
| `iputils-ping` | `ping` | ICMP reachability tests between hosts |
| `net-tools` | `ifconfig`, `netstat` | Inspect interfaces, addresses, and connections |

Image definition:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y curl vim iputils-ping net-tools && \
    apt-get clean

CMD ["/bin/bash"]
```

## Topology

Two containers share one custom bridge network:

| Name | Type | Role |
| --- | --- | --- |
| `ubuntu-container` | Container | Lab host A |
| `ubuntu-container-2` | Container | Lab host B |
| `h1-sandbox` | Docker bridge network | Private path between host A and host B |

```
                        Docker host
                             │
                    ┌────────┴────────┐
                    │   h1-sandbox    │
                    │  (bridge net)   │
                    │                 │
                    │  ubuntu-container
                    │        ⇄        │
                    │  ubuntu-container-2
                    └─────────────────┘
```

Traffic between the two hosts stays on `h1-sandbox`. Each container can reach the other by name on that network. The Docker host is outside the sandbox and is only used to build, start, and attach to the containers.

## Working in the lab

Attach to either host:

```bash
docker exec -it ubuntu-container bash
docker exec -it ubuntu-container-2 bash
```

Typical checks:

```bash
ifconfig
ping -c 4 ubuntu-container-2
curl -I https://example.com
```

Inspect the network from the host:

```bash
docker network inspect h1-sandbox
```
