# Task Manager

Task Manager is a Python desktop application for organizing tasks, with student and teacher access, reminders, attachments, optional voice input, email and SMS notifications, and an optional Gemini AI chat.

## Features

- Student and teacher roles
- Task creation, editing, completion, priorities, deadlines, and attachments
- Desktop reminders
- Optional voice recognition
- Optional email and SMS notifications
- Optional Gemini-powered chat
- Local JSON-based account and task storage

## Requirements

- Python 3.9 or newer
- Windows is recommended for the current desktop integration
- A microphone for voice-recognition features

## Setup

1. Clone the repository and open the project directory.
2. Create and activate a virtual environment:

   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```powershell
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

4. Start the application:

   ```powershell
   cd "TASK MANAGER"
   python main.py
   ```

## Optional integrations

The application uses placeholders in `TASK MANAGER/config.py`. Configure only the integrations you need:

- **Gmail:** set `SENDER_EMAIL` and a Gmail app password in `SENDER_EMAIL_PASSWORD`.
- **Twilio SMS:** set `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, and `TWILIO_PHONE_NUMBER`.
- **Gemini chat:** set `GEMINI_API_KEY`.

Do not commit real credentials. The current configuration file is a template and must not contain live account secrets.

## Local data

The app creates local JSON and data directories as it runs, including `users.json`, task files, `attachments`, and `profile_photos`. These files are runtime data and should not be committed.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and contribution guidance.

## License

This project is licensed under the [MIT License](LICENSE).
