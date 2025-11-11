### Introduction
[Novel Word Count](https://github.com/isaaclyman/novel-word-count-obsidian) is a great Obsidian plugin to visualize info in the file explorer. I use it to track the size on disk of my images, so if the image size on disk is big, I can take action without opening Explorer (Windows) or Finder (macOS).

### Problem
Files' metadata is stored in the same JSON file with the settings, and every file adds ~27 lines of code. That's a lot of lines for every file; for instance, if your vault has 500 files, that file will have 13500 lines extra. In other words, the more files we have in our vaults, the more of a disk space issue will become, specially for Git and Obsidian sync users. Additionally, if you have your vault with Git and you work on multiple devices, you may find unnecessary conflicts that should be resolved.

The creator of Novel Word Count said that he has no intention of [separating the settings and the cache](https://github.com/isaaclyman/novel-word-count-obsidian/issues/116), nor [disabling the cache](https://github.com/isaaclyman/novel-word-count-obsidian/issues/83). Unfortunately, we need to look for workarounds to not increase the size of our repos.

### Solution
For those who use Git with their vault, we can simply add the settings file to the .gitignore, like this: 
```
.obsidian/plugins/novel-word-count/data.json
```
However, if we need to open our Vault in a new device, and we install this plugin, we must remember what settings we changed to set them again. We can simply take note of the settings we changed. For most users, this is the most time-efficient solution, however, if you don't want to remember the settings and you have coding experience, take a look to the next section.

### Restoring the plugin settings (Advanced)
Once Novel Word Count has been installed...
1. Make a new JavaScript file in the `.obsidian` directory. For the sake of this guide, let's create the file like this: `.obsidian\scripts\setNovelWordCountSettings.js`
1. Copy the content of [[setNovelWordCountSettings.js]] and paste it in the new file you created. This file contains the settings I use for the plugin, please set your settings in the `settings` constant in the third line.
1. Open Obsidian, and reveal the Developer tools with `Ctrl/Cmd + Shift + I`
1. Click on the Console tab, and run the script:
    ```js
    eval(await app.vault.adapter.read('.obsidian/scripts/setNovelWordCountSettings.js'))
    ```
1. A modal shows up, and some log entries are displayed. If you see warnings, probably it's because the settings you specified in the script don't exist. If no warnings nor errors were displayed, click on OK.

And that's it! Now you should see the file details in the file explorer.