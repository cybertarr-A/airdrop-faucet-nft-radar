# Airdrop + Faucet + NFT Radar v3 🌐

An automated **n8n workflow** that aggregates crypto airdrops, faucets, and NFT drop data from multiple APIs and feeds — all in real-time.

## 🧠 Features
- Integrates data from:
  - CoinMarketCap Airdrops API
  - FaucetMonitor
  - Galxe & Zealy GraphQL
  - Airdrops.io Scraper
  - Twitter & Reddit feeds
  - NFT APIs (Zora, NFTPort, OpenSea, Magic Eden)
- Cleans, merges, and deduplicates data automatically
- Sends alerts to Telegram
- Logs data to Google Sheets for analytics

## 🛠 Setup
1. Import the JSON workflow into your n8n instance.
2. Add your credentials (replace placeholders):
   - CMC_API_KEY
   - TG_BOT_TOKEN
   - TG_CHAT_ID
3. Set the schedule trigger (default: every 6 hours).
4. Deploy and monitor in n8n UI.

## ⚠️ Security
Do **not** commit or share real API keys.
Replace with placeholders before uploading.

## 🚀 Future Upgrades
- Integration with Layer3 / RabbitHole feeds
- On-chain validation of airdrops
- AI-based ranking of drop quality
