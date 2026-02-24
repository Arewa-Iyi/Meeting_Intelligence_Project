# Meeting Intelligence

A Python application that retrieves and displays upcoming events from Google Calendar using the Google Calendar API.

## Features

- 📅 Fetch upcoming calendar events from Google Calendar
- 🔐 OAuth 2.0 authentication with secure token management
- 📋 Display events in a formatted list with dates and summaries
- 🔄 Automatic token refresh for seamless re-authentication 


## Prerequisites

- Python 3.8 or higher
- Google Cloud Project with Calendar API enabled 
- Google OAuth 2.0 credentials (`credentials.json`) 

## Setup

### 1. Create Virtual Environment

```bash
python -m venv .venv
.\.venv\Scripts\activate 
```
 
### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install google-auth-oauthlib google-auth-httplib2 google-api-python-client
```

### 3. Configure Google Calendar API

Note: [![For detailed instructions on Google Cloud Authentitication keys - WATCH](https://img.youtube.com)] (https://www.youtube.com/watch?v=lhs_oXO1EHY)

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one  
3. Enable the **Google Calendar API**
4. Create OAuth 2.0 credentials (Desktop application)
5. Download the credentials as `credentials.json` and place in your project root

### 4. Run the Application

```bash
python meeting_intelligence.py
```

On first run, you'll be prompted to authenticate with your Google account. The app will save your access token in `token.json` for future use.

## Project Structure

```
MeetingIntelligence/
├── meeting_intelligence.py    # Main application script
├── credentials.json           # Google OAuth 2.0 credentials (create this)
├── token.json                 # Auto-generated access token (do not commit)
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## Output

The script displays the next 10 upcoming calendar events in this format:

```
📅 LIVE CALENDAR FEED
• 2026-02-24T14:00:00-05:00: Team Meeting
• 2026-02-24T15:30:00-05:00: Project Review
• 2026-02-25T09:00:00-05:00: Client Call
```

## Notes

- Only requires `calendar.readonly` scope for security
- Tokens are automatically refreshed when expired
- `token.json` should be added to `.gitignore` to avoid committing sensitive data

## Troubleshooting

**Error: Google Calendar API not enabled**
- Enable the API in [Google Cloud Console](https://console.developers.google.com/apis/api/calendar-json.googleapis.com)
- Wait a few minutes for changes to propagate

**Error: Module not found**
- Ensure virtual environment is activated
- Run `pip install -r requirements.txt`

**Authentication fails**
- Delete `token.json` and re-run to re-authenticate
- Verify `credentials.json` is valid and in the project root

## License

This project is part of the Miami Machine Learning initiative.