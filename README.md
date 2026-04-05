import logging
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes, MessageHandler, filters
import sqlite3
import random

# Настройка логирования
logging.basicConfig(format='%(asctime)s - %(name)s - %(levelname)s - %(message)s', level=logging.INFO)

# ID администратора по умолчанию
ADMIN_IDS = [6599965092]

# Инициализация БД
def init_db():
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute('''CREATE TABLE IF NOT EXISTS users
                  (user_id INTEGER PRIMARY KEY, username TEXT, balance REAL, mining_power REAL)''')
    cursor.execute('''CREATE TABLE IF NOT EXISTS lottery
                  (id INTEGER PRIMARY KEY, participants TEXT, winner_id INTEGER, amount REAL)''')
    conn.commit()
    conn.close()

init_db()
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("Играть 🎮", callback_data="play")],
        [InlineKeyboardButton("Чат игроков 💬", url="https://t.me/bytecoinschat")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text(
        "🚀 Салам, майнер!\n\n"
        "Bytecoin ждёт: кликай, собирай, топай в рейтинге.\n"
        "Апгрейд → доход ↑ → крипто‑царь.\n\n"
        "Погнали? 🎮",
        reply_markup=reply_markup
    )

async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    if query.data == "play":
        await show_game_menu(query, context)
        async def show_game_menu(query, context):
    keyboard = [
        [InlineKeyboardButton("🪙 Майнить", callback_data="mine")],
        [InlineKeyboardButton("🏆 Топ игроков", callback_data="top")],
        [InlineKeyboardButton("🛍 Магазин", callback_data="shop")],
        [InlineKeyboardButton("💸 Перевести", callback_data="transfer")]
    ]
    await query.edit_message_text(
        "Добро пожаловать в игру!\n"
        "Нажмите на кнопку, чтобы продолжить:",
        reply_markup=InlineKeyboardMarkup(keyboard)
    )
  async def mine(query, context):
    user_id = query.from_user.id
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    
    # Получаем текущую мощность майнинга
    cursor.execute("SELECT mining_power FROM users WHERE user_id=?", (user_id,))
    result = cursor.fetchone()
    mining_power = result[0] if result else 1.0
    
    # Начисляем монеты
    earned = mining_power
    cursor.execute("INSERT OR IGNORE INTO users (user_id, username, balance, mining_power) VALUES (?, ?, ?, ?)",
                   (user_id, query.from_user.username, earned, mining_power))
    cursor.execute("UPDATE users SET balance = balance + ? WHERE user_id = ?", (earned, user_id))
    conn.commit()
    conn.close()
    
    await query.answer(f"Вы заработали {earned} Bytecoin!")
    await show_game_menu(query, context)
    async def top_players(query, context):
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute("SELECT username, balance FROM users ORDER BY balance DESC LIMIT 30")
    top = cursor.fetchall()
    conn.close()
    
    message = "🏆 Топ 30 игроков:\n"
    for i, (username, balance) in enumerate(top, 1):
        message += f"{i}. {username}: {balance} Bytecoin\n"
    
    await query.edit_message_text(message)
    async def shop(query, context):
    keyboard = [
        [InlineKeyboardButton("Улучшить майнинг (+0.5) — 100 Bytecoin", callback_data="upgrade_mining")],
        [InlineKeyboardButton("Назад ◀️", callback_data="back_to_menu")]
    ]
    await query.edit_message_text("🛍 Магазин улучшений:", reply_markup=InlineKeyboardMarkup(keyboard))

async def upgrade_mining(query, context):
    user_id = query.from_user.id
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute("SELECT balance, mining_power FROM users WHERE user_id=?", (user_id,))
    result = cursor.fetchone()
    balance, mining_power = result if result else (0, 1.0)
    
    if balance >= 100:
        cursor.execute("UPDATE users SET balance = balance - 100, mining_power = mining_power + 0.5 WHERE user_id = ?", (user_id,))
        conn.commit()
        await query.answer("Улучшение успешно куплено!")
    else:
        await query.answer("Недостаточно средств!")
    conn.close()
    await shop(query, context)
    import logging
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes, MessageHandler, filters
import sqlite3
import random

# Настройка логирования
logging.basicConfig(format='%(asctime)s - %(name)s - %(levelname)s - %(message)s', level=logging.INFO)

# ID администратора по умолчанию
ADMIN_IDS = [6599965092]

# Инициализация БД
def init_db():
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute('''CREATE TABLE IF NOT EXISTS users
                  (user_id INTEGER PRIMARY KEY, username TEXT, balance REAL, mining_power REAL)''')
    cursor.execute('''CREATE TABLE IF NOT EXISTS lottery
                  (id INTEGER PRIMARY KEY, participants TEXT, winner_id INTEGER, amount REAL)''')
    conn.commit()
    conn.close()

init_db()
Шаг 3. Стартовое сообщение и кнопка «Играть»
python



async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("Играть 🎮", callback_data="play")],
        [InlineKeyboardButton("Чат игроков 💬", url="https://t.me/bytecoinschat")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text(
        "🚀 Салам, майнер!\n\n"
        "Bytecoin ждёт: кликай, собирай, топай в рейтинге.\n"
        "Апгрейд → доход ↑ → крипто‑царь.\n\n"
        "Погнали? 🎮",
        reply_markup=reply_markup
    )

async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    if query.data == "play":
        await show_game_menu(query, context)
Шаг 4. Игровое меню
python
async def show_game_menu(query, context):
    keyboard = [
        [InlineKeyboardButton("🪙 Майнить", callback_data="mine")],
        [InlineKeyboardButton("🏆 Топ игроков", callback_data="top")],
        [InlineKeyboardButton("🛍 Магазин", callback_data="shop")],
        [InlineKeyboardButton("💸 Перевести", callback_data="transfer")]
    ]
    await query.edit_message_text(
        "Добро пожаловать в игру!\n"
        "Нажмите на кнопку, чтобы продолжить:",
        reply_markup=InlineKeyboardMarkup(keyboard)
    )
Шаг 5. Майнинг (кликер)
python



async def mine(query, context):
    user_id = query.from_user.id
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    
    # Получаем текущую мощность майнинга
    cursor.execute("SELECT mining_power FROM users WHERE user_id=?", (user_id,))
    result = cursor.fetchone()
    mining_power = result[0] if result else 1.0
    
    # Начисляем монеты
    earned = mining_power
    cursor.execute("INSERT OR IGNORE INTO users (user_id, username, balance, mining_power) VALUES (?, ?, ?, ?)",
                   (user_id, query.from_user.username, earned, mining_power))
    cursor.execute("UPDATE users SET balance = balance + ? WHERE user_id = ?", (earned, user_id))
    conn.commit()
    conn.close()
    
    await query.answer(f"Вы заработали {earned} Bytecoin!")
    await show_game_menu(query, context)
Шаг 6. Топ игроков
python



async def top_players(query, context):
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute("SELECT username, balance FROM users ORDER BY balance DESC LIMIT 30")
    top = cursor.fetchall()
    conn.close()
    
    message = "🏆 Топ 30 игроков:\n"
    for i, (username, balance) in enumerate(top, 1):
        message += f"{i}. {username}: {balance} Bytecoin\n"
    
    await query.edit_message_text(message)
Шаг 7. Магазин улучшений
python



async def shop(query, context):
    keyboard = [
        [InlineKeyboardButton("Улучшить майнинг (+0.5) — 100 Bytecoin", callback_data="upgrade_mining")],
        [InlineKeyboardButton("Назад ◀️", callback_data="back_to_menu")]
    ]
    await query.edit_message_text("🛍 Магазин улучшений:", reply_markup=InlineKeyboardMarkup(keyboard))

async def upgrade_mining(query, context):
    user_id = query.from_user.id
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute("SELECT balance, mining_power FROM users WHERE user_id=?", (user_id,))
    result = cursor.fetchone()
    balance, mining_power = result if result else (0, 1.0)
    
    if balance >= 100:
        cursor.execute("UPDATE users SET balance = balance - 100, mining_power = mining_power + 0.5 WHERE user_id = ?", (user_id,))
        conn.commit()
        await query.answer("Улучшение успешно куплено!")
    else:
        await query.answer("Недостаточно средств!")
    conn.close()
    await shop(query, context)
Шаг 8. Перевод средств
python



async def transfer(query, context):
    await query.edit_message_text("Введите: перевод @username сумма", parse_mode='Markdown')

async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text
    if text.startswith("перевод"):
        parts = text.split()
        if len(parts) == 3:
            username = parts[1].replace("@", "")
            amount = float(parts[2])
            sender_id = update.message.from_user.id
            
            conn = sqlite3.connect('game.db')
            cursor = conn.cursor()
            cursor.execute("SELECT balance FROM users WHERE user_id=?", (sender_id,))
            sender_balance = cursor.fetchone()[0]
            
            if sender_balance >= amount:
                # Находим получателя
                cursor.execute("SELECT user_id FROM users WHERE username=?", (username,))
                receiver = cursor.fetchone()
                if receiver:
                    receiver_id = receiver[0]
                    cursor.execute("UPDATE users SET balance = balance - ? WHERE user_id = ?", (amount, sender_id))
                    cursor.execute("UPDATE users SET balance = balance + ? WHERE user_id = ?", (amount, receiver_id))
                    conn.commit()
                    await update.message.reply_text(f"Перевод {amount} Bytecoin пользователю @{username} выполнен!")
                else:
                    await update.message.reply_text("Пользователь не найден!")
            else:
                await update.message.reply_text("Недостаточно средств!")
            conn.close()
            lottery_participants = []

async def lottery_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    global lottery_participants
    lottery_participants = []
    await update.message.reply_text("Лотерея начата! Используйте ставка сумма для участия.")

async def lottery_bet(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text
    if text.startswith("ставка"):
        try:
            amount = float(text.split()[1])
            user_id = update.message.from_user.id
            username =
