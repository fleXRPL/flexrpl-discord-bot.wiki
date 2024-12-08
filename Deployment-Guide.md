# Deployment Guide

## Overview
This guide covers the deployment process for the fleXRPL Discord Bot using Railway.app as the primary hosting platform.

## Prerequisites

### Required Accounts
- Railway.app account
- GitHub account with repository access
- Discord Developer account

### Required Information
- Discord Bot Token
- GitHub Webhook Secret
- Environment Variables

## Railway.app Deployment

### 1. Initial Setup

1. Log into Railway.app
2. Create new project:
   ```bash
   # From dashboard
   New Project → Deploy from GitHub repo
   ```

3. Select repository:
   ```
   fleXRPL/flexrpl-discord-bot
   ```

### 2. Environment Configuration

```bash
# Required Variables
DISCORD_BOT_TOKEN=your_bot_token
GITHUB_WEBHOOK_SECRET=your_webhook_secret
ENVIRONMENT=production
LOG_LEVEL=INFO
```

### 3. Build Configuration

```toml
# railway.toml
[build]
builder = "nixpacks"
buildCommand = "pip install -r requirements.txt"

[deploy]
startCommand = "python src/bot/main.py"
healthcheckPath = "/health"
healthcheckTimeout = 5
restartPolicyType = "on-failure"
restartPolicyMaxRetries = 3
```

## Production Settings

### 1. Discord Bot Configuration

1. Update Discord Developer Portal settings:
   - Set production bot name
   - Enable privileged intents
   - Update OAuth2 redirect URIs

2. Configure bot permissions:
   ```
   - Send Messages
   - Embed Links
   - Attach Files
   - Read Message History
   - Add Reactions
   ```

### 2. Webhook Configuration

1. Update GitHub webhook endpoints:
   ```
   https://your-production-url.railway.app/webhook
   ```

2. Configure webhook settings:
   - Content Type: application/json
   - Secret: Match GITHUB_WEBHOOK_SECRET
   - SSL verification: Enabled

## Monitoring Setup

### 1. Health Checks

```python
@app.get("/health")
async def health_check():
    return {
        "status": "healthy",
        "version": VERSION,
        "uptime": get_uptime()
    }
```

### 2. Logging Configuration

```python
# logging_config.py
LOGGING = {
    'version': 1,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
            'formatter': 'standard'
        }
    },
    'formatters': {
        'standard': {
            'format': '%(asctime)s [%(levelname)s] %(name)s: %(message)s'
        }
    },
    'loggers': {
        '': {
            'handlers': ['console'],
            'level': 'INFO'
        }
    }
}
```

## Scaling Configuration

### 1. Resource Allocation

```yaml
# railway.yaml
services:
  discord-bot:
    resources:
      cpu: 1x
      memory: 512MB
      scaling:
        min_instances: 1
        max_instances: 2
```

### 2. Rate Limiting

```python
RATE_LIMIT_CONFIG = {
    'webhook_requests': 100,  # per minute
    'discord_commands': 50,   # per minute
    'api_requests': 1000      # per hour
}
```

## Backup and Recovery

### 1. Database Backups

```bash
# Automated backup schedule
0 */6 * * * railway run backup:create

# Retention policy
backup:retain --days 7
```

### 2. Recovery Procedures

1. Environment restoration:
   ```bash
   railway env import backup.env
   ```

2. Service restoration:
   ```bash
   railway up --service discord-bot
   ```

## Security Measures

### 1. Production Safeguards

- SSL/TLS encryption
- Rate limiting
- IP whitelisting
- Request validation

### 2. Secret Management

```bash
# Rotate secrets regularly
railway secrets rotate --service discord-bot

# Audit secret access
railway secrets audit-log
```

## Deployment Checklist

### Pre-deployment
- [ ] Update environment variables
- [ ] Test all commands
- [ ] Verify webhook configurations
- [ ] Check resource allocation
- [ ] Review security settings

### Deployment
- [ ] Deploy to staging
- [ ] Run integration tests
- [ ] Verify monitoring
- [ ] Deploy to production
- [ ] Verify health checks

### Post-deployment
- [ ] Monitor error rates
- [ ] Check command responses
- [ ] Verify webhook delivery
- [ ] Test backup procedures

## Troubleshooting

### Common Issues

1. **Deployment Failures**
   - Check build logs
   - Verify dependencies
   - Review environment variables

2. **Connection Issues**
   - Check Discord API status
   - Verify network configuration
   - Review Railway.app status

3. **Performance Issues**
   - Monitor resource usage
   - Check rate limits
   - Review logging data

## Maintenance

### Regular Tasks

1. Weekly:
   - Review logs
   - Check resource usage
   - Verify backups

2. Monthly:
   - Rotate secrets
   - Update dependencies
   - Review scaling settings

3. Quarterly:
   - Security audit
   - Performance review
   - Documentation update

---

*This documentation is maintained by the fleXRP team.* 