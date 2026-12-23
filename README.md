<img src="./assets/hero.svg" width="100%" alt="Poojan Prajapati, DevOps Engineer at Thrivos. Shipping secure fintech microservices on AWS. Based in Vadodara, India." />

I'm a DevOps engineer at **Thrivos**. I work on the pipelines, Kubernetes clusters and AWS infrastructure behind a **fintech** product built on **.NET, Next.js and Node.js microservices**, and I keep watch on its security through **DevSecOps**: checks in the pipeline, tight access and alerts on what is running.

## Secure from commit to production

<img src="./assets/pipeline.svg" width="100%" alt="Animated pipeline: commit, build, test and deploy, each paired with a security check (secret scan, dependency audit, static analysis, short-lived credentials). Pods then roll out on Kubernetes behind a web application firewall, and metrics, logs and security alerts feed back to the next commit." />

## What I work on

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Area | In practice |
| :-: | :-- | :-- |
| <img src="./assets/icon-security.svg" width="40" height="40" alt="Security shield" /> | **DevSecOps** | Secret, dependency and code scanning in CI, web application firewalls, and credentials kept in a secrets manager |
| <img src="https://skillicons.dev/icons?i=githubactions" width="40" height="40" alt="GitHub Actions" /> | **CI/CD** | Build, test and deploy workflows for many services in one repository |
| <img src="https://skillicons.dev/icons?i=kubernetes" width="40" height="40" alt="Kubernetes" /> | **Kubernetes** | Running .NET, Next.js and Node.js microservices on EKS: rollouts, scaling and right-sizing |
| <img src="https://skillicons.dev/icons?i=terraform" width="40" height="40" alt="Terraform" /> | **Terraform** | AWS infrastructure defined, reviewed and changed as code |
| <img src="https://skillicons.dev/icons?i=grafana" width="40" height="40" alt="Grafana" /> | **Observability** | Metrics, dashboards and alerts that reach the team before customers notice |
| <img src="./assets/icon-cost.svg" width="40" height="40" alt="Falling cost chart" /> | **Cloud&nbsp;cost** | Finding what is over-provisioned and trimming it safely |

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
  workloads: [.NET, Next.js, Node.js]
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
| **Workloads** | <img src="https://skillicons.dev/icons?i=dotnet,nextjs,nodejs,mysql" height="44" alt=".NET, Next.js, Node.js, MySQL" /> |

## Activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Poojan13-05&background=0A1222&border=24344F&stroke=24344F&ring=5B8DFF&fire=F0B84A&currStreakNum=F2F6FD&sideNums=F2F6FD&currStreakLabel=7AA7FF&sideLabels=7AA7FF&dates=A9B8D0&border_radius=14" alt="GitHub contribution streak" />
</p>

## Get in touch

Always happy to talk about pipelines, Kubernetes, DevSecOps or cloud security.

<a href="mailto:poojanprajapati1305@gmail.com"><img src="https://img.shields.io/badge/Email_me-2F5FD0?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me" /></a>
<img align="right" src="https://visitor-badge.laobi.icu/badge?page_id=Poojan13-05&left_color=%230A1222&right_color=%235B8DFF" alt="Visitor count" />
