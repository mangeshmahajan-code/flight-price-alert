✈️ Flight Deal Tracker

A Python application that tracks flight prices and sends alerts when fares drop below a target price using external APIs and automation.

📌 Features

Tracks flight prices for selected destinations

Compares current prices with stored target prices

Sends alerts when cheaper flight deals are found

Uses real flight data via APIs

Automates repetitive price-checking tasks

🛠️ Tech Stack

Python

Flight Search API (e.g. Tequila / Kiwi)

Data storage API (e.g. Sheety / Google Sheets)

Notification service (Email / SMS / Console output)

(Update this section if you want to be very specific)

📂 Project Structure
flight-deal-tracker/
│
├── main.py
├── data_manager.py
├── flight_search.py
├── notification_manager.py
├── requirements.txt
└── README.md

🚀 How to Run the Project
1️⃣ Clone the repository
git clone https://github.com/mangeshmahajan-code/flight-deal-tracker.git
cd flight-deal-tracker

2️⃣ Install dependencies
pip install -r requirements.txt

3️⃣ Set environment variables

Create a .env file or set variables manually:

FLIGHT_API_KEY=your_api_key
SHEET_API_KEY=your_api_key
EMAIL_API_KEY=your_api_key


(Variable names may differ — adjust as per your code)

4️⃣ Run the program
python main.py

📈 How It Works

Reads destination and target price data

Fetches real-time flight prices using an API

Compares current prices with target prices

Sends alerts if a cheaper deal is found

🧠 What I Learned

Working with REST APIs

Environment variables and API security

Structuring a multi-file Python project

Automating real-world use cases

## Acknowledgement
This project is based on the "100 Days of Code: The Complete Python Pro Bootcamp"
by Dr. Angela Yu (Udemy), built for learning and practice purposes.

