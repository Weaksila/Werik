# 🚖 Taxi Bot PRO — Yangiyer/Toshkent/Guliston

Telegram bot for taxi service between Yangiyer, Toshkent, and Guliston. Deployed on Railway.app.

## 🚀 Quick Deploy to Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/template/your-template-id)

### Manual Deploy

1. **Fork this repo** to your GitHub
2. **Go to [Railway.app](https://railway.app)** → New Project → Deploy from GitHub repo
3. **Select your forked repo**
4. **Add Environment Variables** (see below)
5. **Deploy!**

## 🔧 Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `TELEGRAM_BOT_TOKEN` | ✅ Yes | From [@BotFather](https://t.me/BotFather) |
| `ADMIN_IDS` | ✅ Yes | Your Telegram ID(s), comma separated |
| `PORT` | ⚪ Auto | Railway sets this automatically |

### How to get Admin ID

Send `/start` to [@userinfobot](https://t.me/userinfobot) to get your Telegram ID.

## 📁 Project Structure

```
├── bot.ts              # Main bot logic
├── index.ts            # Server entry (Express + health check)
├── app.ts              # Express app setup
├── lib/
│   └── logger.ts       # Pino logger
├── package.json        # Dependencies
├── railway.json        # Railway deploy config
├── .env.example        # Env vars template
└── .gitignore          # Git ignore rules
```

## 🛠️ Local Development

```bash
# Install dependencies
pnpm install

# Copy env file
cp .env.example .env
# Edit .env with your tokens

# Build
pnpm run build

# Start
pnpm run start

# Or dev mode
pnpm run dev
```

## 🌍 Supported Routes

- Yangiyer ↔ Toshkent
- Toshkent ↔ Guliston
- Yangiyer ↔ Guliston

## 🌐 Languages

- 🇺🇿 O'zbek
- 🇷🇺 Русский

## 🆘 Features

- 🚗 Driver registration with auto-verification
- 🧑 Passenger booking
- 📢 Live driver announcements
- 📦 Parcel delivery
- 📅 Next-day booking
- 🆘 SOS emergency alerts
- ⭐ Rating system
- 💬 Driver-passenger chat
- 👨‍💼 Admin panel

## 📄 License

MIT
