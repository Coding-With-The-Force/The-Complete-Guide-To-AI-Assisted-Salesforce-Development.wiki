### What is a Model Context Protocol (MCP) Server?   

I'm gonna simplify this quite a bit, but an MCP server is basically just a way to provide your AI assistants some additional refined context and/or access to the system (or systems) that you are working with.  

In our case it makes it considerably easier to work with our Salesforce orgs. Without connecting the Salesforce SFDX MCP Server the quality and reliability of your AI agent's output will be considerably worse (and I mean by quite a bit).   

If you want way more info on the ins and outs of MCP, you can get way more information [here](https://www.anthropic.com/news/model-context-protocol).

---

### Setting up the Salesforce DX MCP Server in Cursor

To setup the [Salesforce DX MCP Server](https://github.com/salesforcecli/mcp) with Cursor you just need to do the following:   

1) Navigate to File -> Preferences -> Cursor Settings -> Tools and Integrations   
2) Click the "New MCP Server" button

![New MCP Server Image](https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/blob/main/wiki-images/mcp.JPG)
   
3) Copy and paste the JSON below into the mcp.json file
4) Save the file and you're done!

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

![MCP JSON URL](https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/blob/main/wiki-images/mcpJSON.JPG)

---

