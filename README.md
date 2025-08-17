# 📊 Price Tracker

A Python-based web application that monitors product prices, stores historical trends, and notifies users via email when prices drop.

## 🚀 Features

* ✅ **Price Tracking** – Automatically checks product prices from supported sources.
* 📈 **Price History** – Stores and visualizes historical price trends.
* 📧 **Email Notifications** – Alerts users when price drops are detected.
* 🎨 **Web Interface** – Simple UI styled with CSS for easy interaction.

## 📂 Project Structure

```
price_tracker/
├── app.py                  # Main entry point of the app
├── modules/                # Core modules
│   ├── email_service.py    # Handles email alerts
│   ├── price_checker.py    # Scrapes & checks current prices
│   ├── price_history.py    # Stores & retrieves price history
│   ├── price_parser.py     # Parses product details from HTML
│   └── __init__.py
├── static/                 
│   ├── css/styles.css      # Frontend styling
│   └── images/             # Price trend charts
```

## ⚙️ Installation

1. Clone or extract the repository:

   ```bash
   git clone https://github.com/your-username/price_tracker.git
   cd price_tracker
   ```
2. Install dependencies (use a virtual environment recommended):

   ```bash
   pip install -r requirements.txt
   ```

## ▶️ Usage

Run the app:

```bash
python app.py
```

## 🛠️ Technologies Used

* **Python 3.x**
* **Flask** (for web framework)
* **Matplotlib/Pandas** (for trend visualization)
* **smtplib** (for email notifications)

## 📌 Future Improvements

* Add support for more e-commerce sites.
* Implement user authentication.
* Deploy on cloud (Heroku, AWS, etc.).

---

