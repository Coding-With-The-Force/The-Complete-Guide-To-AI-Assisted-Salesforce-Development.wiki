### Prep Work

To make sure we are actually able to do Salesforce development in Claude we need to first make sure that we have both Node.js and the Salesforce CLI installed. 

1) [You can download Node.js here](https://nodejs.org/en/download)      
2) Once you have Node.js installed you can open Windows Powershell (or your mac or linux alternatives) and run the command below to install the Salesforce CLI:    
```
npm install @salesforce/cli --global
```


### What is the Cursor IDE and How to Download it

The Cursor IDE is just a fork of the VSCode IDE with an additional AI agent layer placed on top of it. It looks and feels very similar to VSCode, but its auto-complete functionality is light years better, and their AI agents integrate better with the IDE.  

To install the Cursor IDE just navigate to [the Cursor home page here and click the Download button](https://cursor.com/home)

---

### How to Install Salesforce VSCode plugins in the Cursor IDE   

Thankfully, since Cursor is just a fork of VSCode, this is super easy! After you install cursor and create your first project, you'll just click the extensions icon in the upper left corner of the screen and search for and install the "Salesforce Extension Pack". After you do that you're good to go!   

![Extension Installation Location](https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/blob/main/wiki-images/SFExtensions.JPG)

---

### How to setup a Salesforce Project 

Using Cursor there are three ways to setup a Salesforce Project:

1) If you work off of a source driven development model, you can just clone the repo and get started instantly! Just open a new Cursor IDE window and click the "Clone Repo" button and input the url of your repo. Shazaam!   

![Repo Setup](https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/blob/main/wiki-images/CursorRepo.JPG)    

2) If you still work off an org based model, after you install the Salesforce plugins, you can just do things the old fashioned way and hit ctrl+shift+p and use the "SFDX:Create Project" command. That still works!

3) After setting up the [Salesforce SFDX MCP Server](https://github.com/salesforcecli/mcp) with Cursor (outlined in another wiki page on this wiki, it takes like 5 minutes max), you can copy and paste the prompt below into the AI agent chat window and it'll set everything up for you in just a couple seconds!

Agent prompt to setup a Salesforce project if you're still using an Org based development model: 

``` 
Please do the following things in order:

1) Setup this folder to match a Salesforce sfdx project using the "sf project generate" Salesforce cli command and make sure to add a manifest file to the project. Name the project "TempDirectory". If you believe there was an error creating the project or its manifest file please check with me before attempting to create them again.

2) After the project is created, move all files from the "TempDirectory" directory to its parent directory and delete the "TempDirectory" directory. If you believe you have failed moving files or deleting the directory please check with me first before attempting to move the files or delete the directory again.

3) Set my default org for this Salesforce project to the Default Dev Hub in the Salesforce CLI. If you believe you have failed to set the default org for this project, please check with me first prior to attempting to set it again.

4) Pull all metadata from my org into this project that is specified in the package.xml file. If you believe the metadata retrieval has failed stop and ask me first before attempting to retrieve the metadata again.  
```

![Project Prompt Location](https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/blob/main/wiki-images/CursorSFProjPrompt.JPG)