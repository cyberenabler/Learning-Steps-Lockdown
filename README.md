# Learning-Steps-Lockdown

LearningSteps Lockdown: Cloud Infrastructure Hardening
Executive Summary
This project demonstrates proactive cloud security by transforming an insecure baseline deployment into a hardened, enterprise-grade Azure environment. The focus centers on network isolation, restricting public access, and enforcing transport security.
Architectural Overview
By applying zero-trust principles, the infrastructure enforces strict boundary controls.
ASCII Architecture Diagram
[Internet]
      │
      ▼
┌───────────────────────────┐
│     Azure Virtual Net     │
│                           │
│  ┌─────────────────────┐  │
│  │ NSG (Ports 22,80,443│  │
│  └──────────┬──────────┘  │
│             │             │
│             ▼             │
│  ┌─────────────────────┐  │
│  │ Ubuntu VM (FastAPI) │  │
│  └──────────┬──────────┘  │
│             │             │
│             ▼             │
│  ┌─────────────────────┐  │
│  │ Azure PostgreSQL DB │  │
│  └──────────┘  │
│  └──────────┬──────────┘  │
│             │             │
│             ▼             │
│  ┌─────────────────────┐  │
│  │ Azure PostgreSQL DB │  │
│  └──────────┘  │
│             ▼             │
│  ┌─────────────────────┐  │
│  │ Azure PostgreSQL DB │  │
│  └─────────────────────┘  │
└───────────────────────────┘

Technical Hardening & Impact
 * Network Security Group (NSG) Refinement: Restrictive inbound rules were implemented, limiting traffic to authorized ports and dropping unsolicited packets.
 * Compute Isolation: The Ubuntu VM hosting the FastAPI application was isolated within a private network subnet, mitigating direct external exposure.
 * Database Boundary Enforcement: The PostgreSQL flexible server was migrated to a private subnet, enforcing internal connectivity only and terminating public endpoints.
Verification & Compliance
The deployment must strictly follow the defined Terraform configurations and satisfy all checks.
 * Infrastructure as Code: All resources are deployed programmatically, ensuring environment consistency and repeatability.
Contributor Guidelines
Contributions, security reviews, and structural improvements are highly welcomed. Please fork the repository and submit a pull request with detailed documentation of your changes.
