# MCP Code Review (Demo Project)

## What is MCP?
Model Context Protocol (MCP) is a lightweight standard that lets AI models call tools and connect to external data sources in a consistent, structured way.

## What this project does
This project contains a simple MCP server and client to demonstrate:
- Fetching GitHub repository metadata
- Reading a file from a GitHub repository
- Searching local documentation files

## Project structure
```
mcp-code-review/
├── README.md
├── requirements.txt
├── .env
├── server.py
├── client.py
└── docs/
    ├── api_guide.md
    └── setup_guide.md
```

## Setup
1. Create a virtual environment.
2. Install dependencies:
      pip install -r requirements.txt
   
3. Configure environment variables in `.env`:
   
   GITHUB_TOKEN=
   GITHUB_OWNER=
   GITHUB_REPO=
   

## Run the server

python server.py


## Run the client
In a new terminal:

python client.py --test-all

