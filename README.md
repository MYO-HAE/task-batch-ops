# Task Batch Ops

A dashboard for batch operations on Notion tasks. Built to address the "overdue P1 tasks piling up" problem.

## Features

- **Stats Overview**: Total tasks, overdue, P1 priority, due soon
- **Quick Filters**: Click stat cards or use dropdown filters
- **Batch Operations**: Select multiple tasks and:
  - Reschedule (set new due date)
  - Reprioritize (change priority level)
  - Move to In Progress
  - Close (mark as Done)
- **Search**: Filter tasks by name
- **Direct Links**: Click task names to open in Notion

## Usage

1. Open the dashboard
2. Select tasks using checkboxes (or "Select All")
3. Choose a batch action from the floating bar
4. Confirm the operation

## Tech Stack

- Pure HTML/CSS/JS (no build step)
- Uses existing Notion Proxy Worker for API access
- Deployed to Cloudflare Pages

## Deployment

```bash
wrangler pages deploy . --project-name=task-batch-ops
```

## Live URL

See CHANGELOG.md for current deployment URL.
