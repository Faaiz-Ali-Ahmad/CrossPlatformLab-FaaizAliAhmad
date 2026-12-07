# 🖥️ Cross-Platform CI Lab

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)

A GitHub Actions lab that runs the same job on **Ubuntu** and **Windows** runners in parallel, to show how CI behaves differently across operating systems.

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
