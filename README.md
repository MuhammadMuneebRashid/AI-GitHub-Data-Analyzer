# GitHub Repository Analyzer using n8n

An AI-powered workflow built with **n8n** that automatically analyzes GitHub repositories and sends a summary via email.

## Features

- 📧 Monitors Gmail for incoming repository links.
- 🔗 Fetches GitHub repository information using the GitHub API.
- 🤖 Uses Google Gemini to analyze repository data.
- 📊 Generates a concise repository summary.
- ✉️ Sends the analysis back to the email sender automatically.
- ⚡ Fully automated with no manual intervention.

## Workflow Overview

1. Gmail Trigger detects a new email.
2. Extract the GitHub repository URL from the email.
3. Make an HTTP request to the GitHub API.
4. Pass the repository data to Google Gemini.
5. Generate an AI-powered analysis.
6. Email the analysis back to the original sender.

## Technologies Used

- n8n
- GitHub REST API
- Google Gemini 2.5 Flash
- Gmail API
- HTTP Request Node
- AI Agent (LangChain)

## Workflow Diagram

```
Gmail Trigger
      │
      ▼
 Edit Fields
      │
      ▼
 HTTP Request (GitHub API)
      │
      ▼
 Google Gemini AI Agent
      │
      ▼
 Send Email
```

## Use Cases

- Repository analysis
- Developer productivity
- GitHub project reviews
- Automated repository reporting
- AI-powered codebase insights

## Requirements

- n8n
- Gmail OAuth credentials
- Google Gemini API credentials
- GitHub repository URL

## Installation

1. Clone this repository.
2. Import the workflow JSON into n8n.
3. Configure Gmail OAuth credentials.
4. Configure Google Gemini credentials.
5. Activate the workflow.
6. Send an email containing a GitHub repository URL.

## Example

Input Email

```
https://github.com/owner/repository
```

Output Email

- Repository overview
- Owner information
- Repository statistics
- Programming language
- Stars and forks
- AI-generated summary

## Future Improvements

- README analysis
- Commit history analysis
- Contributor statistics
- Repository health score
- Issue and pull request insights
- Code quality metrics
- Support for GitLab and Bitbucket repositories

## License

This project is licensed under the MIT License.

## Author
Muneeb

<img width="1920" height="1080" alt="GitHub Repository Analyzer project" src="https://github.com/user-attachments/assets/0e94c7f0-aefc-4b45-9e62-4f173420400c" />


Created using n8n, GitHub API, and Google Gemini to automate GitHub repository analysis.
