# Habit Tracker Using Google Sheets

A Python-based habit tracking application that automates Google Sheets using the Sheety API. Track your daily habits, visualize progress, and maintain accountability with automatic data synchronization.

## Features

- 📊 **Automatic Data Sync**: Seamlessly sync habit data with Google Sheets via Sheety API
- 📅 **Daily Tracking**: Log your habit completions every day
- 📈 **Progress Visualization**: View your habit streaks and completion rates
- 🔄 **Real-time Updates**: Changes sync instantly to your Google Sheet
- 📱 **Simple Interface**: Easy-to-use command-line interface
- 🎯 **Multiple Habits**: Track multiple habits simultaneously

## Prerequisites

Before you begin, ensure you have the following installed:

- Python 3.7 or higher
- Google Account with Google Sheets access
- pip (Python package manager)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Rishi-59/Habbit-Tracker-Using-Google-Sheets.git
   cd Habbit-Tracker-Using-Google-Sheets
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up Google Sheets and Sheety**
   - Create a new Google Sheet for your habit tracking
   - Sign up for a free account at [Sheety](https://sheety.co/)
   - Connect your Google Sheet to Sheety
   - Get your Sheety API endpoint

4. **Configure the application**
   - Create a `.env` file in the project root
   - Add your Sheety API endpoint:
     ```
     SHEETY_ENDPOINT=your_sheety_api_endpoint_here
     ```

## Usage

Run the habit tracker:

```bash
python main.py
```

### Example Workflow

1. Add a new habit to track
2. Log your daily completions
3. View your progress and streaks
4. Data automatically syncs to your Google Sheet

## Project Structure

```
├── main.py              # Main application entry point
├── requirements.txt     # Project dependencies
├── .env                 # Configuration file (create this)
├── README.md           # This file
└── sheets_api.py       # Sheety API integration
```

## Technologies Used

- **Python** - Core application language
- **Sheety** - Google Sheets automation API
- **Google Sheets** - Data storage and visualization
- **Requests** - HTTP library for API calls

## How It Works

1. Your habit data is stored in a Google Sheet
2. The application communicates with Google Sheets through Sheety API
3. Each habit completion is logged automatically
4. Changes are synced in real-time to maintain an up-to-date record

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

If you have any questions or run into issues, please open an issue on the GitHub repository.

---

**Happy tracking! 🚀** Start building better habits today!
