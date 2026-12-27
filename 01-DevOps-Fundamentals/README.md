# Session 1: Introduction to DevOps

CloudThat live class, Sat 12 Dec 2026. Module 1 of 7.

## Software Development Phases
Analysis (requirements) → Design → Code → Build → Test → Deploy → Maintenance (monitoring).

- **Build engineer:** packages many code files into one deployable package.
- **Testing types:** unit, system, integration, and UAT (internal users act as customers).
- **Production:** the live environment customers use.

## The Problem Before DevOps
- Developers, testers and deployment staff worked as separate teams. Bugs went back and forth.
- **Monolith:** cart, payment, billing, code and database sat in one unit on one server. A fault in one part could take down everything.
- Results: downtime, slow releases, bugs reaching customers, and lost trust.

## Waterfall vs Agile vs DevOps

| Model | How it works | Drawback |
| --- | --- | --- |
| Waterfall | Requirements → design → code → test → deploy → maintain, in strict order. | Slow and costly. A late issue means restarting. |
| Agile | Small pieces delivered step by step. | Works well for small, simple apps; struggles with large, complex ones. |
| DevOps | Agile plus an app split into independent units, each with its own dev, test and deploy owners. Everything is automated. | Needs tooling and a culture change. |

## What DevOps Is
- **Development + Operations** as one team. There is no single official definition.
- Benefits: clear ownership, isolation of faults, faster and more productive delivery, and faster detection through monitoring.
- Automated flow: push code → build triggers → test triggers → deploy triggers.

## DevOps Lifecycle
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor → back to Plan.
It is an infinite loop: issues found in monitoring feed the next round of planning.

## CAMS
- **C**ulture: shared ownership
- **A**utomation: automate repeatable work
- **M**easurement: monitor and use metrics to improve
- **S**haring: developers, testers and operations collaborate

## Eight DevOps Practices
1. Automate testing
2. Reduce release size
3. Dedicated team per application
4. Loosely coupled design (microservices)
5. Maximise flow and reduce manual work
6. Deliver in small steps
7. Transparency with the customer
8. Eliminate overhead

A company does not need all eight. Adopting a few still counts as using DevOps.

## Tools (names and roles)

| Area | Tools |
| --- | --- |
| Infrastructure as Code | Terraform, Ansible, Puppet, Chef, SaltStack |
| Build / CI | Jenkins, Bamboo, TeamCity, Shippable |
| Testing | Selenium, Maven, Gradle |
| Containers | Docker |
| Orchestration | Kubernetes, OpenShift, Mesos, Docker Swarm |
| Deployment | Jenkins, Elastic Beanstalk |
| Monitoring | Prometheus, Grafana, Datadog, New Relic, ELK/OpenSearch, Kibana, Splunk |

- **Prometheus** collects metrics. **Grafana** turns them into dashboards (CPU, RAM, disk).
- Choose tools based on your organisation's needs. Every tool has trade-offs.

## Quick Recall
1. What does DevOps stand for, and what is its core idea?
   Development plus Operations, automating delivery with shared ownership.
2. Why is waterfall risky for a large app?
   Everything is interdependent, so one fault or change can affect the whole app.
3. What does CAMS stand for?
   Culture, Automation, Measurement, Sharing.
4. Why is the lifecycle an infinite loop?
   Monitoring feeds issues back into planning.
5. What does UAT mean?
   User acceptance testing, done internally before production.
6. Which tool collects metrics, and which shows dashboards?
   Prometheus collects; Grafana visualises.
