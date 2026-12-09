<div align="center">

# 🖥️ Cross-Platform CI Lab

**The same CI job on Ubuntu and Windows, side by side, to show how pipelines behave across operating systems.**

### [▶ See the workflow runs](https://github.com/Faaiz-Ali-Ahmad/CrossPlatformLab-FaaizAliAhmad/actions) · [View the workflow file](.github/workflows/multi-os-test.yml)

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)

</div>

```mermaid
flowchart LR
  P([push to master]) --> U[test-ubuntu<br/>bash]
  P --> W[test-windows<br/>PowerShell]
```

## ⚙️ Workflow: `multi-os-test.yml`
Runs on every push to `master`, with two independent jobs:

| Job | Runner | Shell | What it does |
|---|---|---|---|
| `test-ubuntu` | `ubuntu-latest` | bash | Prints OS info (`uname -a`), writes a test file and reads it back |
| `test-windows` | `windows-latest` | PowerShell | Prints OS info (`systeminfo`), writes a test file with `Out-File` and reads it back with `Get-Content` |

## 💡 What it demonstrates
- Running jobs **in parallel** on different runner operating systems
- How the **same task differs by shell**: bash vs PowerShell syntax
- Using runner environment variables (`$RUNNER_OS` vs `$env:RUNNER_OS`)

The Java project (`src/crossplatformlab`) is the NetBeans scaffold the workflow runs against.

See also: [GitHubActionsLab](https://github.com/Faaiz-Ali-Ahmad/GitHubActionsLab-FaaizAliAhmad), which covers dependent jobs and a build → test → deploy pipeline.

## 🔁 Try it yourself
Fork the repo, make any commit to `master`, and open the **Actions** tab to watch both jobs run in parallel.

---

<div align="center">

Made by **[Faaiz Ali Ahmad](https://github.com/Faaiz-Ali-Ahmad)** · [Portfolio](https://faaiz-ali-ahmad-portfolio.vercel.app) · [Pixel room](https://faaiz-ali-ahmad.github.io/) · [LinkedIn](https://www.linkedin.com/in/faaiz-ali-ahmad/) · [Let's collaborate](https://faaiz-ali-ahmad.github.io/Faaiz-Ali-Ahmad/)

</div>
