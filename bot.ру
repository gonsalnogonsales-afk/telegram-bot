
import os
import json
from telegram import Update
from telegram.ext import (
    Application,
    CommandHandler,
    ChatMemberHandler,
    ContextTypes,
)

TOKEN = os.getenv("BOT_TOKEN")
GROUP_ID = -5394894949
DATA_FILE = "data.json"


def load_data():
    try:
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    except (FileNotFoundError, json.JSONDecodeError):
        return {"joins": 0}


def save_data(data):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(data, f)


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Բարև։ Օգտագործիր /invite հրավերի հղում ստանալու համար։"
    )


async def invite(update: Update, context: ContextTypes.DEFAULT_TYPE):
    link = await context.bot.create_chat_invite_link(
        chat_id=GROUP_ID,
        member_limit=1
    )
    await update.message.reply_text(
        f"Քո հրավերի հղումն է՝\n{link.invite_link}"
    )


async def stats(update: Update, context: ContextTypes.DEFAULT_TYPE):
    data = load_data()
    await update.message.reply_text(
        f"Ընդհանուր միացումներ՝ {data['joins']}"
    )


async def track_member(update: Update, context: ContextTypes.DEFAULT_TYPE):
    member = update.chat_member
    old = member.old_chat_member.status
    new = member.new_chat_member.status

    if old in ("left", "kicked") and new in ("member", "restricted"):
        if member.new_chat_member.user.id == context.bot.id:
            return

        data = load_data()
        data["joins"] += 1
        save_data(data)


def main():
    if not TOKEN:
        raise RuntimeError("BOT_TOKEN is missing")

    app = Application.builder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("invite", invite))
    app.add_handler(CommandHandler("stats", stats))
    app.add_handler(
        ChatMemberHandler(track_member, ChatMemberHandler.CHAT_MEMBER)
    )

    app.run_polling(allowed_updates=Update.ALL_TYPES)


if __name__ == "__main__":
    main()
