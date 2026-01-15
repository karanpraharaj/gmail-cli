# gmail-cli

A fast, minimal command-line interface for Gmail.

## Features

- **Read emails** - List inbox, search, read full messages
- **Send emails** - Compose new emails or reply to threads
- **Manage labels** - List, add, and remove labels
- **Download attachments** - Save attachments to disk
- **OAuth 2.0** - Secure authentication with token refresh

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/gmail-cli.git
cd gmail-cli
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Setup

### 1. Create Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project (or select existing)
3. Enable the **Gmail API**:
   - Go to "APIs & Services" > "Library"
   - Search for "Gmail API"
   - Click "Enable"

### 2. Create OAuth Credentials

1. Go to "APIs & Services" > "Credentials"
2. Click "Create Credentials" > "OAuth client ID"
3. Configure OAuth consent screen if prompted:
   - User Type: External (or Internal for Workspace)
   - Add your email as a test user
4. Application type: **Desktop app**
5. Copy the `Client ID` and `Client secret`

### 3. Configure gmail-cli

```bash
cp config.example.json config.json
```

Edit `config.json`:
```json
{
  "client_id": "YOUR_CLIENT_ID.apps.googleusercontent.com",
  "client_secret": "YOUR_CLIENT_SECRET",
  "redirect_uri": "http://localhost:8080",
  "scopes": [
    "https://www.googleapis.com/auth/gmail.readonly",
    "https://www.googleapis.com/auth/gmail.send",
    "https://www.googleapis.com/auth/gmail.modify",
    "https://www.googleapis.com/auth/gmail.labels"
  ]
}
```

### 4. Authenticate

```bash
./gmail auth
```

## Usage

### List Inbox
```bash
./gmail inbox
./gmail inbox --limit 20
./gmail inbox --unread
./gmail inbox --json
```

### Read Message
```bash
./gmail read <message_id>
./gmail read <message_id> --json
```

### Search
```bash
./gmail search "from:boss@company.com"
./gmail search "subject:invoice after:2024/01/01"
./gmail search "has:attachment" --limit 5
```

### Send Email
```bash
./gmail send --to recipient@example.com --subject "Hello" --body "Message"

# Pipe body from stdin
echo "Message body" | ./gmail send --to recipient@example.com --subject "Hello"
```

### Reply
```bash
./gmail reply <message_id> --body "Thanks!"
```

### Delete
```bash
./gmail delete <message_id>              # Move to trash
./gmail delete <message_id> --permanent  # Permanently delete
```

### Labels
```bash
./gmail labels                           # List all labels
./gmail label <message_id> --add STARRED
./gmail label <message_id> --remove UNREAD
```

### Drafts
```bash
./gmail drafts
./gmail drafts --limit 5 --json
```

### Attachments
```bash
./gmail attachments <message_id>
./gmail attachments <message_id> --output-dir ~/Downloads
```

## Gmail Search Operators

| Operator | Example | Description |
|----------|---------|-------------|
| `from:` | `from:alice@example.com` | From sender |
| `to:` | `to:bob@example.com` | To recipient |
| `subject:` | `subject:meeting` | In subject |
| `has:attachment` | `has:attachment` | Has attachments |
| `filename:` | `filename:pdf` | Attachment type |
| `is:unread` | `is:unread` | Unread messages |
| `is:starred` | `is:starred` | Starred messages |
| `after:` | `after:2024/01/01` | After date |
| `before:` | `before:2024/12/31` | Before date |
| `label:` | `label:important` | Has label |
| `in:` | `in:sent` | In folder |

Combine: `from:boss@company.com subject:urgent after:2024/01/01`

## Wrapper Script

For convenient global access, use the wrapper script:

```bash
chmod +x gmail-wrapper
# Add to your shell config:
alias gmail='~/repos/gmail-cli/gmail-wrapper'
```

## License

MIT
