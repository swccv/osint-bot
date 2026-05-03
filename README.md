# osint-bot
import uuid
import threading
from aiogram import Bot, Dispatcher, types
from aiogram.utils import executor

from scanner import scan
from web import run

TOKEN = "8338336609:AAGp7MaOhRAIHVEO-Tc9P3-YCkalFYZRcPA"

bot = Bot(token=TOKEN)
dp = Dispatcher(bot)

@dp.message_handler()
async def handle(msg: types.Message):
    query = msg.text.strip()

    await msg.reply("🔎 Ищу информацию...")

    rid = str(uuid.uuid4())[:8]
    file_path = f"reports/{rid}.txt"

    scan(query, file_path)

    link = f"https://YOUR-APP.onrender.com/r/{rid}.txt"

    await msg.reply(f"✅ Готово:\n{link}")

def start_bot():
    executor.start_polling(dp)

if __name__ == "__main__":
    threading.Thread(target=start_bot).start()
    run()
