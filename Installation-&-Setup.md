## Prerequisites
1. [Python](https://www.python.org/downloads/windows/)
2. A basic understanding of the command line

## Installation 
1. Clone the repository with ```git clone https://github.com/yannickgloster/discord-10man.git```
2. Enter the directory with ```cd discord-10man```
3. Install the required packages with ```pip install -r requirements.txt```
   * If there are issues with the installation, the following are the required packages you can go and install individually:
     - [discord.py 1.4.1](https://pypi.org/project/discord.py/)
     - [discord.py[voice] 1.4.1](https://pypi.org/project/discord.py/)
     - [python.valve 0.2.1](https://pypi.org/project/python-valve/)
     - [steam 1.0.2](https://steam.readthedocs.io/en/stable/intro.html#)
4. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
5. Create a new application
6. Create a new bot
7. Copy the bot token
8. Rename config_example.json to config.json and fill in all your details.
9. Run the bot with ```python3 bot.py```

## Adding the Discord bot to your server
1. On the [Discord Developer Portal](https://discord.com/developers/applications), go to your bot and then click on 0Auth2
2. Select bot
3. Under bot permissions select:
   * Everything under Text Permissions
     - Send Messages
     - Send TTS Messages
     - Manage Messages
     - Embed Links
     - Attach Files
     - Read Message History
     - Mention Everyone
     - Use External Emojis
     - Add Reactions
   * Move Members
4. Copy the link and then open in a new tab