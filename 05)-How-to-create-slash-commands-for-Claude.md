### What is a Claude slash command and why use it?

Claude slash commands are a great way to containerize and easily call prompts that you might frequently use. For example, a detailed prompt on how to write apex test classes in your org. You might wanna write a bucket load of those. Why constantly make a gigantic prompt over and over again to tell Claude how to properly write a test class to your orgs specifications when you can just call a slash command, pass that slash command the name of the apex class you want a test class written for, and be done in a few seconds instead?

---

### Prep work for using Claude slash commands   

These slash commands (at least the ones I'm outlining below) ONLY work for Claude, so make sure your Cursor agent is actually using a Claude model. You can check out the image below to see where you need to click to change the model you are using.


![Claude Model Selection](https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/blob/main/wiki-images/ClaudeModel.JPG)

---

### Setting up the directory for Claude slash commands

To be able to feed slash commands directly to your Claude powered AI agents you'll need to setup the following in your Salesforce project folder:

1) In your project you need to create a folder named ".claude"   
2) Inside the ".claude" folder you need to create another folder called "commands"   
3) To organize your commands you can create sub-folders inside your "commands folder. You can check out my example sub-folders I use [here](https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/tree/main/commands)  

---

### How to Create a Claude slash command   

To create a claude slash command, inside your "commands" folder (or one of its sub folders) you need to create a markdown file that is named, "your-command-name.md" (you can obviously change your-command-name to anything you want it to be instead).   

Inside the markdown file, you'll format it in the following way (there is an example slash command I have built [here as well](https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/blob/main/commands/salesforce/apex-common/refactor-to-apex-common.md)):   

```
---
description: Description of what this command is used for
---

### Your task   

The detail of the task you would like the AI agent to do on your behalf (make sure you are thorough and go into detail about what you want your agent to accomplish in this task).

```

---

### How to call a Claude slash command   

To call your Claude slash command, in the AI agent window you'll type the following:   

```
/commands/sub-folder-name/markdownfilename argumentsToPassToCommand

```
That's all you're gonna pass it and then you're done! Yay! Here's an image of the whole thing in action:

![slash command](https://github.com/Coding-With-The-Force/Salesforce-Cursor-IDE-Claude-AI-Setup-Guide/blob/main/wiki-images/slashCommand.JPG)
---

### How to pass arguments to a Claude slash command   

To pass arguments to a Claude slash command you need to do two things:   

1) In your markdown file, wherever you want an argument to be dynamically added to the markdown file, add the follow text "#$ARGUMENTS". Anywhere you place this in the markdown file, the value of the argument you pass to the slash command will replace it.   

2) When you send your slash command to the AI agent make sure to append an argument to the end of it like so: "/commands/sub-folder-name/markdownfilename argumentToPassToCommand".    

3) That's it, now you can pass arguments! 

---

### More Slash Command Info   

There's obviously even more you can do with slash commands, and there are even a ton of pre-built ones! You can check out the Anthropic docs about them [here.](https://docs.anthropic.com/en/docs/claude-code/slash-commands)  

 