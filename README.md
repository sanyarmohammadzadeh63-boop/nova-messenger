# Nova Messenger — Orange Feature Upgrade

A desktop messaging starter with a Persian/English orange interface and a FastAPI backend. Existing SQLite user accounts and direct/group message history are retained; database changes are additive.

## Included in this upgrade
- Account registration/login and live direct/group messaging
- Group creation, member listing, invitations and member removal (owner-controlled)
- User search and editable display name/bio
- Message editing and deletion endpoints
- Message reactions, pinning and saved messages endpoints
- Private message search and saved-message view in the desktop client
- Channel creation, joining, admin publishing and post history endpoints
- User blocking/unblocking endpoints
- Read-receipt endpoint
- Authenticated file upload/download endpoints (20 MB limit; uploaded files are private to their uploader)
- Orange desktop theme and Persian/English UI

## Run on Windows
1. Extract the ZIP and open the `NovaMessenger` folder in VS Code.
2. Install dependencies: `py -m pip install -r requirements.txt`
3. Terminal 1: `py -m uvicorn server.main:app --host 127.0.0.1 --port 8000`
4. Terminal 2: `py run_client.py`

Keep `server/novamessenger.db` when upgrading so your existing accounts and chats remain. Back it up first.

## Important limitations
This is an expanded development build, **not a complete Telegram clone or production-ready service**. Some capabilities are exposed as backend APIs but do not yet have full desktop UI workflows. This build does not implement end-to-end encryption, voice/video calls, cloud synchronization, push notifications, bot platform, stories, live location, public discovery, or production-grade moderation/anti-abuse. File uploads are private to the uploader and are not yet attached to chat messages. Do not expose the development server directly to the public internet. Before internet deployment, configure HTTPS, a strong `SECRET_KEY`, rate limits, secure file access, backups, logging, and a production database/hosting setup.

API documentation is available at `/docs` while the server is running.
