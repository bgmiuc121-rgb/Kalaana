# Telegram Bot

A Telegram bot for managing attack requests with admin approval system, MongoDB database, and external API integration.

## Features

- 🔐 User approval system with expiration dates
- 👑 Admin commands for user management
- 📊 Attack statistics and logging
- 🚫 Blocked ports validation
- 💾 MongoDB database for persistent storage
- 🔄 24/7 deployment ready (Railway, Heroku, etc.)

## Prerequisites

- Python 3.11 or higher
- MongoDB database (Atlas or local)
- Telegram Bot Token (from @BotFather)
- External API endpoint with authentication key

## Environment Variables Setup

Create a `.env` file in the root directory with the following variables:

```env
BOT_TOKEN=8757176401:AAHiHonxtFxyeI57UNDWv0HmIOze43xqavk
MONGODB_URI=mongodb+srv://nittukhatripvt_db_user:<db_password>@cluster0.hpsuewn.mongodb.net/?appName=Cluster0
DATABASE_NAME=mogodb
API_URL=https://your-api-domain.com
API_KEY=8757176401:AAHiHonxtFxyeI57UNDWv0HmIOze43xqavk
ADMIN_IDS=7789694239
```
