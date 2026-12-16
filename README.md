<div align="center">
  
# 👋 Hi there, I'm Derrick

### Full-Stack Systems Engineer | Distributed Infrastructure | Go & Rust

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/derrick-mwangi-bab062276/)
[![Email](https://img.shields.io/badge/Email-mwangiderrick334%40gmail.com-red?style=flat&logo=gmail)](mailto:mwangiderrick334@gmail.com)
[![GitHub](https://img.shields.io/github/followers/Mwangi-Derrick?label=Follow&style=social)](https://github.com/Mwangi-Derrick)

</div>

---

### 🚀 About Me
I am a software engineer focused on **content-addressable storage, consensus and coordination, durable orchestration, and low-level performance work in Rust and Go** — building the foundational systems behind AI pipelines and data infrastructure. 

I care deeply about applying distributed systems engineering to real-world problems in **emerging markets**, where bandwidth, compute, and reliability constraints are the core design brief, not an afterthought.

- 🎓 **Education:** Electrical & Electronic Engineering (EEE) Student at **JKUAT, Kenya**
- 🦀 **Core Focus:** Distributed systems, storage engines, and infrastructure tooling
- 🏗️ **Architecture:** Microservices, message queues, Kubernetes, and edge computing
- 🌍 **Mission:** Leveraging resilient technology to solve infrastructure challenges in emerging markets

---

## 💻 Technical Skills

### Languages
![Rust](https://img.shields.io/badge/-Rust-000000?style=flat&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat&logo=go&logoColor=white)
![Zig](https://img.shields.io/badge/-Zig-F7A41D?style=flat&logo=zig&logoColor=black)
![C](https://img.shields.io/badge/-C-A8B9CC?style=flat&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/-C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![Assembly](https://img.shields.io/badge/-x86_Assembly-0071C5?style=flat&logo=intel&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)

### Frontend & UI
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat&logo=react&logoColor=black)
![shadcn/ui](https://img.shields.io/badge/-shadcn%2Fui-000000?style=flat&logo=vercel&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/-Tailwind-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

### Backend & APIs
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-00ADD8?style=flat&logo=go&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Tokio](https://img.shields.io/badge/Tokio-000000?style=flat&logo=rust&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-4285F4?style=flat&logo=grpc&logoColor=white)

### Databases & Storage
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat&logo=redis&logoColor=white)
![MinIO](https://img.shields.io/badge/-MinIO-C72E49?style=flat&logo=minio&logoColor=white)

### DevOps & Cloud
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![GCP](https://img.shields.io/badge/-Google_Cloud-4285F4?style=flat&logo=google-cloud&logoColor=white)
![Caddy](https://img.shields.io/badge/-Caddy-00ADD8?style=flat&logo=caddy&logoColor=white)

### Message Brokers & IoT
![RabbitMQ](https://img.shields.io/badge/-RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![EMQX](https://img.shields.io/badge/-EMQX-3478F6?style=flat&logo=eclipse-mosquitto&logoColor=white)
![MQTT](https://img.shields.io/badge/-MQTT-660066?style=flat&logo=mqtt&logoColor=white)
![Temporal](https://img.shields.io/badge/-Temporal-2CCCE4?style=flat&logo=temporal&logoColor=white)

---

## 🏆 Featured Projects

### 🔐 Resplix - Industrial Data Reliability Infrastructure

<div align="center">
  
[![Live Site](https://img.shields.io/badge/🌐_Live-resplix.com-4285F4?style=for-the-badge)](https://resplix.com)
[![In Development](https://img.shields.io/badge/Status-Active_Development-green?style=for-the-badge)]()

</div>

**Verifiable data movement** — cryptographic proof, atomic resumability, zero restarts from zero. Built so on-call engineers can finally sleep through the night.

### 🩸 The Problem

- 94% of companies have experienced backup failures
- 58% of restore attempts fail ([source: Veeam](https://www.veeam.com/company/press-release/cxo-research-58-percent-of-data-backups-are-failing-creating-data-protection-challenges-and-limiting-digital-transformation-initiatives.html))
- Petabyte-scale backups take days or weeks
- Most backup jobs restart from zero on any failure
- Engineers discover corruption *during* disaster recovery

**Resplix fixes this.**

#### 🎯 Core Innovation

Resplix reimagines data reliability by putting customers in control of their infrastructure while providing enterprise-grade orchestration:

- 🏗️ **Customer-Owned Architecture**: Customers maintain their own S3/GCS buckets and encryption keys — zero vendor lock-in
- 🦀 **Rust-Powered Performance**: High-performance async streaming with <1.2% CPU overhead and 14MB memory footprint
- 🔐 **Zero-Knowledge Security**: End-to-end encryption with keys never leaving customer infrastructure
- ⚡ **Content-Addressable Storage**: Deduplication via BLAKE3 hashing and Gear Hash chunking for 90%+ efficiency

#### 🛠️ Technical Architecture

```
┌──────────────────────────────────────────────────────────────┐
│         Web Console (Tanstack Start + shadcn/ui)             │
│                  [top: dashboard]                            │
└──────────────────────────┬───────────────────────────────────┘
                           │ HTTPS / JSON
┌──────────────────────────▼───────────────────────────────────┐
│                    CONTROL PLANE (Go)                        │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐   │
│  │Orchestration │  │  Identity    │  │     Storage       │   │
│  │   Service    │  │   & Auth     │  │   Connectors      │   │
│  │              │  │              │  │  (creds/policy)   │   │
│  └──────────────┘  └──────────────┘  └───────────────────┘   │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐   │
│  │   Manifest   │  │  Temporal    │  │   gRPC Gateway    │   │
│  │  Management  │  │ (workflows)  │  │ (mTLS / streaming)│   │
│  └──────────────┘  └──────────────┘  └───────────────────┘   │
│                                                              │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           │ gRPC (mTLS, streaming)
                           │ StorageBroker · Workflow · Manifest
                           │
┌──────────────────────────▼───────────────────────────────────┐
│                    DATA PLANE (Rust)                         │
│              Backup Agents in Customer VPCs                  │
│  • FastCDC (Content Defined Chunking)                        │
│  • BLAKE3 Hashing                                            │
│  • Zstd Compression                                          │
│  • AES-256-GCM Encryption                                    │
│  • Bloom + Xor Filters (probabilistic indexing)              │
│  • Atomic Resumability                                       │
└──────────────────────────┬───────────────────────────────────┘
                           │ S3/GCS/Azure/MinIO APIs
┌──────────────────────────▼───────────────────────────────────┐
│            Customer Cloud Storage                            │
│  Encrypted chunks stored in customer-owned bucket            │
└──────────────────────────────────────────────────────────────┘
```

#### 💡 Key Features

- **Zero-Knowledge Encryption**: AES-256-GCM encryption with customer-held keys
- **Atomic Resumability**: Failed transfers resume from exact byte position via content-defined chunking
- **95%+ Gross Margins**: Customer-owned storage model eliminates infrastructure costs
- **Multi-Cloud Support**: S3, GCS, Azure Blob, MinIO, DigitalOcean Spaces
- **SIMD-Accelerated Hashing**: 10GB/s+ per core with BLAKE3
- **Real-Time Telemetry**: Live backup status via WebSocket streams
- **CLI-First Design**: Production-grade CLI tool for developers (`pit` command)

#### 📊 Business Model Innovation

```
Traditional Backup SaaS:
Revenue: $500/mo → COGS: $320/mo (storage+bandwidth) → Margin: 36%

Resplix Model:
Revenue: $500/mo → COGS: $25/mo (compute only) → Margin: 95% 🚀
```

By letting customers own their storage buckets, Resplix achieves infinite scalability with near-zero marginal costs.

#### 🔬 Technical Deep Dives

The platform is built on three pillars:

1. **Content-Addressable Storage (CAS)**: Immutable chunks identified by cryptographic hashes
2. **Probabilistic Indexing**: Bloom filters for zero-latency duplicate detection
3. **Durable Orchestration**: Temporal workflows for fault-tolerant task coordination

*Read more*: [The Engineering Rosetta Stone](https://resplix.com/docs/rosetta-stone)

---

### 💡 Smart Street Lighting System - IoT Infrastructure

<div align="center">

[![In Development](https://img.shields.io/badge/Status-Active_Development-green?style=for-the-badge)]()

</div>

**Industrial IoT platform for remote street light management** with OTA updates and real-time telemetry.

#### 🎯 System Overview

A comprehensive end-to-end solution combining embedded firmware, cloud backend, and real-time monitoring for municipal infrastructure.

#### 🛠️ Architecture

```
┌──────────────────────────────────────────────────┐
│  Street Light Nodes (Embedded C/ESP32)           │
│  • Voltage/Current Monitoring • Remote Control   │
│  • OTA Firmware Update Support • MQTT Client     │
└────────────────────┬─────────────────────────────┘
                     │ MQTT over cellular/WiFi
┌────────────────────▼─────────────────────────────┐
│         EMQX MQTT Broker (Containerized)         │
│     • Topic-based routing • ACL management       │
└────────────────────┬─────────────────────────────┘
                     │
┌────────────────────▼─────────────────────────────┐
│       Backend API (Go + Gin Framework)           │
│  • Device Management • Telemetry Aggregation     │
│  • SIM Card Monitoring • OTA Update Distribution │
└────────────────────┬─────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
┌───────▼──────┐ ┌──▼─────┐ ┌───▼────────┐
│   MongoDB    │ │MongoDB │ │   MinIO    │
│  (Metadata)  │ │(Metrics)│ │ (Firmware) │
└──────────────┘ └────────┘ └────────────┘
```

#### 💡 Key Features

**Device Management**:
- Remote on/off control via MQTT commands
- Real-time status monitoring (online/offline)
- Bulk operations for street segments

**Telemetry & Analytics**:
- Time-series storage for voltage, current, power consumption
- Anomaly detection for electrical faults
- Historical data visualization

**OTA Firmware Updates**:
- Binary firmware storage in MinIO (S3-compatible)
- Secure firmware distribution via MQTT
- Rollback support for failed updates
- Version control and staged rollouts

**SIM Management**:
- Data usage tracking per device
- Automated top-up integration
- Cost monitoring and alerting

#### 🔧 Tech Stack

| Component | Technology |
|-----------|-----------|
| **Backend** | Go (Gin), MongoDB, MinIO |
| **Messaging** | EMQX (MQTT Broker) |
| **Embedded** | C/C++ (ESP32/STM32) |
| **Infrastructure** | Docker Compose |
| **Protocols** | MQTT, REST API |

#### 📦 Quick Start



#### 🚀 Future Roadmap

- [ ] Solar panel integration for off-grid deployment
- [ ] OTA updates for firmware binaries
- [ ] ML-based predictive maintenance
- [ ] Mobile app for field technicians
- [ ] Integration with GIS mapping systems
- [ ] Multi-tenant architecture for multiple municipalities

---

### 🎓 Summafy.io - AI Study Platform (Sunsetted)

An AI study platform built for students across Africa with document processing, summarization, quiz generation, and local/international payments (M-Pesa, Lemon Squeezy).

Stack: Go, Rust (gRPC processing sidecar for AI OCR), TypeScript, Temporal, RabbitMQ

Status: Launched, operated, and intentionally sunsetted to focus engineering time on distributed storage and data infrastructure (Resplix).

---

## 📈 GitHub Stats

<div align="center">
  
[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Mwangi-Derrick&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)](https://github.com/Mwangi-Derrick)

[![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Mwangi-Derrick&layout=compact&theme=tokyonight&hide_border=true&langs_count=8)](https://github.com/Mwangi-Derrick)

</div>

---

## 🎯 Current Focus

- 🦀 **Obsessed**: building infrastructure tools I'd actually use in production
- 🚀 **Scaling Resplix**: Building customer onboarding flows and multi-cloud storage connectors
- 🦀 **Low-Level Systems & Networking**: Rust async/SIMD, kernel-space packet filtering (eBPF/XDP), io_uring.
- 📚 **Distributed Consensus & coordination**: going deep on Raft and Paxos, mapping them onto the durable orchestration in Resplix.
- 🧱 **Distributed storage internals**: LSM-trees, B-trees, Merkle-integrity proofs, sharding, Write ahead log and understand the tradeoffs (write-amp vs. read-amp).
- 📚 **Building in Public**: Documenting system engineering patterns and architectural decisions

---

## 🤝 Looking For Partnerships & Collaborations

Open to conversations around:

- **Early customers** — Early design partners and pilots for Resplix
- **Infrastructure advisors** — Infrastructure, storage, security, or embedded/IoT 
- **Technical collaborators** — Rust, Go, distributed systems, or embedded/IoT
- **Pre-seed / angel investors** — aligned with infrastructure-first software

Let's build: [Email](mailto:mwangiderrick334@gmail.com) | [LinkedIn](https://linkedin.com/in/derrick-mwangi-bab062276)

---

## 📫 Get In Touch

- 📧 Email: [mwangiderrick334@gmail.com](mailto:mwangiderrick334@gmail.com)
- 💼 LinkedIn: [Derrick Mwangi](https://www.linkedin.com/in/derrick-mwangi-bab062276/)
- 🌐 Projects: [resplix.com](https://resplix.com) • [summafy.io](https://summafy.io)

---

<div align="center">

### ⚡ "Building resilient systems that scale — from bits to infrastructure"

*Crafting the future of data reliability and intelligent infrastructure, one commit at a time.*

</div>
