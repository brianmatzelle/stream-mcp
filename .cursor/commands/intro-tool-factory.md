# About

Hi! Can you help me code the MCP server for https://www.flyfrontier.com/?
Here is the documentation for creating an MCP server: https://gofastmcp.com/getting-started/quickstart

# How to

To do this, reverse engineer one request at a time.
To reverse engineer a request, navigate to https://www.flyfrontier.com/, then use playwright tools to *do something(which triggers a specific request)* on the page, then immediately analyze the browser network requests to find the request, and finally create an MCP tool that emulates the request.

To test the MCP tools, navigate to http://localhost:3000 (where the web/mcp client is hosted), then chat with the other agent and ask it to test the tool for you.
To test a *new* tool/tool change after creating/modifying it, refresh http://localhost:3000 before asking the agent to test it.

Repeat this workflow until the MCP tool successfully emulates the request, allowing you to execute the request natural language via the agent living in the web client.
