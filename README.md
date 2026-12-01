<h1 align="center">Anthony Mikhaiel</h1>
<p align="center"><strong>Software Engineer | Researcher | Formal Verification</strong></p>
<p align="center">
  <a href="https://www.linkedin.com/in/anthony-mikhaiel/"><img src="https://img.shields.io/badge/LinkedIn-Anthony_Mikhaiel-0A66C2?style=flat-square&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:anthony.mikhaiel25@gmail.com"><img src="https://img.shields.io/badge/Email-anthony.mikhaiel25%40gmail.com-334155?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Email Anthony Mikhaiel"></a>
</p>

I'm a First-Class Computer Science graduate from Newcastle University (82.8% overall) and a former Junior Software Engineer at Exness. My experience spans backend engineering, distributed systems and performance optimisation. I am particularly interested in formal verification and its application to safety-critical software.

## Research

### [Evaluating Post-Quantum and Hybrid Signatures for Blockchains: Performance, Storage and Ledger Growth](https://arxiv.org/abs/2611.34229)

**arXiv preprint · November 2026**

An extension of my undergraduate dissertation, supervised by Dr Essam Ghadafi, evaluating the computational and storage costs of transitioning blockchain systems to post-quantum signatures.

- Extended the blockchain benchmarking framework developed for my undergraduate dissertation to evaluate 13 classical, post-quantum and hybrid signature configurations, incorporating higher security levels and hash-based cryptography, and conducted 260 controlled benchmark runs to assess performance and storage trade-offs.
- Developed quantitative models using empirical measurements and real-world data from five major public blockchains to estimate computational workloads, annual signature storage, historical ledger sizes and block-level signature payloads, identifying storage overhead and protocol-level constraints as key migration challenges, with even Falcon-512 projected to have resulted in historical ledgers 79–229% larger.

## Experience

### Junior Software Engineer Intern · Exness

June–September 2026 · Cyprus

- Independently migrated six live client-facing services from legacy Warp deployments to CommonPipeline using Kubernetes, Helm/CommonChart and GitLab CI/CD, delivering 15 successful production releases
- Built a reusable AI-assisted migration skill that generates and validates Helm/CommonChart configurations, reducing developer involvement from up to two weeks to approximately one hour per migration; adopted across three or more engineering teams
- Extended the company-wide CommonChart with tested sidecar support, enabling sidecar-based services to migrate to CommonPipeline
- Reduced production log volume in a billing-processing service by approximately 70%, retaining full logging in test environments
- Extended the team's service template with optional worker-deployment generation, automating application, Helm and GitLab CI/CD configuration

### Junior Software Engineer Intern · Exness

June–September 2025 · Cyprus

- Independently developed and production-deployed a Go-based Google Meet analytics platform with 40+ analytical queries, Grafana dashboards, Google and HiBob API workers and a JWT-secured reverse proxy; collaborated with a business analyst and presented the platform to executives for company-wide adoption
- Reduced CPU usage in a critical billing service by 50% by identifying and eliminating legacy authentication bottlenecks
- Modernised legacy logging libraries to enable automatic request and trace ID logging, and developed tested internal gRPC/Protobuf APIs supporting millions of daily trades using Go, Kafka and ClickHouse
- Optimised SQL queries that previously took over 20 minutes to execute, reducing execution times to seconds
- Delivered nine zero-downtime production deployments across billing, API gateway, proxy and asynchronous routing services

## Selected projects

### [ParQ](https://github.com/tonymich25/ParQ)

A production-deployed parking reservation platform designed for Cyprus, with live availability, secure payments and fault-tolerant booking workflows.

- Prevents double bookings across multiple instances with Redis atomic locking, Lua scripts and PostgreSQL constraints
- Maintains real-time updates during Redis outages through PostgreSQL-backed persistence and emission workers
- Uses idempotent Stripe payment flows, expiring reservations, Socket.IO and Mapbox
- Runs on Google Kubernetes Engine with NGINX Ingress, TLS, Vault, health checks and structured logging

### [HelpMyHealth](https://github.com/tonymich25/Team42_CSC2033_HelpMyHealth)

A Fairstone Prize-winning health and habit platform covering workouts, meals, communities, analytics, account security and access control.

- Led and coordinated a seven-person team over four months
- Implemented MFA, Argon2 password hashing and role-based access control

## Education & recognition

**BSc Computer Science, Newcastle University** · First-Class Honours (82.8%) · 2026

- **BCS Prize for Outstanding Performance** – among the School of Computing's top five final-stage students
- **Neptune North Prize for Best Student in Stage 2** – ranked first across the School of Computing's second-year cohorts
- **Fairstone Prize** – best Stage 2 software engineering project (team award)
- **ETEK honorary distinction in Computing** – national recognition for academic performance in Computing (2022)

## Technical skills

| Area | Technologies |
| --- | --- |
| Programming | Go, Python, Java, JavaScript, C, C++, SQL, Bash |
| Backend | FastAPI, Flask, REST, WebSockets, Socket.IO, gRPC/Protobuf |
| Data & messaging | PostgreSQL, Redis, Lua, ClickHouse, Kafka, MongoDB |
| Platform | Kubernetes, GKE, Helm, Docker, NGINX, Argo CD, Vault, CI/CD |
| Security & reliability | JWT, TLS, Argon2, idempotency, health checks, structured logging |
| Observability & delivery | Grafana, Graylog, Pyroscope, Sentry, unit and integration testing, Agile/Scrum |

## Beyond code

Outside software, I enjoy chess and keeping up with developments across the wider technology industry.
