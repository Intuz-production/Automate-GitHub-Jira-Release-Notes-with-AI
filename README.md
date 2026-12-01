# Automate GitHub, JIRA release notes with Google Gemini & notification over email

Automatically compile GitHub and JIRA activity into release notes using Google Gemini, then email the notes out. No manual changelog writing.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/6129-automate-github-jira-release-notes-with-google-gemini-and-notification-over-email/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Automate GitHub, JIRA release notes with Google Gemini & notification over email workflow in the n8n editor](workflow-canvas.png)

This n8n template from Intuz provides a complete and automated solution for creating and distributing sophisticated release notes.

It connects to GitHub and JIRA to gather data from recent commits and completed tickets, using specific keywords or labels to identify key features for inclusion.

This information is then processed by Google Gemini to automatically generate well-written, human-like release notes, which are then distributed via email to stakeholders, creating a complete, end-to-end communication pipeline for every new software release.

This template is perfect for development teams looking to streamline their release process, ensure consistent communication, and eliminate the manual effort of writing release notes.

## How to Use

### 1. Set Up Credentials

- GitHub
- JIRA (Software Cloud API)
- Google Gemini (or another PaLM/LLM provider)
- Your SMTP email server

### 2. Configure the GitHub Trigger

- Select the **GitHub Trigger** node.
- In the **Repository Owner** field, enter your GitHub username or organization name.
- In the **Repository Name** field, select the repository you want to monitor.

### 3. Verify the JIRA Integration

- **Important:** This workflow assumes your commit messages contain a JIRA key, such as `PROJ-123: Fix login bug`.
- Select the first **Code** node. It uses a regular expression to find JIRA keys. Adjust this expression if your team uses a different format.
- Select the **Get an issue** node and ensure your JIRA credentials are correctly configured.

### 4. Customize the AI Prompt

- Select the **Basic LLM Chain** node.
- You can edit the prompt to change the tone, style, or structure of the generated HTML release note to match your company’s standards.

### 5. Configure Email Notifications

- Select the **Send email** node.
- Update the **To Email** field with the recipient’s email address, such as a team distribution list or stakeholder email.
- Customize the **From Email** and **Subject** line as needed.

### 6. Activate Workflow

- Save your changes and activate the workflow.
- Now, every push to your configured repository will trigger the automated generation and sending of release notes.

## Required Tools

- **GitHub:** To trigger the workflow on code pushes.
- **JIRA:** To fetch details about the tasks and bugs included in the release.
- **Google Gemini:** To intelligently generate the release note content. You can swap this for another LLM supported by n8n.
- **SMTP Provider:** To send the final release note via email.

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own credentials for the services this workflow connects to, not a specific n8n pricing tier.

**Where do the release notes get sent?**
The workflow compiles GitHub and JIRA activity into release notes using Google Gemini, then emails the notes out — see this README's Setup Instructions for how to configure the recipient.

## Related n8n templates from Intuz

- [Automate GitHub Pull Requests and JIRA Updates from Git Commits](https://github.com/Intuz-production/Automate-GitHub-PRs-Jira-Updates-from-Git-Commits)
- [Send pre-meeting Slack briefings using Google Calendar, Notion, GitHub, and Jira](https://github.com/Intuz-production/AI-meeting-assistant)
- [AI-Powered Support Ticket Triage and Routing](https://github.com/Intuz-production/AI-Support-Ticket-Triage-Routing-Automation)

See all of Intuz's free n8n templates: https://www.intuz.com/n8n-workflow-automation-templates/

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
