# 📧 Email Automation Bot with AI & WhatsApp Integration

A smart email automation system that monitors your Gmail inbox, extracts main points, generates professional replies using AI, and sends notifications via WhatsApp. You can review, approve, reject, or provide custom instructions for each email directly from WhatsApp.

## ✨ Features

- **🔍 Automatic Email Monitoring**: Continuously monitors your Gmail inbox for new unread emails
- **⚡ Spam Filtering**: Automatically ignores spam emails using Gmail's spam filter
- **🎯 Smart Summarization**: Extracts only the main points from emails (3-4 key points)
- **🤖 AI-Powered Replies**: Generates professional email replies automatically using Ollama (Llama3 model)
- **📱 WhatsApp Notifications**: Sends email summaries and AI suggestions to your WhatsApp
- **👥 Interactive Control**: Reply with YES/NO/Custom instructions directly from WhatsApp
- **✍️ Custom Email Generation**: Write professional emails based on your instructions
- **📝 Smart Tracking**: Tracks processed emails to avoid duplicates
- **🔒 Secure**: Uses Gmail App Password for secure authentication

## 📋 Prerequisites

Before you start, make sure you have:

- **Python 3.8+** installed
- **Gmail Account** with 2FA enabled
- **Twilio Account** with WhatsApp enabled
- **Ollama** installed with Llama3 model
- **Gmail API** credentials
- **WhatsApp Business Account** (optional, can use Twilio sandbox)

## 🚀 Installation

### 1. Clone or Download the Project

```bash
cd email_automation
```

### 2. Install Required Python Packages

```bash
pip install google-auth-oauthlib google-auth-httplib2 google-api-python-client
pip install twilio
pip install flask
pip install ollama
```

### 3. Setup Gmail API

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable the Gmail API
4. Create OAuth 2.0 credentials (Desktop application)
5. Download the credentials JSON file and rename it to `credentials.json`
6. Place it in the project directory

### 4. Get Gmail App Password

1. Go to [Google Account Security](https://myaccount.google.com/security)
2. Enable 2-Step Verification if not already done
3. Generate an App Password for Gmail
4. Copy the 16-character password

### 5. Setup Twilio WhatsApp

1. Create a [Twilio Account](https://www.twilio.com/)
2. Get your Account SID and Auth Token
3. Setup WhatsApp on Twilio (use sandbox for testing)
4. Get your WhatsApp phone numbers

### 6. Install Ollama

1. Download and install [Ollama](https://ollama.ai/)
2. Run the Llama3 model:
   ```bash
   ollama pull llama3
   ollama serve
   ```

## ⚙️ Configuration

Edit the `config.py` file with your credentials:

```python
# Gmail
EMAIL = "your_email@gmail.com"
APP_PASSWORD = "your_app_password"  # 16-character password from Gmail

# Twilio WhatsApp
TWILIO_SID = "your_twilio_sid"
TWILIO_TOKEN = "your_twilio_auth_token"
WHATSAPP_FROM = "whatsapp:+your_twilio_number"
WHATSAPP_TO = "whatsapp:+your_personal_number"
```

## 📖 Usage

### Step 1: Generate Gmail Token

First time setup - this will open your browser to authenticate:

```bash
python -c "from main import get_service; get_service()"
```

This creates a `token.json` file for future use.

### Step 2: Start the Webhook Server

In one terminal, start the Flask webhook server:

```bash
python webhook.py
```

The server runs on `http://localhost:5000`

### Step 3: Start the Email Monitor

In another terminal, start the main email monitoring bot:

```bash
python main.py
```

The bot will now:
1. Check for new unread emails every 5 seconds
2. Skip spam emails automatically
3. Extract main points and generate AI replies
4. Send WhatsApp notifications with summaries

### Step 4: Receive & Respond on WhatsApp

When a new email arrives, you'll receive:

```
📩 New Email

From: John Doe <john@example.com>
Subject: Project Deadline

📌 Main Points:
• Need project completion by Friday
• Budget: $5,000
• Team: 3 developers

Reply: YES - Send reply | NO - Ignore | Or send custom instructions
```

**Your Options:**

- ✅ **Reply: YES** → Sends the AI-suggested professional reply
- ❌ **Reply: NO** → Ignores the email
- 💬 **Send Custom Text** → AI writes a professional email based on your instruction

Examples of custom instructions:
- "Ask for one more week deadline"
- "Agree to the offer but request to increase team size"
- "Thank them and confirm we'll start next Monday"

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    Email Automation Flow                     │
└─────────────────────────────────────────────────────────────┘

1. MONITORING (main.py)
   ↓
   Gmail API → Check for new unread emails
   ↓
   Filter → Remove spam emails (Gmail labels)
   ↓
   Extract → Sender, Subject, Body, Main Points
   ↓

2. AI PROCESSING (ai.py)
   ↓
   Ollama (Llama3) → Generate professional reply
   ↓
   Ollama (Llama3) → Extract main points (3-4 bullets)
   ↓

3. NOTIFICATION (whatsapp.py)
   ↓
   Send to WhatsApp → Email summary + AI suggestion
   ↓
   Store in state.py → Save for later reference
   ↓

4. USER RESPONSE (webhook.py)
   ↓
   Receive WhatsApp message → YES/NO/Custom instruction
   ↓
   If YES → Send AI-generated reply
   If NO → Ignore email
   If Custom → Generate new reply based on instruction
   ↓

5. SEND REPLY (webhook.py)
   ↓
   Gmail SMTP → Send professional email to sender
   ↓
   Done! ✓
```

## 📁 Project Structure

```
email_automation/
├── main.py              # Main email monitoring loop
├── ai.py                # AI processing functions (Ollama)
├── whatsapp.py          # WhatsApp messaging service
├── webhook.py           # Flask webhook for WhatsApp responses
├── config.py            # Configuration (Gmail, Twilio credentials)
├── state.py             # Tracks pending emails and processed IDs
├── credentials.json     # Gmail OAuth credentials (auto-generated)
├── token.json           # Gmail access token (auto-generated)
└── README.md            # This file
```

## 📄 File Descriptions

### `main.py`
- Monitors Gmail inbox continuously
- Gets unread emails and filters out spam
- Extracts email details (sender, subject, body)
- Calls AI functions to generate replies and main points
- Sends WhatsApp notifications
- Tracks processed emails to avoid duplicates

### `ai.py`
- `generate_reply()` - Uses Ollama Llama3 to create professional replies
- `extract_main_points()` - Summarizes emails into 3-4 key points
- `generate_reply_with_instruction()` - Generates replies based on user's custom instructions

### `whatsapp.py`
- Uses Twilio SDK to send WhatsApp messages
- Simple function to send formatted messages

### `webhook.py`
- Flask app that receives WhatsApp responses
- Handles YES/NO/Custom instructions
- Sends final emails via Gmail SMTP
- Marks emails as processed

### `config.py`
- Stores all credentials and configuration
- Gmail email and app password
- Twilio SID, token, and WhatsApp numbers

### `state.py`
- `pending_email` - Stores current email being processed
- `processed_emails` - Set of email IDs already processed
- `user_instruction` - Stores custom user instructions

## 🔑 Key Functions

### main.py
```python
get_service()           # Initialize Gmail API connection
get_emails(service)     # Fetch unread emails (excludes spam)
read_email(service, id) # Extract email details
run()                   # Main monitoring loop
```

### ai.py
```python
generate_reply(email_text, sender)                    # Generate professional reply
extract_main_points(email_text)                       # Get email summary
generate_reply_with_instruction(email_text, instr)    # Reply based on instruction
```

### whatsapp.py
```python
send_whatsapp(message)  # Send WhatsApp message via Twilio
```

### webhook.py
```python
send_email(to, subject, body)  # Send email via Gmail SMTP
whatsapp()                      # Handle incoming WhatsApp messages
```

## 🛠️ Troubleshooting

### Issue: "Gmail API credentials not found"
**Solution:** Make sure you've downloaded `credentials.json` from Google Cloud Console and placed it in the project directory.

### Issue: "Ollama connection refused"
**Solution:** Make sure Ollama is running with `ollama serve` in another terminal.

### Issue: "Twilio authentication failed"
**Solution:** Verify your `TWILIO_SID` and `TWILIO_TOKEN` in `config.py` are correct.

### Issue: "No emails received on WhatsApp"
**Solution:** 
1. Check if `webhook.py` is running
2. Verify your Twilio webhook is configured to point to your server
3. Make sure your firewall allows port 5000

### Issue: "Bot keeps processing same email"
**Solution:** This means `processed_emails` set got cleared. It's normal - the bot tracks emails in memory during runtime.

## 🔒 Security Notes

⚠️ **Important Security Considerations:**

1. **Never commit `config.py`** with real credentials to GitHub
2. **Use App Passwords** instead of main Gmail password
3. **Enable 2FA** on your Gmail account
4. **Keep credentials secure** - don't share your credentials.json
5. **Use environment variables** for production deployment

### Secure Configuration (Production)

```python
import os

EMAIL = os.getenv("GMAIL_EMAIL")
APP_PASSWORD = os.getenv("GMAIL_PASSWORD")
TWILIO_SID = os.getenv("TWILIO_SID")
TWILIO_TOKEN = os.getenv("TWILIO_TOKEN")
```

## 📊 Performance Tips

- **Monitor CPU**: Ollama processes can be CPU-intensive
- **Adjust Check Interval**: Change `time.sleep(5)` in main.py if needed
- **Batch Processing**: Currently processes one email at a time
- **Llama3 Speed**: First response takes 3-5 seconds, subsequent responses are faster

## 🚀 Production Deployment

For production use, consider:

1. **Run as Service**: Use systemd (Linux) or Task Scheduler (Windows)
2. **Docker**: Containerize for easy deployment
3. **Database**: Store emails in database instead of state.py
4. **Logging**: Add logging instead of print statements
5. **Error Handling**: Add try-catch blocks for API failures
6. **Monitoring**: Setup alerts for bot failures

## 📝 Example Workflow

```
1. Client sends: "Hi, can you send us a quote?"
   ↓
2. Bot receives WhatsApp notification with main points
   ↓
3. You respond: "Send quote with 20% discount"
   ↓
4. Bot generates professional reply:
   "Dear Client,
    Thank you for your inquiry. I'm pleased to send you 
    our quote with a special 20% discount for your consideration.
    
    Best regards,
    Eisa Afridi"
   ↓
5. Email sent automatically ✓
```

## 🤝 Contributing

Feel free to modify and improve this project for your needs!

## 📞 Support

For issues or questions:
- Check the troubleshooting section
- Review configuration settings
- Ensure all services (Gmail API, Ollama, Twilio) are running

## 📅 Version History

- **v1.0** - Initial release with Gmail monitoring, AI replies, WhatsApp integration, spam filtering, and custom instruction support

## 👨‍💻 Author

**Eisa Afridi**

## 📄 License

This project is provided as-is for personal use.

---

**Happy Email Automation! 🚀**
