# fleXRPL Discord Bot Wiki

Welcome to the fleXRPL Discord Bot Wiki! This wiki serves as the central knowledge base for our GitHub-Discord integration bot.

## Quick Navigation

### Core Documentation
- [[Bot Architecture]] - Core system design and components
- [[Command Reference]] - Detailed command documentation
- [[Webhook Integration]] - GitHub webhook setup and handling
- [[Deployment Guide]] - Deployment and hosting instructions

### Contributing
- [[Development Setup]] - Setting up local development environment
- [[Code Standards]] - Coding guidelines and best practices
- [[Testing Guide]] - Testing strategy and implementation

## Getting Started

The fleXRPL Discord Bot provides seamless GitHub integration for Discord servers. This section will help you get started with the project.

### Prerequisites

- Python 3.11+
- Discord Developer Account
- GitHub Organization Admin access
- Railway.app Account

### Local Development Setup

1. Clone the repository:
```bash
git clone https://github.com/fleXRPL/flexrpl-discord-bot.git
cd flexrpl-discord-bot
```

2. Install dependencies:
```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

3. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

## Architecture Overview

The bot follows a modular architecture designed for reliability and maintainability:

### Core Components

- **Bot Layer** (`/src/bot/`)
  - Command handling
  - Event processing
  - Discord interactions

- **Webhook Handler** (`/src/handlers/`)
  - GitHub webhook processing
  - Event validation
  - Notification dispatch

- **Utilities** (`/src/utils/`)
  - Message formatting
  - Permission management
  - Configuration handling

### Technology Stack

- **Framework**: discord.py
- **API**: FastAPI
- **Security**: PyNaCl
- **Testing**: pytest

## Development Guide

### Code Structure

```
flexrpl-discord-bot/
├── src                  # Source code
│   ├── bot             # Discord bot implementation
│   ├── handlers        # Webhook and event handlers
│   └── utils           # Utility functions and helpers
├── tests               # Test suite
│   ├── bot             # Bot functionality tests
│   ├── handlers        # Handler tests
│   └── utils           # Utility function tests
└── docs                # Additional documentation
```

### Testing

Run the test suite:
```bash
pytest
```

### Code Style

We follow strict Python standards using:
- Black for code formatting
- Flake8 for linting
- isort for import sorting

## Command Reference

See our [[Command Reference]] guide for detailed bot commands documentation.

## Deployment Guide

See our [[Deployment Guide]] for details on hosting and configuration.

## Support

- [Open an Issue](https://github.com/fleXRPL/flexrpl-discord-bot/issues)
- [Discussion Forum](https://github.com/fleXRPL/flexrpl-discord-bot/discussions)

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/fleXRPL/flexrpl-discord-bot/blob/main/LICENSE) file for details.

---

*This documentation is maintained by the fleXRP team.*

[[_TOC_]]
