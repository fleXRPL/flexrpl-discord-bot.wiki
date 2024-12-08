# Testing Guide

## Overview
This guide outlines the testing strategy and practices for the fleXRPL Discord Bot project, including unit tests, integration tests, and end-to-end testing.

## Testing Structure

### Directory Layout
```
tests/
├── unit/
│   ├── test_bot.py
│   ├── test_commands.py
│   └── test_webhooks.py
├── integration/
│   ├── test_discord_api.py
│   └── test_github_webhooks.py
├── fixtures/
│   ├── discord_payloads.py
│   └── github_payloads.py
└── conftest.py
```

## Test Dependencies

### Required Packages
```bash
# Install test dependencies
pip install pytest pytest-asyncio pytest-cov pytest-mock httpx

# Verify installation
pytest --version
```

## Writing Tests

### Unit Tests

```python
# test_commands.py
import pytest
from discord.ext import commands
from bot.cogs.github import GitHubCog

class TestGitHubCommands:
    @pytest.fixture
    async def cog(self, bot):
        return GitHubCog(bot)

    @pytest.mark.asyncio
    async def test_subscribe_command(self, cog, ctx):
        # Arrange
        repo_name = "fleXRPL/flexrpl-discord-bot"
        
        # Act
        await cog.subscribe(ctx, repo_name)
        
        # Assert
        assert ctx.send.called
        assert "Successfully subscribed" in ctx.send.call_args[0][0]
```

### Integration Tests

```python
# test_discord_api.py
import pytest
from bot.client import DiscordBot

class TestDiscordIntegration:
    @pytest.mark.asyncio
    async def test_bot_startup(self, bot):
        # Test bot initialization
        assert bot.is_ready()
        assert len(bot.guilds) >= 0

    @pytest.mark.asyncio
    async def test_command_registration(self, bot):
        # Test command registration
        assert "subscribe" in bot.all_commands
        assert "webhook" in bot.all_commands
```

## Test Fixtures

### Discord Fixtures

```python
# conftest.py
import pytest
from discord.ext import commands

@pytest.fixture
async def bot():
    bot = commands.Bot(command_prefix="!")
    await bot._async_setup_hook()
    return bot

@pytest.fixture
def ctx(bot):
    return MockContext(bot)
```

### GitHub Webhook Fixtures

```python
# fixtures/github_payloads.py
ISSUE_PAYLOAD = {
    "action": "opened",
    "issue": {
        "number": 1,
        "title": "Test Issue",
        "body": "Test body"
    },
    "repository": {
        "full_name": "fleXRPL/flexrpl-discord-bot"
    }
}

PR_PAYLOAD = {
    "action": "opened",
    "pull_request": {
        "number": 1,
        "title": "Test PR",
        "body": "Test body"
    }
}
```

## Running Tests

### Basic Test Execution

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/unit/test_commands.py

# Run tests with specific marker
pytest -m "asyncio"
```

### Coverage Reports

```bash
# Generate coverage report
pytest --cov=src --cov-report=html

# View coverage report
open htmlcov/index.html
```

## Mocking

### Discord API Mocking

```python
# test_bot.py
from unittest.mock import AsyncMock, patch

@pytest.mark.asyncio
async def test_message_handling(bot):
    with patch('discord.Client.send_message') as mock_send:
        mock_send.return_value = AsyncMock()
        # Test message handling
        await bot.process_commands(mock_message)
        assert mock_send.called
```

### GitHub Webhook Mocking

```python
# test_webhooks.py
from unittest.mock import patch

def test_webhook_processing():
    with patch('bot.webhooks.process_webhook') as mock_process:
        # Test webhook processing
        result = process_github_webhook(ISSUE_PAYLOAD)
        assert mock_process.called
```

## Testing Best Practices

### 1. Test Organization
- Group related tests in classes
- Use descriptive test names
- Follow Arrange-Act-Assert pattern

### 2. Async Testing
- Use `pytest.mark.asyncio`
- Properly handle coroutines
- Mock async functions correctly

### 3. Test Isolation
- Use fixtures for setup/teardown
- Avoid test interdependence
- Clean up resources properly

## CI/CD Integration

### GitHub Actions Configuration

```yaml
# .github/workflows/test.yml
name: Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install -r requirements-dev.txt
      - name: Run tests
        run: |
          pytest --cov=src
```

## Performance Testing

### Load Testing

```python
# test_performance.py
import asyncio
import pytest

@pytest.mark.performance
async def test_webhook_processing_performance():
    start_time = asyncio.get_event_loop().time()
    # Process multiple webhooks
    await process_multiple_webhooks(100)
    duration = asyncio.get_event_loop().time() - start_time
    assert duration < 5.0  # Should process 100 webhooks in under 5 seconds
```

## Troubleshooting Tests

### Common Issues

1. **Async Test Failures**
   - Check event loop usage
   - Verify async/await usage
   - Check fixture scopes

2. **Mock Issues**
   - Verify mock paths
   - Check return values
   - Validate call counts

3. **Coverage Problems**
   - Check excluded paths
   - Verify test execution
   - Review branch coverage

---

*This documentation is maintained by the fleXRP team.* 