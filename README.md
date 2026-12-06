# Jobin J R (`jobin-jr`)

**Linux, Cloud & Backend Infrastructure Engineer** | Kerala, India (`UTC+5:30`, 100% Remote)

Hands-on systems administrator, backend developer, and technical documentation author building hardened Linux/Docker edge gateways, Python (FastAPI) microservices, JUnit-tested Java server plugins, and reproducible incident-response runbooks across multi-cloud KVM infrastructure (GCP, Azure, Oracle Cloud, Contabo).

- **Portfolio & Architecture:** [jobin-jr.github.io](https://jobin-jr.github.io)
- **Live Hardened Edge Lab:** [lab.euprac.xyz](https://lab.euprac.xyz) · [`/health`](https://lab.euprac.xyz/health) · [`/api/v1/status`](https://lab.euprac.xyz/api/v1/status) · [`/dashboard`](https://lab.euprac.xyz/dashboard)
- **LinkedIn:** [linkedin.com/in/jobin-jr](https://www.linkedin.com/in/jobin-jr) · **Email:** [jobinjohnreena@gmail.com](mailto:jobinjohnreena@gmail.com)

---

### Live Verifiable Infrastructure (`cloud-devops-lab`)

Verify the live containerized stack directly from any terminal:

```bash
curl -sS https://lab.euprac.xyz/health
curl -sS https://lab.euprac.xyz/api/v1/status
```

- **Architecture:** Cloudflare TLS 1.3 & WAF -> Nginx reverse proxy (`10r/s` rate-limited) -> non-root Python 3.11 FastAPI service (`no-new-privileges`) -> network-isolated Redis 7.2 AOF cache (`96 MB maxmemory`, `allkeys-lru`), running inside a strict `512 MB RAM / 1 vCPU` Linux cgroup v2 ceiling.
- **CI/CD & Security:** GitHub Actions pipeline enforcing Trivy CVE image/filesystem scanning, non-root container checks, and SHA-256 verified `.tar.gz` / `.tar.zst` backup rotation (`deploy.sh`, `backup.sh`).
- **Source Repository:** [github.com/jobin-jr/cloud-devops-lab](https://github.com/jobin-jr/cloud-devops-lab)

---

### Published Technical Tutorials, Articles & Incident Runbooks

All tutorials and operational runbooks are tested against live Python/Linux/Docker environments before publication:

- **Python 3.11+ Tutorial:** [**Serving HTML and JSON Safely in Python FastAPI Without Breaking Proxy Caches (`Accept`, `Vary`, & `pytest`)**](https://jobin-jr.github.io/articles/fastapi-content-negotiation-vary-cache/)
- **Linux & Docker Architecture:** [**Why Host Firewalls Silently Fail Around Docker (And Why `DOCKER-USER` Beats `iptables: false`)**](https://jobin-jr.github.io/articles/why-ufw-fails-with-docker/)

| Runbook | Failure Mode & Scope | Stack |
| :--- | :--- | :--- |
| [**502 Bad Gateway Triage & RCA (`RB-NET-502`)**](https://github.com/jobin-jr/cloud-devops-lab/blob/main/docs/runbooks/502-bad-gateway-rca.md) | Upstream socket failure, reverse-proxy timeout, container crash loop isolation | Nginx, FastAPI, Docker, `journalctl` |
| [**Linux cgroup v2 OOM Mitigation**](https://github.com/jobin-jr/cloud-devops-lab/blob/main/docs/runbooks/cgroup-oom-mitigation.md) | Kernel OOM-killer forensics, memory ceiling tuning, non-destructive service recovery | Ubuntu/Debian, cgroups v2, `dmesg` |
| [**Redis 7 AOF Persistence & State Recovery**](https://github.com/jobin-jr/cloud-devops-lab/blob/main/docs/runbooks/redis-data-recovery.md) | Truncated AOF repair (`redis-check-aof`), eviction policy verification, state restore | Redis 7.2, Docker Volumes |
| [**Cold-Start Disaster Recovery Drill**](https://github.com/jobin-jr/cloud-devops-lab/blob/main/docs/runbooks/backup-restoration-drill.md) | Bare-VPS re-provisioning, SHA-256 archive verification, `< 60s` target RTO validation | Bash, Docker Compose, SHA-256 |
| [**High-Tick-Rate Java Server Incident Response**](https://github.com/jobin-jr/cloud-devops-lab/blob/main/docs/runbooks/minecraft-server-incident-response.md) | JVM GC spike isolation, thread contention profiling, edge-to-backend WireGuard checks | Java 21/25, GenZGC/G1GC, WireGuard |
| [**99.9% Availability SLO & Error Budget Spec**](https://github.com/jobin-jr/cloud-devops-lab/blob/main/docs/slo-and-error-budget.md) | SLI definitions, error-budget burn alerts, maintenance window rules | SRE / Operations |

---

### Core Technical Stack

- **Linux & Networking:** Ubuntu/Debian administration, `systemd`, `journalctl`, WireGuard private transit (`MTU 1400`), `iptables` / `nftables` / `DOCKER-USER` firewall chains, Cloudflare DNS/WAF/TLS 1.3, TCP/IP diagnostics (`ss`, `dig`, `curl`, `mtr`), Windows 10/11 desktop administration.
- **Languages, APIs & Testing:** Python 3.11+ (`FastAPI`, REST APIs, webhook integrations, CLI scripts), Java (`JDK 21/25`, `JUnit 5` automated test suites with `63/63` passing in `InpracTierGate`, Paper/Leaf/Velocity APIs), Bash / POSIX shell, regex, JSON/XML, SQL (`PostgreSQL`, `MySQL`).
- **Cloud, Containers & Security:** GCP, Azure, Oracle Cloud (OCI), Contabo KVM VPS; Docker & Docker Compose (non-root builds, cgroups v2); GitHub Actions CI, Trivy vulnerability scanning, automated off-host backups.
