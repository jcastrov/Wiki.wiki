### Introduction
[Novel Word Count](https://github.com/isaaclyman/novel-word-count-obsidian) is a useful Obsidian plugin that displays file information directly in the file explorer. I primarily use it to monitor image file sizes, allowing me to identify large files without opening Windows Explorer or macOS Finder.

### The Problem: Storage Bloat
The plugin stores file metadata alongside settings in a single JSON file, with each file adding approximately **27 lines** of data. This quickly becomes problematic:
- 500 files = **13,500 extra lines**
- Creates disk space issues, especially for Git and Obsidian Sync users
- Can cause unnecessary merge conflicts in multi-device workflows

The developer has confirmed no plans to [separate settings from cache](https://github.com/isaaclyman/novel-word-count-obsidian/issues/116) or [disable caching](https://github.com/isaaclyman/novel-word-count-obsidian/issues/83), so we need alternative solutions.

### Simple Solution: Git Ignore
For Git users, add the plugin's data file to your .gitignore:
```
.obsidian/plugins/novel-word-count/data.json
```

**Considerations:**
- When setting up a new device, you'll need to reconfigure plugin settings
- Keep notes on your preferred settings for easy restoration
- This approach works well for most users

### Advanced Solution: Semi-Automated Settings Restoration
If you prefer automated settings management and have coding experience:

1. Create Script File here: `.obsidian\scripts\setNovelWordCountSettings.js`
1. Copy content from [[setNovelWordCountSettings.js]] and modify the `settings` with your preferences.
1. Open Obsidian, and reveal the Developer tools with `Ctrl/Cmd + Shift + I`
1. Click on the Console tab, and run the script:
    ```js
    eval(await app.vault.adapter.read('.obsidian/scripts/setNovelWordCountSettings.js'))
    ```
1. A modal shows up, and some log entries are displayed. If you see warnings, probably it's because the settings you specified in the script don't exist. If no warnings nor errors were displayed, click on OK.

And that's it! Now you should see the file details in the file explorer.

Note: The advanced method requires manual script execution when setting up new devices, but preserves your preferences without bloating your repository.