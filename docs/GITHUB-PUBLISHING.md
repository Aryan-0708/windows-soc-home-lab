# Publishing this project to GitHub

This package contains the prepared local repository folder, including the detailed case PDFs, master summary, reviewed ATT&CK workbook, architecture diagram, SPL templates, Markdown case summaries, and six redacted Splunk screenshots. It has **not** been pushed to GitHub.

## Final local review

1. Extract the ZIP so that the `Windows-SOC-Home-Lab` folder is visible.
2. Open `README.md` and confirm the project title and links.
3. Review `PUBLICATION-CHECKLIST.md`, especially the local SMB firewall-rule cleanup note.
4. Keep the original unredacted screenshots private; this repository contains only the public redacted copies.
5. Do not add raw EVTX/PCAP files, raw event JSON, credentials, API tokens, or machine-specific Splunk/Sysmon configuration.

## Option A — GitHub Desktop

1. Install and open [GitHub Desktop](https://desktop.github.com/), then sign in.
2. Choose **File → Add Local Repository** and select the extracted `Windows-SOC-Home-Lab` folder.
3. If it is not yet a Git repository, use GitHub Desktop's **Create a repository** option for this folder. Keep the existing project files; do not initialize a second README.
4. Review the complete changed-file list. It should contain only the project files in this package.
5. Commit with a message such as `Initial Windows SOC Home Lab portfolio`.
6. Choose **Publish repository**. Confirm the repository name and description before selecting visibility.
7. Make it Public only after the local environment cleanup check and final staged-file review are complete.

## Option B — Git command line

Run these commands in PowerShell from inside the extracted project folder:

```powershell
git init
git branch -M main
git add .
git status --short
```

Review the staged-file list before committing. Do not continue if it contains raw logs, PCAP/EVTX files, local configuration, credentials, personal paths, unredacted screenshots, or unrelated files.

```powershell
git commit -m "Initial Windows SOC Home Lab portfolio"
```

Create an empty repository on GitHub, then connect it (replace the URL with your own repository URL):

```powershell
git remote add origin https://github.com/<YOUR-USERNAME>/windows-soc-home-lab.git
git push -u origin main
```

Never place a personal access token in a source file or commit. Use Git Credential Manager or GitHub Desktop's authenticated workflow.

## Suggested repository details

**Repository name:** `windows-soc-home-lab`

**Description:** `Controlled Windows SOC home lab demonstrating Sysmon and Windows Security telemetry, Splunk detection engineering, cross-source process correlation, and evidence-based MITRE ATT&CK mapping.`
