# 🍽️ Srij's Cloud Kitchen — Telegram AI Food Ordering Bot

An AI-powered Telegram bot that handles food orders automatically using n8n, OpenAI, and Google Sheets.

## 🤖 What it does
- Welcomes customers and shows menu options
- Takes orders step by step (name → item → quantity)
- Checks inventory in real time before confirming
- Saves confirmed orders to Google Sheets
- Answers FAQs and checks order status

## 🛠️ Built With
- [n8n](https://n8n.io) — workflow automation
- OpenAI GPT — AI agent
- Telegram Bot API — messaging
- Google Sheets — inventory + order management

## 🚀 How to Use
1. Import `My workflow (1).json` into your n8n instance
2. Create a Telegram bot via @BotFather and add your token
3. Connect your OpenAI API key
4. Connect your Google Sheets (Inventory + Orders tabs)
5. Activate the workflow
6. Start chatting with your bot!

## 📊 Google Sheets Structure

**Inventory Sheet:**
| Item Name | Price | Quantity | Available |

**Orders Sheet:**
| Name | Item | Quantity | Status | Description |

## 👨‍💻 Author
Built by Srijib — [@codewithroop24](https://github.com/codewithroop24)
