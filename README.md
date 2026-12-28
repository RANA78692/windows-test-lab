# windows-test-lab

A legitimate GitHub Actions Windows testing environment.

- Runner: `windows-2022` (standard GitHub-hosted runner)
- Purpose: display Windows version, RAM, CPU, disk, PowerShell version, and network connectivity in workflow logs
- Launch: Actions tab > **Windows Test Lab** > Run workflow
- This is a CI test job only. It is not an RDP host, does not install remote-access services, and terminates automatically when the job finishes or times out.
- No passwords, tokens, or credentials are stored in this repository.

## Free usage notes
Public repositories get free GitHub Actions minutes on standard GitHub-hosted runners, subject to GitHub's fair-use / terms. Each job runs on a fresh runner and ends when the workflow completes; there is no persistent session to reconnect to. Run it again from Android via github.com > this repo > Actions > Windows Test Lab > Run workflow.
