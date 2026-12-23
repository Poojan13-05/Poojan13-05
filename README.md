<img src="./assets/hero.svg" width="100%" alt="Poojan Prajapati, DevOps Engineer at Thrivos. Shipping secure fintech microservices on AWS. Based in Vadodara, India." />

I'm a DevOps engineer at [**Thrivos**](https://github.com/thrivos). I work on the pipelines, Kubernetes clusters and AWS infrastructure behind a **fintech** product built on **.NET microservices**, and I keep watch on its security through **DevSecOps**: checks in the pipeline, tight access and alerts on what is running.

## Secure from commit to production

<img src="./assets/pipeline.svg" width="100%" alt="Animated pipeline: commit, build, test and deploy, each paired with a security check (secret scan, dependency audit, static analysis, short-lived credentials). Pods then roll out on Kubernetes behind a web application firewall, and metrics, logs and security alerts feed back to the next commit." />

## Defence in depth

The principle I work by: in fintech, one weak layer can expose customer money and data, so no single control should be trusted on its own.

<img src="./assets/security.svg" width="100%" alt="Animated diagram: traffic crosses edge firewall rules, least-privilege identity, centrally stored secrets and a monitored runtime before reaching customer data. Hostile requests are stopped at the outer layers." />

## What I work on

| Area | In practice |
| :-- | :-- |
| 🛡️&nbsp;**DevSecOps** | Secret, dependency and code scanning in CI, web application firewalls, and credentials kept in a secrets manager |
| 🚀&nbsp;**CI/CD** | Build, test and deploy workflows for many services in one repository |
| ☸️&nbsp;**Kubernetes** | Running microservices on EKS: rollouts, scaling and right-sizing |
| 🏗️&nbsp;**Terraform** | AWS infrastructure defined, reviewed and changed as code |
| 📈&nbsp;**Observability** | Metrics, dashboards and alerts that reach the team before customers notice |
| 💰&nbsp;**Cloud&nbsp;cost** | Finding what is over-provisioned and trimming it safely |

## The manifest

```yaml
apiVersion: devsecops/v1
kind: Engineer
metadata:
  name: poojan-prajapati
  namespace: thrivos
  labels:
    domain: fintech
    architecture: microservices
spec:
  cloud: AWS
  orchestration: Kubernetes (EKS)
  infrastructure: Terraform
  pipelines: GitHub Actions
  observability: [Prometheus, Grafana, OpenTelemetry]
  securityContext:
    shiftLeft: true
    allowPrivilegeEscalation: false
    leastPrivilege: true
status:
  phase: Running
  learning: [Argo CD, GitLab CI]
```

## Toolbox

| Layer | Tools |
| :-- | :-- |
| **Platform** | <img src="https://skillicons.dev/icons?i=aws,kubernetes,docker,terraform,linux" height="44" alt="AWS, Kubernetes, Docker, Terraform, Linux" /> |
| **Delivery** | <img src="https://skillicons.dev/icons?i=githubactions,git,github,bash,python" height="44" alt="GitHub Actions, Git, GitHub, Bash, Python" /> |
| **Observability** | <img src="https://skillicons.dev/icons?i=prometheus,grafana" height="44" alt="Prometheus, Grafana" /> |
| **Security** | ![AWS IAM](https://img.shields.io/badge/AWS_IAM-8A5A00?style=flat-square) ![AWS WAF](https://img.shields.io/badge/AWS_WAF-8A5A00?style=flat-square) ![Secrets Manager](https://img.shields.io/badge/Secrets_Manager-8A5A00?style=flat-square) ![OIDC](https://img.shields.io/badge/OIDC-8A5A00?style=flat-square) ![SonarQube](https://img.shields.io/badge/SonarQube-8A5A00?style=flat-square) ![Gitleaks](https://img.shields.io/badge/Gitleaks-8A5A00?style=flat-square) ![Dependabot](https://img.shields.io/badge/Dependabot-8A5A00?style=flat-square) |
| **Workloads** | <img src="https://skillicons.dev/icons?i=dotnet,mysql" height="44" alt=".NET, MySQL" /> |

## Activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Poojan13-05&background=0A1222&border=24344F&stroke=24344F&ring=5B8DFF&fire=F0B84A&currStreakNum=F2F6FD&sideNums=F2F6FD&currStreakLabel=7AA7FF&sideLabels=7AA7FF&dates=A9B8D0&border_radius=14" alt="GitHub contribution streak" />
</p>

## Get in touch

Always happy to talk about pipelines, Kubernetes, DevSecOps or cloud security.

<a href="mailto:poojanprajapati1305@gmail.com"><img src="https://img.shields.io/badge/Email_me-2F5FD0?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me" /></a>
<img align="right" src="https://visitor-badge.laobi.icu/badge?page_id=Poojan13-05&left_color=%230A1222&right_color=%235B8DFF" alt="Visitor count" />
