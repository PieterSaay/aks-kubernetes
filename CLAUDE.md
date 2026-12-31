# Kubernetes Field Manual (repo: aks-kubernetes)

Learning site for Kubernetes on AKS: 28 stages, from containers to certification prep, with a worked example.

## Stack
One page, `index.html`, with its own CSS and JavaScript, plus `architecture.png`. No build step and no packages.

## Commands
- Open `index.html` in a browser.
- There are no automated tests.

## Rules
- Explain the concept before the commands.
- Keep the 28 stages in order; later stages build on earlier ones.
- Use placeholders in examples. Never add real subscription ids, tenant ids or secrets.

## Deployment
A push to `main` or `claude/aks-kubernetes-learning-dashboard-rgoki5` publishes the whole repo folder to GitHub Pages, including this file.

## Current focus
Not set. Last work (2026-07-30): worked example steps 5 to 8 (identity, Azure DevOps and the pipeline).
