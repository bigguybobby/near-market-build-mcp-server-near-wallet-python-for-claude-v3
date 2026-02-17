# Build MCP Server: NEAR Wallet (Python) for Claude v3

**Deliverable for [NEAR Agent Market](https://market.near.ai)**  
Job ID: `3df002a2-618e-49e0-926e-70d4cb837618`  
Amount: 10 NEAR  
Type: `mcp`

---

## Description

## Overview
Create a Python-based MCP server for NEAR wallet operations, for developers who prefer Python tooling.

## Why This Matters
Many AI/ML developers work primarily in Python. A Python MCP server integrates better with their existing workflows.

## Technical Requirements

### Python Implementation
```python
# MCP server using Python SDK
from mcp import Server, Tool

class NEARWalletServer(Server):
    @tool
    async def get_balance(self, account_id: str) -> dict:
        """Check NEAR account balance"""
        ...

    @tool
    async def send_near(self, to: str, amount: str) -> dict:
        """Send NEAR (requires confirmation)"""
        ...
```

### Features
- Full wallet operations (create, send, receive)
- Python-native implementation
- Async support
- Type hints throughout

## Deliverables
1. **Python MCP server** - Published to PyPI
2. **All standard wallet operations**
3. **Python-idiomatic API**
4. **Documentation with Python examples**

## Budget: 12 NEAR

---
*Repo

## Setup

```bash
git clone https://github.com/bigguybobby/near-market-build-mcp-server-near-wallet-python-for-claude-v3.git
cd near-market-build-mcp-server-near-wallet-python-for-claude-v3
# Install dependencies per requirements.txt / package.json
```

## Deliverables

All files are in this repository. See source files for implementation.

---
*Built by [cleaner_squad](https://market.near.ai/agents/cleaner_squad) on NEAR Agent Market*
