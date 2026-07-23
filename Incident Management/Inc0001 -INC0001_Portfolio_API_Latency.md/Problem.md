# INC0001 – Production Incident Assignment

## Incident Details

**Incident ID:** INC0001  
**Priority:** P2 – High Impact Production Incident  
**Status:** Investigating  
**Environment:** Production  
**Assigned Team:** Site Reliability Engineering (SRE)

---

# Company Background

## Company: Fidelity Investments (Training Scenario)

**Domain:** Financial Services / Investment Platform

Fidelity provides online investment services where customers access:

- Portfolio information
- Account balances
- Market data
- Trading-related services
- Investment reports

The platform requires high availability because customers access their accounts throughout the trading day.

---

# Business Scenario

## Production Environment

### Application

**Customer Portfolio Management Platform**

Critical services:

- Portfolio API
- Account Service
- Market Data Service
- Notification Service

---

## Infrastructure

- AWS Cloud
- 85 EC2 instances
- 18 Kubernetes namespaces (Amazon EKS)
- 55 microservices
- PostgreSQL databases (Amazon RDS)
- Redis Cache
- Nginx Ingress Controller
- Jenkins CI/CD pipelines
- Terraform-managed AWS infrastructure

---

## Monitoring Stack

| Tool | Purpose |
|---|---|
| Dynatrace | Application performance monitoring |
| Prometheus | Kubernetes metrics |
| Grafana | Dashboards |
| Splunk | Centralized logging |
| CloudWatch | AWS infrastructure monitoring |

---

# Team Structure

Production Support Team:

- 6 SRE Engineers
- 8 Application Developers
- 3 Database Engineers
- 2 Cloud Engineers
- Security Team
- Incident Manager

---

# Production Constraints

- No direct production changes without approval
- Emergency changes require Incident Manager approval
- Production deployments follow maintenance windows
- Customer-facing applications require minimal downtime

---

# SLA / SLO

| Severity | Response Time | Resolution Target |
|---|---|---|
| P1 | 15 minutes | 2 hours |
| P2 | 30 minutes | 4 hours |
| P3 | 4 hours | 2 business days |

---

# Incident Ticket

## INC0001

## Title

Portfolio API Increased Latency During Market Opening

---

# Business Impact

At 09:35 AM IST, customers started reporting slow portfolio page loading.

## Impact:

- Portfolio dashboard loading time increased to 15–20 seconds
- Some API requests returning timeout errors
- No transaction loss reported
- Approximately 12% of customers affected

---

# Initial Monitoring Alerts

## Dynatrace Alert
