# Copilot CLI Workshop

![GitHub Copilot CLI banner](GuidedLab/Copilot%20CLI/assets/copilot-cli-banner.svg)

> 🚀 Copilot in VS Code helps you inside the editor.
>
> 💻 Copilot CLI helps you across the wider developer workflow.

A hands-on workshop for learning GitHub Copilot CLI alongside Playwright end-to-end testing, built on a Node.js/Express web application.

## What Is Copilot CLI?

GitHub Copilot CLI brings Copilot into the terminal — use it when the task is more than just editing code.

- 🔎 Exploring a repository
- 🧪 Running shell commands
- 🌿 Working with Git
- 🧭 Handling multi-step work from one prompt
- 🔁 Taking a GitHub task through implementation and review

**Simple rule of thumb:**
- Use **VS Code Copilot** when you are mainly reading, writing, and editing code in files.
- Use **Copilot CLI** when the task includes terminal commands, Git workflows, planning, or full task execution.

## Overview

This workshop walks through using the GitHub Copilot CLI to enhance your command-line workflow, while also exploring Playwright for browser automation and testing on a kid-friendly learning app covering topics such as alphabet, numbers, colors, shapes, and animals.

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later)
- [npm](https://www.npmjs.com/)
- A GitHub Copilot subscription

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/CopilotLabs007/copilot-cli-workshop.git
   cd copilot-cli-workshop
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Install Playwright browsers**

   ```bash
   npx playwright install
   ```

4. **Start the app**

   ```bash
   npm start
   ```

   The app will be available at `http://localhost:3000`.

5. **Run the tests**

   ```bash
   npm test
   ```

## Available Scripts

| Script | Description |
|--------|-------------|
| `npm start` | Start the Express server |
| `npm run dev` | Start with nodemon (auto-reload) |
| `npm test` | Run all Playwright tests |
| `npm run test:headed` | Run tests with browser UI visible |
| `npm run test:playground` | Run playground feature tests only |
| `npm run test:quiz` | Run quiz feature tests only |
| `npm run lint` | Lint source files |
| `npm run lint:fix` | Auto-fix lint issues |

## Project Structure

```
app.js                  # Express application entry point
views/                  # EJS templates (layout, topics, quiz, playground)
public/                 # Static assets (CSS, JS)
tests/                  # Playwright test specs and page objects
GuidedLab/              # Workshop lab guides and instructions
```

## Workshop Lab

The guided lab is located in [`GuidedLab/Copilot CLI/`](GuidedLab/Copilot%20CLI/). It covers:

- Installing and authenticating the GitHub Copilot CLI
- Using Copilot CLI commands (`tell`, `explain`, `help`)
- Switching models and agents
- Working with MCP (Model Context Protocol)

## Why Copilot CLI?

- 🔄 Reduces context switching between terminal, GitHub, and editor
- 🧩 Handles tasks that mix code, commands, and Git
- ⚡ Helps new contributors understand a repo faster
- 🧠 Supports longer sessions instead of one-off prompts
- 🤖 Makes repeatable engineering tasks easier to automate
- 📌 Plan mode to think before making changes
- 💾 Session memory and resume support for longer tasks
- 🔌 MCP support to connect external systems such as GitHub

## Resources

- [GitHub Copilot CLI Docs](https://docs.github.com/en/copilot/github-copilot-in-the-cli)
- [Playwright Documentation](https://playwright.dev/)
- [Express.js](https://expressjs.com/)
- [GitHub Copilot](https://github.com/features/copilot)

## License

ISC
