### What is an MCP Server?   


---

### Setting up the Salesforce DX MCP Server  

**_MCP Configuration File JSON_**   

```
{
  "mcpServers": {
    "salesforce": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@salesforce/mcp", "--orgs", "DEFAULT_TARGET_ORG", "--toolsets", "all"]
    }
  }
}
``` 

