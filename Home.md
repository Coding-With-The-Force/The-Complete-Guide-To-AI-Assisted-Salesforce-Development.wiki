### The Guide to Setting up the Cursor IDE and Claude for Salesforce Development

***

_**IMPORTANT NOTE:**_ Prior to doing ANYTHING in this wiki, be aware, the pricing model for pretty much ALL of these paid AI agent tools are somewhat deceptive. Anything but the highest paid plan (typically $100-$200+) will result in you running out of prompts lightning quick (less than a day of development time potentially) in an enterprise codebase, and will require you to pay per request which gets expensive fast. This issue is exacerbated in Salesforce due to configuration items often being thousands of lines of xml, so anytime it updates an object or a profile you will likely burn through thousands of tokens.

However, If you are creating simple apps for extremely simple systems, or random small personal development projects, your token allocations will likely last much longer, but in an enterprise system where you need a ton of context with each agent transaction you will likely run out of tokens quick (for instance, I found out the hard way that asking an LLM to update profiles and permission sets will blow your budget because of the thousands of lines of xml that take up tons of tokens).   

In Salesforce environments (unless you are on the highest paid plans for these AI tools) I would suggest writing prompts that make it clear that it is NEVER to touch or review configuration without explicit instruction to do so.

***

In this wiki we will go over everything you need to know to both setup the Cursor IDE for development in the Salesforce ecosystem, as well as how to prep your project to be able to prompt AI Cursor agents to create high quality code for your Salesforce org.   


**_Table of Contents:_**   

1) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/01)-How-to-Install-and-Setup-the-Cursor-IDE-for-Salesforce-Development" target="_blank">How to install and Setup the Cursor IDE for Salesforce Development</a>   

2) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/02)-How-to-setup-the-Salesforce-DX-MCP-Server-for-faster-development" target="_blank">How to setup the Salesforce DX MCP Server for faster development</a>   

3) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/03)-How-to-setup-and-effectively-prompt-Cursor's-AI-Agents" target="_blank">How to setup and effectively prompt Cursor's AI Agents</a>   

4) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/04)-Techniques-to-help-refine-AI-agent-output" target="_blank">Techniques to help refine AI agent output</a>

5) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/05)-How-to-create-slash-commands-for-Claude" target="_blank">How to create slash commands for Claude</a>
