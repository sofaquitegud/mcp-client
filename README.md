# MCP Client

A Python client for interacting with Model Context Protocol (MCP) servers using Claude AI.

## Overview

This project provides a client implementation for connecting to MCP servers and using their tools through Claude's API. It supports both Python and Node.js MCP servers and provides an interactive chat interface.

## Features

- Connect to MCP servers (Python `.py` or Node.js `.js`)
- Interactive chat loop for querying Claude with MCP tools
- Automatic tool discovery and execution
- Support for multi-turn conversations with tool use

## Requirements

- Python 3.8+
- Anthropic API key
- MCP server implementation

## Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd mcp-client
```

2. Install dependencies using `uv`:
```bash
uv sync
```

Or using pip:
```bash
pip install anthropic python-dotenv mcp
```

3. Create a `.env` file with your Anthropic API key:
```bash
ANTHROPIC_API_KEY=your_api_key_here
```

## Usage

Run the client with a path to your MCP server script:

```bash
python client.py path/to/server.py
```

Or for a Node.js server:
```bash
python client.py path/to/server.js
```

Then interact with the chat interface:
```
Query: What tools do you have available?
Query: quit
```

## Project Structure

```
mcp-client/
├── client.py          # Main MCP client implementation
├── pyproject.toml     # Project dependencies
├── .env              # Environment variables (create this)
└── README.md         # This file
```

## Known Issues

⚠️ **Note**: The current `client.py` has several bugs that need to be fixed before use:
- Syntax errors in `__init__` method (lines 16-17)
- Session initialization error (line 40)
- Missing imports
- Indentation issues in `main()` function

Please fix these issues before running the client.

## How It Works

1. **Connection**: The client connects to an MCP server via stdio
2. **Tool Discovery**: Lists available tools from the server
3. **Chat Loop**: Accepts user queries and sends them to Claude
4. **Tool Execution**: When Claude wants to use a tool, the client executes it via MCP
5. **Response**: Returns Claude's response after processing tool results

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
