# Vocab Bot

A Discord bot that analyzes how people talk in a server. It tracks the words members use in their messages and turns them into vocabulary statistics: most-used words, repeated phrases, vocabulary range, and a leaderboard ranking members by the variety of their vocabulary.

<img width="1362" height="614" alt="image" src="https://github.com/user-attachments/assets/1decbf8c-2134-4f52-b8fd-24484652dd27" />



## Why I built it

I wanted to see what everyday conversation data could reveal about how people communicate. Chat messages are messy, informal text, so the project was a hands-on way to practice collecting, cleaning, and analyzing text data, and to present the results in a way non-technical users find fun and easy to read.

## Features

- **Word usage stats:** each member's most frequently used words, with common filler words (stop words) filtered out
- **Repeated words and phrases:** the words and short phrases a member repeats most
- **Vocabulary range:** unique words used compared with total words, so members who write a lot don't automatically rank highest
- **Speaking patterns:** [message length, activity by time of day, most active channels — keep only what the bot does]
- **Leaderboard:** ranks members in the server by vocabulary range
- **Server-wide stats:** the server's most popular words overall

## Commands

| Command | What it does |
|---|---|
| `[!stats @user]` | Shows a member's top words and vocabulary range |
| `[!repeats @user]` | Shows a member's most repeated words and phrases |
| `[!leaderboard]` | Ranks members by vocabulary range |
| `[!serverstats]` | Shows the most used words across the server |
| `[!help]` | Lists all commands |

<!-- Replace with the bot's actual command names and prefix (or slash commands) -->

## How it works

1. **Collect:** the bot extracts voice transcriptions of users in the channel speaking and records messages posted in servers.
2. **Clean:** each message is lowercased, stripped of punctuation, links, emojis, and mentions, then split into words. Stop words such as "the" and "and" are removed for word-frequency stats.
3. **Store:** word counts are saved per user and per server in [SQLite].
4. **Analyze:** when a command runs, the bot calculates the requested stats from the stored counts.
5. **Respond:** results are posted back to the channel as a formatted Discord embed.

```
Discord message ─► clean & split into words ─► store counts per user ─► command ─► calculate stats ─► embed reply
```

## Vocabulary score

The leaderboard ranks members by vocabulary range:

```
vocabulary range = unique words used / total words used
```

[Explain any adjustment you made, for example a minimum word count before a member appears on the leaderboard, so a member with three messages doesn't rank first.]

## Tech stack

- **Python** [version]
- **discord.py** for connecting to Discord and handling commands
- **[NLTK / spaCy]** for tokenizing text and removing stop words
- **[collections.Counter]** for word counts
- **[SQLite / DuckDB]** for storage & transformation

  Future Use
- **[pandas / matplotlib]** for analysis or charts 

## Setup

## Project structure

```
[repo-name]/
├── [main.py]          # starts the bot and registers commands
├── [analysis.py]      # text cleaning and stats calculations
├── [storage.py]       # saving and loading word counts
├── requirements.txt
├── .env.example       # template for the bot token
└── README.md
```

## Privacy

This bot reads message text in the channels it has access to.

- It stores **word counts**, not full messages. [Confirm this is true; if it stores full messages, say so.]
- Only add it to servers where members know it's running.
- The bot token is kept in a `.env` file, which is listed in `.gitignore` and never committed.

## What I learned

- Handling real, messy text: slang, typos, emojis, links, and mentions
- Choosing a fair ranking metric, since raw word counts reward whoever talks most
- Working with an event-driven API (Testing), current the bot acts based on command from users
- Storing and updating counts efficiently as messages come in

## Future improvements

- Slash commands instead of prefix commands
- Charts of a member's vocabulary over time
- Sentiment analysis of messages
- A web dashboard for server stats
- Deploying the bot so it runs continuously
- API connect to LLM Agent for better transcription and analysis of users.
