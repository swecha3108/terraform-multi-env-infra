\# Terraform Multi-Environment Infrastructure (Dev / Stage / Prod)



\## Overview

This project demonstrates a production-style Terraform setup using reusable modules and separate environments for dev, stage, and prod.



\## Structure

\- `modules/vpc` – Reusable VPC module

\- `envs/dev` – Development environment

\- `envs/stage` – Staging environment

\- `envs/prod` – Production environment



Each environment calls the same VPC module with different CIDR ranges to ensure isolation.



\## Key Concepts

\- Terraform modules

\- Environment separation

\- Infrastructure as Code (IaC)

\- Reusable and scalable design



\## Tools

Terraform, AWS, Git, GitHub



