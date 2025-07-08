### The Guide to Setting up the Cursor IDE and Claude for Salesforce Development

***

_**WARNING:**_ Prior to doing ANYTHING in this wiki, be aware, the pricing model for ALL of these tools are deceptive. Anything but the highest paid plan (typically $100-$200+) will result in you running out of prompts lightning quick (less than a few hours most likely) and will require you to pay per request which gets expensive fast. If you are creating simple apps for extremely simple systems, or random small personal development projects, your prompts may last much longer, but in an enterprise system where you need a ton of context with each agent transaction you will run out of tokens quick (for instance, I found out the hard way that asking an LLM to update profiles and permission sets will blow your budget because of the thousands of lines of xml that takes up tons of tokens).   

***

In this wiki we will go over everything you need to know to both setup the Cursor IDE for development in the Salesforce ecosystem, as well as how to prep your project to be able to prompt AI Cursor agents to create high quality code for your Salesforce org.   


**_Table of Contents:_**   

1) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/01)-How-to-Install-and-Setup-the-Cursor-IDE-for-Salesforce-Development" target="_blank">How to install and Setup the Cursor IDE for Salesforce Development</a>   

2) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/02)-How-to-setup-the-Salesforce-DX-MCP-Server-for-faster-development" target="_blank">How to setup the Salesforce DX MCP Server for faster development</a>   

3) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/03)-How-to-setup-and-effectively-prompt-Cursor's-AI-Agents" target="_blank">How to setup and effectively prompt Cursor's AI Agents</a>   

4) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/04)-Techniques-to-help-refine-AI-agent-output" target="_blank">Techniques to help refine AI agent output</a>

5) <a href="https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/wiki/05)-How-to-create-slash-commands-for-Claude" target="_blank">How to create slash commands for Claude</a>
