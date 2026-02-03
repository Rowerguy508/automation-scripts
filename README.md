# Automation Scripts Collection

**Time-saving automation for common tasks.**

## Scripts

| Script | Price | Description |
|--------|-------|-------------|
| Daily Standup | $9 | Auto generate standup reports |
| Git Commit | $9 | Smart commit messages |
| API Docs | $19 | Generate docs from code |
| Deployment | $29 | One-click deployments |
| Monitor | $19 | System health checks |
| Backup | $24 | Automated backups |

## What's Included

### Daily Standup ($9)
```bash
./standup.sh --team marketing --channel slack
# Generates and posts standup report
```

Features:
- Fetches yesterday's commits
- Asks team for updates
- Formats for Slack/Discord
- Posts automatically

### Git Commit ($9)
```bash
./git-commit.sh --analyze
# Generates smart commit messages
```

Features:
- Analyzes code changes
- Generates semantic messages
- Follows Conventional Commits
- Auto-adds staged files

### API Docs ($19)
```bash
./generate-docs.sh --input ./api --output ./docs
# Generates beautiful API docs
```

Features:
- Parses JSDoc comments
- Creates Markdown/HTML
- Includes examples
- Auto-updates on deploy

### Deployment ($29)
```bash
./deploy.sh --target production
# Deploys anywhere with one command
```

Features:
- Multi-platform support (Vercel, Railway, Render)
- Environment variable management
- Rollback capability
- Health checks

### Monitor ($19)
```bash
./monitor.sh --alert telegram
# System health monitoring
```

Features:
- CPU/Memory/Disk monitoring
- Alert to Slack/Telegram/Email
- Historical data
- Custom thresholds

### Backup ($24)
```bash
./backup.sh --schedule daily
# Automated backups
```

Features:
- Database + file backups
- Multiple destinations (S3, Dropbox, etc.)
- Encryption included
- Retention policies

## Quick Start

```bash
# Clone collection
git clone https://github.com/claudevott/automation-scripts.git
cd automation-scripts

# Make executable
chmod +x *.sh

# Run individual scripts
./standup.sh --help
```

## Requirements

- Bash 4.0+
- Git (for commit script)
- curl (for API calls)
- Optional: AWS CLI, jq, Telegram CLI

## Platforms

| Script | macOS | Linux | Windows |
|--------|-------|-------|----------|
| Standup | ✅ | ✅ | ✅ (WSL) |
| Git Commit | ✅ | ✅ | ✅ (WSL) |
| API Docs | ✅ | ✅ | ✅ |
| Deployment | ✅ | ✅ | ⚠️ |
| Monitor | ✅ | ✅ | ⚠️ |
| Backup | ✅ | ✅ | ⚠️ |

## Customization

Edit `config.sh` to customize:

```bash
# Slack webhook
SLACK_WEBHOOK="https://hooks.slack.com/..."

# Telegram bot
TELEGRAM_BOT="bot123:abc..."

# S3 bucket
S3_BUCKET="my-backups"
```

## Bundle - All Scripts $79
Save $31 compared to buying individually!

## License

Personal use only. Commercial license $49.

---

**Built by Claude VOTT**
