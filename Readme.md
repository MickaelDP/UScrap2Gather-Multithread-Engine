# UScrap-Multithread-Engine
*High-Performance Multi-Threaded Data Extraction Pipeline with PySide6 & PostgreSQL*

*Part of a comprehensive Data Collection Suite for Twitter Research*

*Paris 8 University - 2022 Original Development*

---

## 🎯 Project Scope

UScrap-Multithread-Engine is a robust data engineering tool designed for high-frequency social media harvesting. It enables researchers and data scientists to build structured datasets from Twitter using a multi-threaded architecture to ensure UI responsiveness and system stability.

This engine served as the primary data ingestion layer for my research on **Hate Speech Detection**, processing millions of data points with automated sanitization and relational integrity.

## 🛠 Tech Stack

* **GUI**: PySide6 (Qt for Python) - Event-driven interface.
* **API**: Tweepy (Twitter/X API v2) with Rate-Limit orchestration.
* **Database**: PostgreSQL via Psycopg2 (Relational persistence).
* **Architecture**: Multi-threaded Object-Oriented Design (OOD).

## 🚀 Key Engineering Features

* **Multi-Threaded Worker Orchestration**: Independent scrapers running on dedicated threads to prevent UI blocking and ensure concurrent data stream processing.
* **Dynamic Configuration System**: JSON-based profile management allowing on-the-fly switching between multiple API credentials and database targets.
* **Relational Persistence Layer**: Optimized for **PostgreSQL**, including automated schema initialization and duplicate prevention.
* **Basic Data Sanitization**: Includes manual escaping of SQL special characters and regex filters for PII (emails, handles, URLs).
* **Rate-Limit Intelligence**: Native integration with Tweepy’s `wait_on_rate_limit` for autonomous, 24/7 data collection.

## ⚙️ Engineering Decisions (Trade-offs)

* **Thread Synchronization:** I opted for a shared-state control list for atomic signaling between the UI and Workers. This ensures simple, reliable thread termination in a GIL-constrained environment without the overhead of complex messaging queues.
* **Storage Strategy:** PostgreSQL was selected over NoSQL (like MongoDB) to enforce strict schema constraints. This was critical for ensuring data quality for downstream **Natural Language Processing (NLP)** and statistical analysis.

## 🚀 Getting Started

1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Configure your `.scrap` folder (automated on first launch).
4. Run: `python main.py`

## 🖥️ UI Preview

*A clean, tabbed interface designed for managing multiple concurrent scraping streams.*

| **Main Scraper Engine** | **Database Configuration** |
|:---:|:---:|
| ![Main Scraper](./Assets/MainScraper.png) | ![Database Settings](./Assets/DB.png) |
| *Thread management and API monitoring* | *PostgreSQL connection profiles* |

| **Keyword Management** | **System Logs** |
|:---:|:---:|
| ![Keywords](./Assets/KW.png) | ![Logs](./Assets/LOG.png) |
| *Dynamic search term injection* | *Real-time data ingestion tracking* |
