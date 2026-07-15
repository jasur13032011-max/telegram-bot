# telegram-bot
Mana, so'ralgan talablar asosida tayyorlangan to'liq loyiha strukturasi va kodlar. Bu yerda aiogram v3.x versiyasidan foydalanilgan.

1. Loyiha Strukturasi
Sizning loyihangiz quyidagi ko'rinishda bo'lishi kerak:

Plaintext
my_telegram_bot/
│
├── .venv/               # Virtual muhit (virtual env)
├── .env                 # Maxfiy tokenlar
├── .gitignore           # Git uchun istisnolar
├── main.py              # Botning asosiy kodi
└── requirements.txt     # Kerakli kutubxonalar ro'yxati
2. Muhitni Sozlash va Kutubxonalar
Dastlab terminalda virtual muhitni yarating va kerakli kutubxonalarni o'rnating:

Bash
# Virtual muhit yaratish
python -m venv .venv

# Virtual muhitni faollashtirish
# Windows uchun:
.venv\Scripts\activate
# Linux/macOS uchun:
source .venv/bin/activate

# Kerakli kutubxonalarni o'rnatish
pip install aiogram python-dotenv
3. Konfiguratsiya Fayllari
.env fayli
Ushbu faylga @BotFatherdan olgan tokeningizni yozing:

Code snippet
BOT_TOKEN=1234567890:ABCdefGhIJKlmNoPQRsTUVwxyZ
.gitignore fayli
Telegram Bot Token kabi maxfiy ma'lumotlar GitHub'ga chiqib ketmasligi uchun .gitignore fayliga quyidagilarni yozamiz:

Plaintext
.venv/
.env
__pycache__/
*.pyc
4. Bot Kodi (main.py)
Quyidagi kodda barcha handlerlar, HTML formatlash va DefaultBotProperties sozlamalari o'z aksini topgan:

Python
import os
import asyncio
import logging
from dotenv import load_dotenv
from aiogram import Bot, Dispatcher, types, F
from aiogram.filters import Command
from aiogram.enums import ParseMode
from aiogram.client.default import DefaultBotProperties

# .env faylini yuklash
load_dotenv()
BOT_TOKEN = os.getenv("BOT_TOKEN")

# Loggingni sozlash
logging.basicConfig(level=logging.INFO)

# Bot va Dispatcher obyektlarini yaratish
# HTML formatlash sukut bo'yicha yoqiladi
bot = Bot(
    token=BOT_TOKEN, 
    default=DefaultBotProperties(parse_mode=ParseMode.HTML)
)
dp = Dispatcher()


# /start handleri
@dp.message(Command("start"))
async def cmd_start(message: types.Message):
    await message.answer(
        f"Salom, <b>{message.from_user.full_name}</b>!\n"
        f"Botga xush kelibsiz! Bot imkoniyatlarini ko'rish uchun /help buyrug'ini yuboring."
    )


# /help handleri
@dp.message(Command("help"))
async def cmd_help(message: types.Message):
    help_text = (
        "<b>Mavjud buyruqlar ro'yxati:</b>\n\n"
        "⚡ /start - Botni ishga tushirish\n"
        "ℹ️ /info - Bot haqida ma'lumot\n"
        "🆔 /id - Sizning ID raqamingiz\n"
        "❓ /help - Ushbu yordam oynasi"
    )
    await message.answer(help_text)


# /info handleri (Bot.get_me() yordamida ma'lumot olish)
@dp.message(Command("info"))
async def cmd_info(message: types.Message):
    # Bot haqida ma'lumot olish
    bot_info = await bot.get_me()
    
    info_text = (
        f"🤖 <b>Bot haqida ma'lumot:</b>\n\n"
        f"• <b>Nomi:</b> <i>{bot_info.first_name}</i>\n"
        f"• <b>Username:</b> @{bot_info.username}\n"
        f"• <b>ID:</b> <code>{bot_info.id}</code>\n\n"
        f"<i>Ushbu bot aiogram v3 yordamida yaratildi.</i>"
    )
    await message.answer(info_text)


# /id handleri
@dp.message(Command("id"))
async def cmd_id(message: types.Message):
    await message.answer(
        f"Sizning ID: <code>{message.from_user.id}</code>\n"
        f"Ushbu chat ID: <code>{message.chat.id}</code>"
    )


# Echo handleri (Barcha matnli xabarlarni qaytaruvchi va HTML formatni ko'rsatuvchi handler)
@dp.message(F.text)
async def echo_handler(message: types.Message):
    # Foydalanuvchi yozgan xabarni HTML formatlash bilan qaytaramiz
    echo_text = (
        f"Siz yozdingiz:\n"
        f"• Qalin (Bold): <b>{message.text}</b>\n"
        f"• Kursiv (Italic): <i>{message.text}</i>\n"
        f"• Kod (Code): <code>{message.text}</code>"
    )
    await message.answer(echo_text)


# Botni ishga tushirish
async def main():
    print("Bot muvaffaqiyatli ishga tushdi!")
    await dp.start_polling(bot)

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        print("Bot to'xtatildi.")
5. Botni ishga tushirish
Terminalda quyidagi buyruq orqali botni yurgizishingiz mumkin:

Bash
python main.py
