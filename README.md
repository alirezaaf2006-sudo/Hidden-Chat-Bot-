# Hidden-Chat-Bot-
An anonymous Telegram chat bot built with Python that connects random users for private conversations without revealing their identities. Simple, interactive, and designed for real-time anonymous communication.

# 🤖 Anonymous Telegram Chat Bot

A Python-based anonymous Telegram chat bot that connects users randomly and allows them to communicate privately without sharing their personal identities.

## ✨ Features

- 🔒 Anonymous communication between users
- 👥 Random user matching
- 💬 Real-time message forwarding
- 🔄 Connect with new users
- 🚪 End conversations at any time
- 🗄️ Database integration for user management
- ⚡ Simple and interactive Telegram interface

## 🗄️ Database & User Management

The bot uses a database to manage users and their conversation states.

The database is responsible for:

- 👤 Storing user Telegram IDs.
- 📊 Managing user registration information.
- 🔗 Tracking active connections between users.
- 🔄 Updating user matching status.
- 💾 Keeping essential user data organized.

Each user is identified internally by their Telegram ID. This allows the bot to find the correct conversation partner and route messages between connected users.

## ⚙️ How Does It Work?

The bot follows a simple process:

1. 🚀 **Start:** The user sends `/start` to activate the bot.
2. 👤 **Registration:** The bot identifies the user and checks their database record.
3. 🔍 **Matching:** The user requests a random chat partner.
4. 🤝 **Connection:** The bot matches two available users.
5. 💬 **Messaging:** Messages are received and forwarded to the connected partner.
6. 🔄 **Disconnect:** Users can end their conversation and search for another partner.

## 🧠 Project Architecture

The project is organized into separate components:

- **Main Bot:** Handles Telegram commands and user interactions.
- **Database:** Stores and manages user information.
- **Matching System:** Finds available users and creates connections.
- **Message Handler:** Routes messages between connected users.

## 🛠️ Technologies

- 🐍 Python
- 🤖 Telegram Bot API
- 🗄️ SQLite Database
- 📦 python-telegram-bot

## 🔐 Privacy

The bot is designed to provide anonymous communication. Telegram IDs are used internally for user identification and message routing.

Personal information should not be shared with other users through the bot.

---

**Developed with Python ❤️**
