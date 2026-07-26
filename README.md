# CHRI_FINANCE_MANAGER - Personal Investment, News & Tax Tracker with Telegram Integration
#### Video Demo: https://youtu.be/S_IlU6oLoLQ
#### Description:

This project is a comprehensive, interactive Command-Line Interface (CLI) tool designed for personal finance enthusiasts who want to track their stock investments, get filtered real-time news from Yahoo Finance, calculate Italian capital gain taxes (26%), and receive live updates directly on Telegram.

The software runs an automated background thread that continuously monitors (every minute) the user's active portfolio and instantly alerts them via a Telegram Bot whenever a new, relevant headline is published.

---

## Key Features

* **Interactive CLI Menu:** A clean, user-friendly command-line interface that allows seamless navigation without losing progress or clearing results unexpectedly.

* **Portfolio Management (CSV):** Users can add transactions (Quantity, Buy Price) and remove assets fully. All data is persistently saved in a local `portfolio.csv` file.

* **Real-time News Web Scraping:** Scrapes Yahoo Finance for the latest stock-specific headlines. It implements custom filtering to ensure that only highly relevant articles mentioning the requested ticker (or its company name) are displayed.

* **Cinematic Typing Effect for stock news:** When fetching news manually, headlines are dynamically streamed to the console letter-by-letter to create an engaging visual effect like TV news.

* **Telegram Bot Integration**: Sends an instant "The bot is online!" notification upon startup.
Allows manual sharing of searched news directly to the user's Telegram chat (in addition to checking for updates every minute and automatically sending them only when new news is found).

* **Multithreaded Background Monitor:** Spawns a background daemon thread that dynamically monitors portfolio assets every 60 seconds and notifies the user of fresh headlines without blocking the CLI usage.

* **Tax Simulation:** Simulates stock sales and automatically computes the Italian 26% Capital Gain tax on profits, safely returning 0.0 in case of a financial loss.

---

## File Structure

* **`project.py`**: The main executable Python script containing the CLI loop, multithreading logic, web scraper, and Telegram API communication.
* **`test_project.py`**: A suite of automated tests using `pytest` to validate transaction addition, tax calculations, and robust HTML news parsing.
* **`requirements.txt`**: List of external dependencies required to run the project successfully (`beautifulsoup4` and `requests`).
* **`portfolio.csv`**: Persistent local storage holding the user's current transaction history.

---

### Installation and Setup

## Prerequisites
Make sure you have Python 3 installed on your environment.

1. **Clone the repository and navigate to the project folder**:

   ```bash
cd project
```

2. **Install the required dependencies**:

```Bash
pip install -r requirements.txt
```

3. **Telegram Configuration (Inside project.py)**:
Open project.py and ensure the global variables TELEGRAM_TOKEN and TELEGRAM_CHAT_ID are set to your personal bot token and chat ID.

```
TELEGRAM_TOKEN = "YOUR_BOT_TOKEN_HERE"
TELEGRAM_CHAT_ID = "YOUR_CHAT_ID_HERE"
```

4. **Run the application**:

```Bash
python project.py
```

5. **Run tests**:

```Bash
pytest test_project.py
```


## Design Choices & Implementation Details
During the development, several challenges were addressed:

**Thread-Safe News Tracking**: To prevent duplicate notifications, we implemented the ULTIME_NOTIZIE_BACKGROUND dictionary. This keeps memory clean and lightweight, ensuring that only genuine new articles trigger a Telegram message.

**Strict Scraping Filter**: Yahoo Finance includes many generic market ads. Our parse_news function successfully discards promotional content (like terms of service, policies, or unrelated tickers) by enforcing strict length and keyword checks.

**User Experience (UX)**: Based on active testing, input prompts explicitly instruct the user on correct decimal formats (use . for decimals), and results stay on screen until "Enter" is pressed, preventing accidental loops back to the main menu.
