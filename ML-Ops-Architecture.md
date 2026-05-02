# 🏗️ Automated ML Ops Architecture

The CICD-AI-UHCC pipeline bridges the gap between raw data science and secure, compliant production.

## The Deployment Lifecycle

```mermaid
graph LR
    subgraph Dev ["1. Local"]
        D1[Lab User] -->|git push| D2[Branch]
        D3[Jupyter] -.->|nbstripout| D2
    end

    subgraph CI ["2. CI Pipeline"]
        D2 --> C1{Sec Scan}
        C1 -->|Bandit| C2[Lint]
        C2 --> C3[promptfoo]
        C3 --> C4{Approval}
    end

    subgraph CD ["3. Deployment"]
        C4 -->|Merge| CD1[Docker Build]
        CD1 --> CD2[Registry]
    end

    subgraph Envs ["4. Execution"]
        CD2 --> E1[HPC Koa/Mana]
        CD2 --> E2[Enterprise API]
    end

    %% Styling
    classDef dev fill:#e2e3e5,stroke:#41464b,stroke-width:2px;
    classDef ci fill:#cfe2ff,stroke:#084298,stroke-width:2px;
    classDef cd fill:#d1e7dd,stroke:#0f5132,stroke-width:2px;
    classDef envs fill:#fff3cd,stroke:#856404,stroke-width:2px;

    class Dev,D1,D2,D3 dev;
    class CI,C1,C2,C3,C4 ci;
    class CD,CD1,CD2 cd;
    class Envs,E1,E2 envs;
```

## Core Security Gates & CI/CD Tooling
1. **Pre-commit Hooks:** All researchers must use `nbstripout` to clear Jupyter notebook outputs before committing to ensure PHI/PII does not leak into git history.
2. **SAST Scanning:** We utilize `CodeQL` and `Dependabot` on every pull request.
3. **LLM Evaluation (`promptfoo`):** **Promptfoo** is deeply integrated into our CI/CD pipeline as the absolute standard for testing and evaluating LLM outputs. 
   - **Why it is critical:** It allows us to mathematically assert that our LLM pipelines do not leak PII, do not hallucinate medical data, and strictly adhere to deterministic behavior. It runs automated, matrixed assertions against prompts and model combinations on every Pull Request, failing the build instantly if safety thresholds drop below compliance standards.
4. **Approval Gates:** Pushing to the `main` baseline requires review from the core InfoSec team.

*All deployments must follow the [EP 2.214 Compliance](./EP-2.214-Compliance.md) mandates.*
