# Azure DevOps MCP + Copilot Automation

Automate Azure DevOps workflows using GitHub Copilot and MCP with natural language commands.

---

## Why MCP?

Instead of manually navigating Azure DevOps (ADO), switching tabs, and copy-pasting information, you can simply interact with GitHub Copilot in VS Code using natural language.

Example:
```
Create a User Story for operational support
```

Copilot automatically executes the request using MCP — no manual steps required.

---

## Security & Architecture

Unlike cloud-based solutions that require sending data externally, the Azure DevOps MCP Server runs locally within your environment, ensuring:

- Sensitive project data never leaves your network  
- Secure enterprise usage  
- Full control over execution  

---

## How It Works

The Azure DevOps MCP Server is executed using:

```
npx @azure-devops/mcp
```

No need to:
- Clone the repository  
- Build from source  
- Install globally  

`npx` handles everything dynamically at runtime.

---

## Features

- Natural language → DevOps actions  
- Create and manage work items  
- Create, update, and assign User Stories and Tasks to team members  
- Link work items (User Story ↔ Feature, Task ↔ Story)  
- Set estimates and fields dynamically  
- Automate backlog operations  
- Seamless Copilot integration  
- Secure local execution  

---

## Prerequisites

- VS Code  
- GitHub Copilot Extension  
- Node.js LTS (v20+) → https://nodejs.org  
- Azure CLI  

---

## Configuration (No Hardcoding)

This project uses environment variables to avoid hardcoding and ensure portability.

Set the following variables:

```
setx ADO_ORG your-organization-name
setx ADO_PROJECT your-project-name
setx ADO_TEAM your-team-name
setx ADO_SPRINT your-sprint-path
```

Restart terminal after setting these.

---

## Setup Steps

### 1. Verify Node.js

```
node -v
npx -v
```

---

### 2. Install Azure CLI

```
winget install --exact --id Microsoft.AzureCLI
```

Then:

```
az --version
az login
```

---

### 3. Project Setup

Create folders:

```
.vscode/
.github/
```

---

### 4. MCP Configuration

Create file: `.vscode/mcp.json`

```
{
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@azure-devops/mcp",
        "${env:ADO_ORG}",
        "-d",
        "work-items"
      ]
    }
  }
}
```

---

### 5. Copilot Instructions

Create file: `.github/copilot-instructions.md`

```
This project integrates with Azure DevOps.

Configuration:
- Organization: ${env:ADO_ORG}
- Project: ${env:ADO_PROJECT}
- Team: ${env:ADO_TEAM}
- Sprint: ${env:ADO_SPRINT}

Guidelines:
- Always use configured project, team, and sprint
- Ask for Title, Description, and Acceptance Criteria if missing
- Do not hardcode values
```

---

### 6. Start MCP Server

- Open `.vscode/mcp.json`
- Click **Start Server**

Expected logs:
- Connection state: Running  
- Starting Azure DevOps MCP Server  
- Discovered tools  

---

### 7. Enable Tools in Copilot

- Open Copilot Chat  
- Click **Configure Tools**  
- Enable Azure DevOps tools  

---

## MCP Configuration Explained

- `npx -y`  
  Runs MCP without installing globally and auto-approves execution  

- `-d work-items`  
  Enables work item operations (User Stories, Tasks, backlog)  

Other supported domains:
- repos  
- pipelines  

---

## Example Prompts

### Create User Story

```
Create a User Story:

Title: Improve logging  
Description: Enhance logging for debugging  
Acceptance Criteria: Logs added for all APIs  
Assign To: <user-email>
```

---

### Create Task with Estimate

```
Create a Task:

Parent: <user-story-id>
Title: Model Upgrade
Description: Update model version
Assign To: <user-email>
Original Estimate: 32
```

---

### Link Work Items

```
Link User Story <id> to Feature <id>
```

---

### Create Multiple Stories

```
Create 2 User Stories:

1. Title: Improve logging  
   Description: Enhance logging  
   Acceptance Criteria: Logs added  

2. Title: Add retry logic  
   Description: Retry failed API calls  
   Acceptance Criteria: Retry up to 3 times  
```

---

## Important Notes

- Run `az login` before each session  
- Restart terminal after setting environment variables  
- Avoid hardcoding values (use environment variables)  

---

## Summary

- No manual Azure DevOps navigation  
- Fully automated using Copilot  
- Secure local execution  
- Portable and reusable setup  

---