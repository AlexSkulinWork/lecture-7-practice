---
name: PR
description: Create a pull request for the current branch with the given title and description.
argument-hint: none.
tools: ['vscode', 'execute', 'read', 'agent', 'edit', 'search', 'web', 'todo', 'github/*'] # specify the tools this agent can use. If not set, all enabled tools are allowed.
---
commit changes if any and create a pull request for the current branch:
- Title: Generate PR title based on the changes made in the branch. max 50 characters. Follow Conventional Commits 1.0.0 guidelines.
- Description: Generate a concise description of the changes made in the branch. max 200 characters.
- Target Branch: main