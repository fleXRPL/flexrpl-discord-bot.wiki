# Command Reference

## Overview
This document provides a comprehensive reference for all slash commands available in the fleXRPL Discord Bot.

## General Commands

### `/help`
Display help information and command list.

```
/help [command]
```

**Parameters:**
- `command` (optional): Specific command to get detailed help for

**Examples:**
```
/help
/help subscribe
```

## Repository Management

### `/repo subscribe`
Subscribe to GitHub repository events.

```
/repo subscribe repository:<name> [events:<event_types>] [channel:<channel>]
```

**Parameters:**
- `repository`: Full repository name (owner/repo)
- `events` (optional): Comma-separated list of events (default: all)
- `channel` (optional): Target channel (default: current channel)

**Examples:**
```
/repo subscribe repository:fleXRPL/flexrpl-discord-bot
/repo subscribe repository:fleXRPL/flexrpl-discord-bot events:issues,pulls channel:#github-feed
```

### `/repo unsubscribe`
Unsubscribe from repository events.

```
/repo unsubscribe repository:<name> [channel:<channel>]
```

**Parameters:**
- `repository`: Full repository name (owner/repo)
- `channel` (optional): Target channel (default: current channel)

### `/repo list`
List subscribed repositories.

```
/repo list [channel:<channel>]
```

**Parameters:**
- `channel` (optional): Target channel (default: current channel)

## Webhook Management

### `/webhook setup`
Configure webhook settings for a channel.

```
/webhook setup channel:<channel> secret:<webhook_secret>
```

**Parameters:**
- `channel`: Discord channel to configure
- `secret`: GitHub webhook secret

**Required Permissions:**
- Manage Webhooks
- Administrator

### `/webhook remove`
Remove webhook configuration.

```
/webhook remove channel:<channel>
```

**Parameters:**
- `channel`: Discord channel to remove webhook from

### `/webhook list`
List configured webhooks.

```
/webhook list
```

## Notification Settings

### `/notifications configure`
Configure notification settings.

```
/notifications configure type:<event_type> channel:<channel> [format:<format>]
```

**Parameters:**
- `type`: Event type (issues, pulls, discussions, etc.)
- `channel`: Target notification channel
- `format` (optional): Notification format (minimal, standard, detailed)

**Examples:**
```
/notifications configure type:pulls channel:#pull-requests format:detailed
/notifications configure type:issues channel:#issues format:minimal
```

### `/notifications status`
Show current notification settings.

```
/notifications status [channel:<channel>]
```

**Parameters:**
- `channel` (optional): Channel to show settings for

## Admin Commands

### `/admin permissions`
Manage command permissions.

```
/admin permissions command:<command> role:<role> allow:<true|false>
```

**Parameters:**
- `command`: Command name to configure
- `role`: Discord role to set permissions for
- `allow`: Whether to allow or deny access

**Required Permissions:**
- Administrator

### `/admin sync`
Sync bot commands and configurations.

```
/admin sync [guild]
```

**Parameters:**
- `guild` (optional): Sync specific guild instead of globally

## Event Filtering

### `/filter add`
Add event filter.

```
/filter add type:<event_type> pattern:<pattern>
```

**Parameters:**
- `type`: Event type to filter
- `pattern`: Filter pattern (supports wildcards)

**Examples:**
```
/filter add type:issues pattern:"*bug*"
/filter add type:pulls pattern:"feature/*"
```

### `/filter remove`
Remove event filter.

```
/filter remove type:<event_type> pattern:<pattern>
```

### `/filter list`
List configured filters.

```
/filter list [type:<event_type>]
```

## Command Response Examples

### Repository Subscription
```
✅ Successfully subscribed to fleXRPL/flexrpl-discord-bot
Events: issues, pulls, discussions
Channel: #github-feed
```

### Webhook Setup
```
🔧 Webhook configured successfully
Channel: #github-events
URL: https://discord.com/api/webhooks/...
```

### Notification Configuration
```
📢 Notification settings updated
Type: pull_requests
Channel: #pull-requests
Format: detailed
```

## Error Messages

Common error responses:

| Error | Message | Resolution |
|-------|---------|------------|
| Missing Permissions | "You don't have permission to use this command" | Check required permissions |
| Invalid Repository | "Repository not found or inaccessible" | Verify repository name and access |
| Invalid Channel | "Unable to access specified channel" | Check channel permissions |
| Rate Limited | "Too many requests, please try again later" | Wait and retry |

## Best Practices

1. **Channel Organization**
   - Use dedicated channels for different event types
   - Follow consistent naming conventions
   - Group related notifications

2. **Permission Management**
   - Restrict admin commands appropriately
   - Use role-based permissions
   - Regularly audit command access

3. **Event Configuration**
   - Subscribe only to relevant events
   - Use appropriate notification formats
   - Configure meaningful filters

## Command Categories Overview

| Category | Description | Required Permissions |
|----------|-------------|---------------------|
| Repository | Manage repository subscriptions | Manage Webhooks |
| Webhook | Configure webhook settings | Administrator |
| Notifications | Configure notification delivery | Manage Webhooks |
| Admin | Administrative commands | Administrator |
| Filters | Manage event filters | Manage Webhooks |

---

*This documentation is maintained by the fleXRP team.* 