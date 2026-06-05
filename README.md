# Reusable Discord Bot Template
A reusable Discord.py bot template for our Discord bots.

## Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/Averon-Developement/discord-bot-template.git
cd discord-bot-template
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure the Bot
Rename **.env.example** to **.env** and add your bot token and database credentials inside the **.env** file
```bash
TOKEN=YOUR_BOT_TOKEN_HERE

DBHOST=YOUR_DATABASE_HOST
DBPORT=YOUR_DATABASE_PORT
DBNAME=YOUR_DATABASE_NAME
DBUSER=YOUR_DATABASE_USER
DBPASS=YOUR_DATABASE_PASSWORD
```

### 4. Run the Bot
```bash
py -m bot.main 
```
or
```bash
python -m bot.main
```