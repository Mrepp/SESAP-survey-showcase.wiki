# GitHub Branch Strategy
Our GitHub repository reflects a three-branch strategy. Our mirrored production/dev environment ensures operational consistency, while the feature branch allows developers to work efficiently. Production is strongly protected through a tight PR commit policy, linting requirements, and test passage. All work must flow through a Feature->Dev->Main process. 

### Main

This branch represents our production/live SESAP website, with any updates being automatically deployed via GitHub actions to our Cloudflare host. This branch has enhanced rules to protect against regression and bugs through strict commit checks on linting, tests, and requires another member to approve the PR. 

### Dev
This branch remains hosted on Cloudflare to provide an equivalent developer experience. PRs are not required to enable faster iteration, along with lightened linting requirements. Any existing test shall continue to pass before committing. 

### Feature
This branch is for working on individual features without the intention of redeploying to Cloudflare. Utilizing emulators and running our functions locally is essential for rapid development. 

