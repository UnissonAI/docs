# Snyk Discovery Document — UnissonAI

**Date:** June 2025
**Prepared for:** Tom Achache, CTO
**Rollout type:** Startup (15 engineers)
**Driver:** General security hygiene

---

## 1. Business-Critical Application

| Application | Repository | Priority |
|---|---|---|
| Core Product | `UnissonAI/product` (private) | High |

**Scope note:** The `UnissonAI/docs` public repository is out of scope for this rollout.

---

## 2. Tech Stack (detected from repo)

| Layer | Technology | Snyk Test Type |
|---|---|---|
| Backend | Python (pyproject.toml, requirements.txt, Alembic, pytest) | Snyk Open Source, Snyk Code |
| Frontend | Next.js + TypeScript (Vercel-deployed) | Snyk Open Source, Snyk Code |
| Browser Extension | `extension/` directory | Snyk Open Source, Snyk Code |
| Widget | `widget/` directory | Snyk Open Source, Snyk Code |
| Containers | Docker (backend Dockerfile, docker-compose.dev.yml, docker-compose.prod.yml) | Snyk Container |
| Infrastructure | AWS (AWS_DEPLOYMENT_GUIDE.md present) | Snyk IaC (recommended) |

---

## 3. Points of Contact

| Responsibility | Owner | Notes |
|---|---|---|
| Snyk org setup and admin | Tom Achache (CTO) | |
| GitHub token generation | Tom Achache (CTO) | Needs repo read/write scope |
| CI/CD pipeline modifications | Tom Achache (CTO) | `.github/` workflows directory present |
| Developer trial group | TBD | Recommend selecting 2-3 engineers from the team as first wave |
| Security posture reporting | Tom Achache (CTO) | |
| Open source license policy | Default Snyk policy | Not a current priority |

**Flag:** The developer trial group is not yet named. Tom should identify 2-3 engineers to pilot the IDE plugin and PR checks before rolling out to all 15.

---

## 4. Recommended Snyk Rollout Sequence

Given the stack, this is the suggested order:

1. **Connect GitHub integration** - import `UnissonAI/product` into Snyk org
2. **Snyk Open Source** - scan `requirements.txt` (Python) and `package.json` (Node/Next.js) for vulnerable dependencies
3. **Snyk Code** - static analysis across Python backend and TypeScript frontend
4. **Snyk Container** - scan the backend Docker image
5. **Snyk IaC** - scan AWS infrastructure configs (if Terraform or CloudFormation files exist)

---

## 5. Open Items to Chase Down

| Item | Owner | Status |
|---|---|---|
| GitHub integration token created in Snyk | Tom Achache | Pending |
| 2-3 pilot engineers identified | Tom Achache | TBD |
| CI/CD Snyk test step added to `.github/` workflows | Tom Achache | Pending |
| Confirm whether IaC files (Terraform/CloudFormation) exist in repo | Tom Achache | TBD |
