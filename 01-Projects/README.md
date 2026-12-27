# Session 1 Assignment: Myntra under Waterfall, Agile and DevOps

Status: Complete (research claims in section 4 need source links, see Verification)

## Task
1. Pick one e-commerce app (Amazon, Flipkart or Myntra).
2. Write out its phases under waterfall, agile and DevOps.
3. List the tools I would use for infrastructure, build, test, deploy and monitoring.
4. Research which tools the company really uses.

## 1. App chosen
Myntra

## 2. Phases under each model
Waterfall and agile below are illustrative models. They are not a record of how Myntra worked.

### Waterfall
Requirements → design → code → test → deploy → maintain, in strict order.

- **Problem:** if the payment module fails the night before a sale, the whole release slips. Teams wait on each other, and one fault blocks everything.
- **Typical tools (generic):** requirements in documents or Excel, manual or basic scripted builds, manual QA, manual release by ops staff.

### Agile
The same work is delivered in small pieces.

- **Improvement:** smaller releases give faster feedback and fewer big failures.
- **Still missing:** builds and deployments are often partly manual, so releases can be slow and error-prone.
- **Typical tools (generic):** Jira, Confluence, Git, Maven, JUnit, Selenium, Jenkins.

### DevOps
The app is split into independent services, and delivery is automated.

- **Example:** a small change to the checkout page goes from a developer's laptop to production in hours, automatically tested and monitored.
- **Flow:**
  1. Developer pushes code to Git.
  2. A CI tool (Jenkins or GitHub Actions) starts a build.
  3. Automated tests and code and image scans run.
  4. The image is built with Docker and stored in a registry.
  5. Helm deploys it to Kubernetes with rolling updates.
  6. Prometheus, Grafana and CloudWatch monitor it and send alerts.
  7. What monitoring finds goes back into planning.
- **Why it works:** each service deploys on its own, so a fault stays contained.

## 3. Tools by stage

| Stage | Waterfall | Agile | DevOps (Myntra, see section 4) |
| --- | --- | --- | --- |
| Planning | Documents, Excel | Jira, Confluence | Not confirmed |
| Source control | Shared drives | Git | Git, GitHub |
| Build | Manual | Maven | Jenkins, GitHub Actions, Maven |
| Test | Manual QA | JUnit, Selenium | Automated tests, SonarQube |
| Security scan | Rare | Rare | Trivy, SonarQube |
| Containers | None | None | Docker |
| Orchestration | None | None | Kubernetes, Helm, Rancher |
| Infrastructure as Code | Manual setup | Manual or scripts | Terraform, Ansible |
| Artifacts | Shared folders | Maven repository | JFrog Artifactory, Nexus |
| Monitoring | Manual checks | Basic logs | Prometheus, Grafana, ELK, CloudWatch |

## 4. What Myntra actually uses
Research method: I used an AI tool to find public sources, then checked them myself.

| Claim | Source | Checked by me |
| --- | --- | --- |
| CI/CD with Jenkins, Git, GitHub Actions, Maven (engineer profile) | [add URL] | [yes/no] |
| Docker, Kubernetes, Helm | [add URL] | [yes/no] |
| Terraform, Ansible (SRE job post) | [add URL] | [yes/no] |
| Prometheus, Grafana, ELK, CloudWatch | [add URL] | [yes/no] |
| SonarQube, Trivy | [add URL] | [yes/no] |
| Artifactory, Nexus | [add URL] | [yes/no] |

Public profiles and job posts show tools one person or team used. They don't prove what the whole company runs today.

## What I learned
- DevOps is mainly about splitting the app so one fault stays contained. The tools come second.
- Tool lists in job posts show what is in use. They don't show how well it works.
