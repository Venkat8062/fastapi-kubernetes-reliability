## Why This Project Exists

Most beginner Kubernetes projects focus on *deployment*.  
This project focuses on **what happens when things fail** and **how changes are released safely**.


# FastAPI on Kubernetes — Reliability & Safe Deployments

This project demonstrates how a simple FastAPI application can be deployed on Kubernetes
with a strong focus on **reliability, failure handling, and safe release practices**.

The purpose of this project is to move beyond “getting an app running” and instead
understand **how systems behave under failure and during change**.

This was built as part of hands-on learning for an **entry-level Cloud / DevOps role**.

---

## 🚀 What This Project Covers

### Application & Containerization
- FastAPI REST API
- Dockerized application
- Local testing before deployment

### Kubernetes Fundamentals
- Deployments and Services
- NodePort networking
- Declarative infrastructure

---

## 🛡 Reliability & Operational Features

### 1. Health Awareness (Probes)
- Implemented **readiness probes** to control when pods receive traffic
- Implemented **liveness probes** for automatic recovery from unhealthy states

This ensures Kubernetes understands when the application is:
- Running
- Ready to serve traffic
- Unhealthy and needs restart

---

### 2. Fault Tolerance (Multiple Replicas)
- Deployed multiple replicas of the application
- Simulated pod failures using manual deletion
- Verified that traffic continues without full service outage

This reduces single-pod failure impact.

---

### 3. Safe Deployments (Rolling Updates)
- Configured rolling update strategy with:
  - `maxUnavailable: 0`
  - `maxSurge: 1`
- Verified that new pods become ready **before** old pods are terminated
- Observed zero-downtime behavior during updates

---

### 4. Canary Releases (Blast Radius Control)
- Implemented a simple canary strategy using:
  - Separate canary deployment
  - Shared Kubernetes Service
- Canary pods received a small portion of live traffic
- Practiced fast rollback by removing only the canary deployment

This limits user impact when introducing risky changes.

---

## 🔥 Failure Scenarios Practiced

- Pod crashes and automatic recovery
- Rolling update safety
- Canary rollout and rollback
- “Healthy but risky” deployments (logic/config changes that pass health checks)

---

## 🧠 Key Learnings

- Health checks protect infrastructure, not correctness
- Replicas reduce user-visible failures
- Rolling updates protect availability during change
- Canary releases reduce blast radius
- Kubernetes automates recovery, but **engineering judgment is still required**

---

## 🛠 Tools Used

- FastAPI
- Docker
- Kubernetes (Minikube)
- kubectl
- Git & GitHub

---

## 🔜 Next Steps

- CI/CD automation using GitHub Actions
- Automated Docker image build
- Kubernetes deployment via pipeline
- Pipeline failure handling and rollback scenarios

---

## 👤 About This Project

This project was built to learn **real-world DevOps practices** such as:
- Designing for failure
- Safe deployments
- Operational thinking

The application logic is intentionally simple so the focus remains on
**platform behavior and reliability concepts**.

## What This Project Is Not

- This is not a production system
- This does not claim enterprise scale
- This does not automate everything

The focus is on **understanding system behavior**, not complexity.
