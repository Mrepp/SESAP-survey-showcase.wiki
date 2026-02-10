# GitHub Branch Strategy
Our GitHub repository reflects a three-branch strategy. Our mirrored production/dev environment ensures operational consistency, while the feature branch allows developers to work efficiently. Production is strongly protected through a tight PR commit policy, linting requirements, and test passage. All work must flow through a Feature->Dev->Main process. 

```mermaid
flowchart TB
    %% Branches
    F[Feature Branch<br/>Local Development]
    D[Dev Branch<br/>Staging / Cloudflare]
    M[Main Branch<br/>Production / Cloudflare]

    %% Feature rules
    F -->|Merge when feature is stable| D

    %% Dev rules
    D -->|Continuous Deployment<br/>Integration testing| D
    D -->|Pull Request<br/>Lint + Tests<br/>Peer Approval| M

    %% Main rules
    M -->|Automatic CD<br/>Live Site| M

    %% Styling
    classDef feature fill:#f3f3f3,stroke:#555,stroke-width:1px;
    classDef dev fill:#e8f0ff,stroke:#4a6cf7,stroke-width:1px;
    classDef main fill:#e8fff1,stroke:#2e8b57,stroke-width:1px;

    class F feature;
    class D dev;
    class M main;
```

### Main

This branch represents our production/live SESAP website, with any updates being automatically deployed via GitHub actions to our Cloudflare host. This branch has enhanced rules to protect against regression and bugs through strict commit checks on linting, tests, and requires another member to approve the PR. 

### Dev
This branch remains hosted on Cloudflare to provide an equivalent developer experience. PRs are not required to enable faster iteration, along with lightened linting requirements. Any existing test shall continue to pass before committing. 

### Feature
This branch is for working on individual features without the intention of redeploying to Cloudflare. Utilizing emulators and running our functions locally is essential for rapid development. 

