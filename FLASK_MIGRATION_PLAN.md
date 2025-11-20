# Flask Migration Plan

## Overview

Migrate from Streamlit to Flask backend while maintaining the ChatGPT-like UI design from `index.html`. The end product should look exactly like `index.html` but with full backend functionality.

---

## Key Requirements

- ✅ **JavaScript**: Use vanilla JS for dynamic UI (no frameworks, no build tools)
- ✅ **Design Fidelity**: Match `index.html` design exactly
- ✅ **Conversation Sorting**: Auto-sort by `last_modified` timestamp (newest first)
- ✅ **Auto-Update**: Active chat moves to top after sending message
- ✅ **Container Deployment**: Using Docker containers (no bundle/requirements.txt generation)
- ✅ **Write-Through Caching**: Already implemented in `ChatHistoryManager` (no changes needed)

---

## Architecture Decisions

### Backend
- **Framework**: Flask 3.0+ with CORS
- **Storage**: Reuse existing `ChatHistoryManager` (supports postgres/redis/local via .env)
- **Authentication**: Azure Easy Auth SSO headers (`X-MS-CLIENT-PRINCIPAL-*`)
- **LLM**: Keep stub logic for now (placeholder for future integration)
- **Sessions**: Not needed (client-side state + SSO headers)

### Frontend
- **UI**: Vanilla JavaScript inline in `index.html`
- **State**: Client-side (localStorage for current chat, selected model)
- **API Communication**: Fetch API (REST endpoints)
- **No Build Tools**: No npm, webpack, or compilation needed

### Deployment
- **Container**: Docker with Python 3.12-slim
- **Dependency Management**: `uv` (no requirements.txt)
- **WSGI Server**: Gunicorn (4 workers)
- **Port**: 8000 (Azure Web App requirement)

---

## Files to Create

### 1. `flask_app.py` (New Flask Backend)

#### Flask App Setup
```python
from flask import Flask, jsonify, request, send_from_directory
from flask_cors import CORS
from chat_history_manager import ChatHistoryManager
import os
from dotenv import load_dotenv

load_dotenv()
app = Flask(__name__, static_folder='static')
CORS(app)

# Initialize ChatHistoryManager (same as Streamlit)
CHAT_HISTORY_MODE = os.getenv("CHAT_HISTORY_MODE", "local")
# ... (same initialization logic as app.py lines 32-78)
```

#### Authentication Helper
```python
def get_user_info():
    """Extract user info from Azure Easy Auth headers or local config."""
    # Local testing modes
    if CHAT_HISTORY_MODE in ["local_psql", "local_redis"]:
        return {
            'user_id': os.getenv('LOCAL_TEST_CLIENT_ID', '00000000-0000-0000-0000-000000000001'),
            'user_name': os.getenv('LOCAL_TEST_USERNAME', 'local_user'),
            'is_authenticated': True,
            'mode': CHAT_HISTORY_MODE
        }

    # Production SSO modes
    if CHAT_HISTORY_MODE in ["postgres", "redis"]:
        user_name = request.headers.get('X-MS-CLIENT-PRINCIPAL-NAME')
        user_id = request.headers.get('X-MS-CLIENT-PRINCIPAL-ID')

        if user_id and user_name:
            return {
                'user_id': user_id,
                'user_name': user_name,
                'is_authenticated': True,
                'mode': CHAT_HISTORY_MODE
            }

    # Fallback to local mode
    return {
        'user_id': 'local_user',
        'user_name': 'Local User',
        'is_authenticated': False,
        'mode': 'local'
    }
```

#### API Endpoints

##### Serve Frontend
```python
@app.route('/')
def index():
    return send_from_directory('static', 'index.html')
```

##### User Info
```python
@app.route('/api/user')
def api_user():
    return jsonify(get_user_info())
```

##### List Conversations (Sorted)
```python
@app.route('/api/conversations')
def api_conversations():
    user_info = get_user_info()
    user_id = user_info.get('user_id')

    # Get conversations from storage
    conversations = HISTORY.list_conversations(user_id=user_id)

    # Sort by last_modified DESC (newest first)
    sorted_convos = sorted(
        conversations,
        key=lambda x: x[1].get('last_modified', x[1].get('created_at', '')),
        reverse=True
    )

    # Return as list of objects for easier frontend consumption
    result = [
        {
            'id': cid,
            'title': convo.get('title'),
            'model': convo.get('model'),
            'created_at': convo.get('created_at'),
            'last_modified': convo.get('last_modified'),
            'messages': convo.get('messages', [])  # May be empty for lazy-loaded
        }
        for cid, convo in sorted_convos
    ]

    return jsonify(result)
```

##### Get Conversation with Messages
```python
@app.route('/api/conversations/<conversation_id>')
def api_get_conversation(conversation_id):
    user_info = get_user_info()
    user_id = user_info.get('user_id')

    convo = HISTORY.get_conversation(conversation_id, user_id=user_id)

    if not convo:
        return jsonify({'error': 'Conversation not found'}), 404

    return jsonify({
        'id': conversation_id,
        'title': convo.get('title'),
        'model': convo.get('model'),
        'messages': convo.get('messages', []),
        'created_at': convo.get('created_at'),
        'last_modified': convo.get('last_modified')
    })
```

##### Create New Conversation
```python
@app.route('/api/conversations', methods=['POST'])
def api_create_conversation():
    user_info = get_user_info()
    user_id = user_info.get('user_id')

    data = request.json
    cid = str(uuid.uuid4())[:8]

    conversation = {
        'title': 'New chat',
        'model': data.get('model', DEFAULT_MODEL),
        'messages': [],
        'created_at': datetime.now(timezone.utc).isoformat(),
        'last_modified': datetime.now(timezone.utc).isoformat()
    }

    HISTORY.save_conversation(cid, conversation, user_id=user_id)

    return jsonify({'id': cid, **conversation}), 201
```

##### Rename Conversation
```python
@app.route('/api/conversations/<conversation_id>', methods=['PUT'])
def api_update_conversation(conversation_id):
    user_info = get_user_info()
    user_id = user_info.get('user_id')

    data = request.json
    convo = HISTORY.get_conversation(conversation_id, user_id=user_id)

    if not convo:
        return jsonify({'error': 'Conversation not found'}), 404

    # Update title only (don't update last_modified for rename)
    if 'title' in data:
        convo['title'] = data['title']

    HISTORY.save_conversation(conversation_id, convo, user_id=user_id)

    return jsonify({'id': conversation_id, **convo})
```

##### Delete Conversation
```python
@app.route('/api/conversations/<conversation_id>', methods=['DELETE'])
def api_delete_conversation(conversation_id):
    user_info = get_user_info()
    user_id = user_info.get('user_id')

    HISTORY.delete_conversation(conversation_id, user_id=user_id)

    return '', 204
```

##### Send Message
```python
@app.route('/api/conversations/<conversation_id>/messages', methods=['POST'])
def api_send_message(conversation_id):
    user_info = get_user_info()
    user_id = user_info.get('user_id')

    data = request.json
    user_message = data.get('message', '').strip()

    if not user_message:
        return jsonify({'error': 'Message cannot be empty'}), 400

    # Get conversation
    convo = HISTORY.get_conversation(conversation_id, user_id=user_id)
    if not convo:
        return jsonify({'error': 'Conversation not found'}), 404

    # Append user message
    convo['messages'].append({
        'role': 'user',
        'content': user_message,
        'time': datetime.now(timezone.utc).isoformat()
    })

    # Auto-generate title from first message
    if convo['title'] == 'New chat':
        convo['title'] = title_from_first_user_message(user_message)

    # Call LLM stub
    reply = call_llm_stub(convo['model'], build_llm_messages(convo['messages']))

    # Append assistant message
    convo['messages'].append({
        'role': 'assistant',
        'content': reply,
        'time': datetime.now(timezone.utc).isoformat()
    })

    # Update last_modified (moves chat to top of list)
    convo['last_modified'] = datetime.now(timezone.utc).isoformat()

    # Save to storage (write-through: postgres first, then redis)
    HISTORY.save_conversation(conversation_id, convo, user_id=user_id)

    return jsonify({
        'user_message': convo['messages'][-2],
        'assistant_message': convo['messages'][-1],
        'title': convo['title']
    })
```

##### List Models
```python
@app.route('/api/models')
def api_models():
    return jsonify([
        'gpt-4o-mini',
        'gpt-4o',
        'gpt-4.1',
        'gpt-3.5-turbo',
        'local-llm'
    ])
```

#### Helper Functions (Reused from app.py)
```python
def title_from_first_user_message(msg: str) -> str:
    """Derive a short, single-line chat title from the user's first message."""
    trimmed = (msg or "New chat").strip().replace("\n", " ")
    return (trimmed[:28] + "…") if len(trimmed) > 29 else (trimmed if trimmed else "New chat")

def call_llm_stub(model: str, messages: List[Dict]) -> str:
    """Placeholder LLM: echo the user's last message for the chosen model."""
    user_last = next((m["content"] for m in reversed(messages) if m["role"] == "user"), "Hello!")
    return f"(Stubbed {model}) You said: {user_last}"

def build_llm_messages(messages: List[Dict]) -> List[Dict]:
    """Convert internal message dicts to an OpenAI-style message list."""
    return [{"role": m["role"], "content": m["content"]} for m in messages]
```

---

### 2. `static/index.html` (Frontend with Inline JavaScript)

Based on existing `index.html` design, add `<script>` tag before `</body>`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <!-- ... existing head content (CSS from index.html) ... -->
</head>
<body>
    <!-- ... existing HTML structure from index.html ... -->

    <!-- Key differences from mockup: -->
    <!-- 1. User profile section: Replace hardcoded "Stanley Yuan" with dynamic user info -->
    <!-- 2. Chat list: Replace hardcoded chats with dynamic rendering from API -->
    <!-- 3. Model selector: Make functional with API integration -->
    <!-- 4. Input box: Connect to send message API -->

    <script>
        // ============================================================
        // State Management
        // ============================================================
        let conversations = [];
        let currentConversationId = null;
        let selectedModel = 'gpt-4o-mini';
        let userInfo = null;

        // ============================================================
        // API Client Functions
        // ============================================================
        const API_BASE = '';  // Same origin

        async function fetchUser() {
            const res = await fetch(`${API_BASE}/api/user`);
            return res.json();
        }

        async function fetchConversations() {
            const res = await fetch(`${API_BASE}/api/conversations`);
            conversations = await res.json();
            return conversations;
        }

        async function fetchConversation(id) {
            const res = await fetch(`${API_BASE}/api/conversations/${id}`);
            return res.json();
        }

        async function createConversation() {
            const res = await fetch(`${API_BASE}/api/conversations`, {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({model: selectedModel})
            });
            return res.json();
        }

        async function renameConversation(id, title) {
            const res = await fetch(`${API_BASE}/api/conversations/${id}`, {
                method: 'PUT',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({title})
            });
            return res.json();
        }

        async function deleteConversation(id) {
            await fetch(`${API_BASE}/api/conversations/${id}`, {
                method: 'DELETE'
            });
        }

        async function sendMessage(id, message) {
            const res = await fetch(`${API_BASE}/api/conversations/${id}/messages`, {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({message})
            });
            return res.json();
        }

        // ============================================================
        // UI Rendering Functions
        // ============================================================
        function renderUserInfo() {
            const userProfileDiv = document.querySelector('.user-profile');
            const avatarDiv = userProfileDiv.querySelector('.avatar');
            const userNameSpan = userProfileDiv.querySelector('.user-name');
            const userTagSpan = userProfileDiv.querySelector('.user-tag');

            if (userInfo.mode === 'local') {
                avatarDiv.textContent = 'L';
                userNameSpan.textContent = 'Local Mode';
                userTagSpan.textContent = '';
            } else if (userInfo.mode === 'local_psql') {
                avatarDiv.textContent = userInfo.user_name.charAt(0).toUpperCase();
                userNameSpan.textContent = userInfo.user_name;
                userTagSpan.textContent = 'Test (PostgreSQL)';
            } else if (userInfo.mode === 'local_redis') {
                avatarDiv.textContent = userInfo.user_name.charAt(0).toUpperCase();
                userNameSpan.textContent = userInfo.user_name;
                userTagSpan.textContent = 'Test (Redis)';
            } else {
                avatarDiv.textContent = userInfo.user_name.charAt(0).toUpperCase();
                userNameSpan.textContent = userInfo.user_name;
                userTagSpan.textContent = 'Plus';
            }
        }

        function renderConversationsList() {
            const chatListDiv = document.querySelector('.chat-list');
            chatListDiv.innerHTML = '';

            conversations.forEach(convo => {
                const chatItemDiv = document.createElement('div');
                chatItemDiv.className = 'chat-item';
                chatItemDiv.innerHTML = `
                    <span class="chat-title">${convo.title}</span>
                    <div class="menu-wrapper">
                        <button class="options-trigger">
                            <svg class="icon icon-sm" viewBox="0 0 24 24">
                                <circle cx="12" cy="12" r="1"></circle>
                                <circle cx="19" cy="12" r="1"></circle>
                                <circle cx="5" cy="12" r="1"></circle>
                            </svg>
                        </button>
                        <div class="dropdown-menu">
                            <div class="menu-item" data-action="rename" data-id="${convo.id}">
                                <svg class="icon icon-sm" viewBox="0 0 24 24">
                                    <path d="M17 3a2.828 2.828 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5L17 3z"></path>
                                </svg>
                                Rename
                            </div>
                            <div class="menu-item delete" data-action="delete" data-id="${convo.id}">
                                <svg class="icon icon-sm" viewBox="0 0 24 24">
                                    <polyline points="3 6 5 6 21 6"></polyline>
                                    <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
                                </svg>
                                Delete
                            </div>
                        </div>
                    </div>
                `;

                // Click handler for chat title
                chatItemDiv.querySelector('.chat-title').addEventListener('click', () => {
                    selectConversation(convo.id);
                });

                chatListDiv.appendChild(chatItemDiv);
            });

            // Attach menu item handlers
            document.querySelectorAll('.menu-item').forEach(item => {
                item.addEventListener('click', handleMenuAction);
            });
        }

        function renderWelcomeScreen() {
            const chatCanvas = document.querySelector('.chat-canvas');
            chatCanvas.innerHTML = `
                <h1 class="welcome-text">How can I help, ${userInfo.user_name.split(' ')[0]}?</h1>
                <div class="input-wrapper">
                    <div class="input-box">
                        <button class="icon-btn">
                            <svg class="icon" viewBox="0 0 24 24">
                                <line x1="12" y1="5" x2="12" y2="19"></line>
                                <line x1="5" y1="12" x2="19" y2="12"></line>
                            </svg>
                        </button>
                        <input type="text" class="input-text" placeholder="Ask anything" id="message-input">
                        <button class="icon-btn" id="send-btn">
                            <svg class="icon" style="fill:#999; stroke:none;" viewBox="0 0 24 24">
                                <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"></path>
                            </svg>
                        </button>
                    </div>
                </div>
            `;

            attachInputHandlers();
        }

        function renderConversation(convo) {
            const chatCanvas = document.querySelector('.chat-canvas');
            chatCanvas.innerHTML = `
                <div class="messages-container" style="flex: 1; overflow-y: auto; padding: 20px; max-width: 768px; width: 100%; margin: 0 auto;">
                    ${convo.messages.map(msg => `
                        <div class="message ${msg.role}" style="margin-bottom: 20px;">
                            <div style="font-weight: 600; margin-bottom: 8px;">${msg.role === 'user' ? 'You' : 'Assistant'}</div>
                            <div style="white-space: pre-wrap;">${msg.content}</div>
                        </div>
                    `).join('')}
                </div>
                <div class="input-wrapper" style="width: 100%; max-width: 768px; padding: 0 20px;">
                    <div class="input-box">
                        <button class="icon-btn">
                            <svg class="icon" viewBox="0 0 24 24">
                                <line x1="12" y1="5" x2="12" y2="19"></line>
                                <line x1="5" y1="12" x2="19" y2="12"></line>
                            </svg>
                        </button>
                        <input type="text" class="input-text" placeholder="Message…" id="message-input">
                        <button class="icon-btn" id="send-btn">
                            <svg class="icon" style="fill:#999; stroke:none;" viewBox="0 0 24 24">
                                <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"></path>
                            </svg>
                        </button>
                    </div>
                </div>
            `;

            attachInputHandlers();

            // Scroll to bottom
            const messagesContainer = chatCanvas.querySelector('.messages-container');
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }

        // ============================================================
        // Event Handlers
        // ============================================================
        async function handleNewChat() {
            const newConvo = await createConversation();
            await fetchConversations();  // Refresh list
            renderConversationsList();
            selectConversation(newConvo.id);
        }

        async function selectConversation(id) {
            currentConversationId = id;

            // Load full conversation if messages not loaded
            const convo = conversations.find(c => c.id === id);
            if (!convo.messages || convo.messages.length === 0) {
                const fullConvo = await fetchConversation(id);
                Object.assign(convo, fullConvo);
            }

            if (convo.messages.length === 0) {
                renderWelcomeScreen();
            } else {
                renderConversation(convo);
            }
        }

        async function handleMenuAction(e) {
            const action = e.currentTarget.dataset.action;
            const id = e.currentTarget.dataset.id;

            if (action === 'rename') {
                const newTitle = prompt('Enter new title:');
                if (newTitle && newTitle.trim()) {
                    await renameConversation(id, newTitle.trim());
                    await fetchConversations();
                    renderConversationsList();
                }
            } else if (action === 'delete') {
                if (confirm('Delete this conversation?')) {
                    await deleteConversation(id);
                    await fetchConversations();
                    renderConversationsList();

                    if (currentConversationId === id) {
                        // If deleted current chat, create new one
                        await handleNewChat();
                    }
                }
            }
        }

        async function handleSendMessage() {
            const input = document.getElementById('message-input');
            const message = input.value.trim();

            if (!message) return;

            // Create new chat if needed
            if (!currentConversationId) {
                const newConvo = await createConversation();
                currentConversationId = newConvo.id;
            }

            input.value = '';

            // Send message
            const result = await sendMessage(currentConversationId, message);

            // Refresh conversations list (chat moved to top)
            await fetchConversations();
            renderConversationsList();

            // Reload current conversation
            const convo = await fetchConversation(currentConversationId);
            renderConversation(convo);
        }

        function attachInputHandlers() {
            const input = document.getElementById('message-input');
            const sendBtn = document.getElementById('send-btn');

            sendBtn.addEventListener('click', handleSendMessage);
            input.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    handleSendMessage();
                }
            });
        }

        // ============================================================
        // Initialization
        // ============================================================
        async function init() {
            // Load user info
            userInfo = await fetchUser();
            renderUserInfo();

            // Load conversations
            await fetchConversations();
            renderConversationsList();

            // Select first conversation or show welcome
            if (conversations.length > 0) {
                selectConversation(conversations[0].id);
            } else {
                await handleNewChat();
            }

            // Attach new chat button handler
            document.querySelector('.nav-item').addEventListener('click', handleNewChat);
        }

        // Start app
        init();
    </script>
</body>
</html>
```

---

## Files to Modify

### 3. `Dockerfile`

**Changes**:
```diff
- # Copy application files
- COPY app.py chat_history_manager.py ./
+ # Copy Flask application files
+ COPY flask_app.py chat_history_manager.py ./
+ COPY static/ ./static/
  COPY .env .

- # Start Streamlit application using uv run
- CMD ["uv", "run", "streamlit", "run", "app.py", "--server.port=8000", "--server.address=0.0.0.0"]
+ # Start Flask application using Gunicorn
+ CMD ["uv", "run", "gunicorn", "-b", "0.0.0.0:8000", "-w", "4", "flask_app:app"]
```

**Complete Updated Dockerfile**:
```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Install uv package manager
RUN pip install --no-cache-dir uv

# Copy dependency configuration
COPY pyproject.toml .

# Install dependencies using uv
RUN uv sync

# Copy Flask application files
COPY flask_app.py chat_history_manager.py ./
COPY static/ ./static/
COPY .env .

# Expose port (documentation only - actual port set via WEBSITES_PORT)
EXPOSE 8000

# Start Flask application using Gunicorn
CMD ["uv", "run", "gunicorn", "-b", "0.0.0.0:8000", "-w", "4", "flask_app:app"]
```

---

### 4. `pyproject.toml`

**Add Flask dependencies**:
```toml
[project]
name = "chatui-sso"
version = "0.1.0"
description = "Chat UI with SSO authentication"
requires-python = ">=3.12"
dependencies = [
    "streamlit>=1.36.0",        # Keep for backup
    "flask>=3.0.0",             # NEW: Web framework
    "flask-cors>=4.0.0",        # NEW: CORS support
    "gunicorn>=21.2.0",         # NEW: WSGI server
    "psycopg2-binary==2.9.9",   # PostgreSQL
    "python-dotenv==1.0.0",     # Environment variables
    "redis>=5.0.0",             # Redis cache
]
```

---

### 5. `deployment/build_container.sh`

**No changes needed** ✅

The script already:
- Builds Docker image with `docker buildx build`
- Pushes to ACR
- Handles tags correctly

Since we're using vanilla JavaScript (no npm/build step), the script works as-is.

---

## Files to Keep Unchanged

### ✅ `app.py` (Streamlit Version)
- Keep as backup/reference
- No modifications needed

### ✅ `chat_history_manager.py`
- Already implements write-through caching correctly
- No modifications needed

### ✅ `deployment/deploy_script.sh`
- Already uses container deployment
- No modifications needed

### ✅ `.env` and `.env.example`
- No Flask-specific variables needed (no sessions, no secret key)
- Keep existing variables as-is

---

## Write-Through Caching (Already Implemented)

### Current Implementation in `chat_history_manager.py`

```python
# Line 735-771
def save_conversation(self, conversation_id, conversation, user_id=None):
    if self.mode == "redis":
        # 1. Save to PostgreSQL FIRST (source of truth)
        self.postgres_backend.save_conversation(conversation_id, conversation, user_id)

        # 2. Update Redis cache AFTER (for fast reads)
        self.redis_backend.save_conversation(conversation_id, conversation, user_id)
    elif self.mode == "postgres":
        self.postgres_backend.save_conversation(conversation_id, conversation, user_id)
    else:  # local
        self.local_backend.save_conversation(conversation_id, conversation, user_id)
```

### Pattern
1. **Write to PostgreSQL** first (durable storage)
2. **Update Redis cache** second (fast reads)
3. **If Redis fails**, data is safe in PostgreSQL
4. **Reads**: Cache-first (Redis → PostgreSQL fallback)

**Result**: ✅ No changes needed - pattern already correct

---

## Conversation Sorting Logic

### Backend (Flask API)
```python
@app.route('/api/conversations')
def api_conversations():
    conversations = HISTORY.list_conversations(user_id=user_id)

    # Sort by last_modified DESC (newest first)
    sorted_convos = sorted(
        conversations,
        key=lambda x: x[1].get('last_modified', x[1].get('created_at', '')),
        reverse=True
    )

    return jsonify(sorted_convos)
```

### Auto-Update on Message Send
```python
@app.route('/api/conversations/<id>/messages', methods=['POST'])
def api_send_message(conversation_id):
    # ... append user message, call LLM, append response ...

    # Update timestamp (moves chat to top)
    convo['last_modified'] = datetime.now(timezone.utc).isoformat()

    # Save (write-through: postgres → redis)
    HISTORY.save_conversation(conversation_id, convo, user_id=user_id)

    # Frontend re-fetches /api/conversations (already sorted)
```

### Frontend
- Displays conversations in order received from API
- After sending message, re-fetches `/api/conversations` to get updated sort order
- Chat automatically appears at top of list

---

## Migration Steps

### 1. Create Flask Backend
```bash
# Create flask_app.py with all endpoints
# Test locally: python -m flask --app flask_app run
```

### 2. Create Frontend
```bash
# Create static/index.html with inline JavaScript
# Copy CSS from existing index.html
# Add <script> tag with API integration
```

### 3. Update Dependencies
```bash
# Edit pyproject.toml
# Run: uv sync
```

### 4. Update Dockerfile
```bash
# Modify Dockerfile to:
# - Copy static/ folder
# - Run Gunicorn instead of Streamlit
```

### 5. Test Locally
```bash
# Build container
cd deployment
./build_container.sh build

# Run container
docker run -p 8000:8000 <image-name>:latest

# Visit: http://localhost:8000
```

### 6. Deploy to Azure
```bash
# Build and push to ACR
cd deployment
./build_container.sh all

# Deploy container
./deploy_script.sh app
```

---

## Testing Checklist

### Functionality
- [ ] User info displays correctly (local/SSO modes)
- [ ] Conversations list loads and displays
- [ ] Conversations sorted by last_modified (newest first)
- [ ] Click chat → loads messages
- [ ] Send message → updates chat, moves to top
- [ ] New chat → creates empty conversation
- [ ] Rename chat → updates title
- [ ] Delete chat → removes from list
- [ ] Model selector → persists selection

### Design Fidelity
- [ ] Sidebar matches index.html design
- [ ] Chat items match styling
- [ ] 3-dots dropdown works (Rename/Delete)
- [ ] Model selector dropdown works
- [ ] Welcome screen displays correctly
- [ ] Message input box styled correctly
- [ ] User profile section at bottom left
- [ ] Hover effects work as expected

### Backend
- [ ] PostgreSQL mode: data persists correctly
- [ ] Redis mode: write-through caching works
- [ ] Local mode: JSON files created correctly
- [ ] SSO headers extracted correctly
- [ ] Stub LLM returns expected response

### Deployment
- [ ] Docker image builds successfully
- [ ] Container runs on port 8000
- [ ] Azure deployment succeeds
- [ ] App starts without errors
- [ ] Logs show Gunicorn workers running

---

## Future Enhancements (Out of Scope)

- **WebSocket support**: For streaming LLM responses
- **Real LLM integration**: Replace stub with Azure OpenAI
- **Search functionality**: Implement chat search
- **Pagination**: For large conversation lists
- **Message editing**: Edit/delete individual messages
- **Export**: Download conversation as text/JSON
- **Themes**: Dark mode support

---

## Questions & Clarifications

### ❌ Not Needed
- `FLASK_SECRET_KEY`: No server-side sessions (client-side state + SSO headers)
- `FLASK_ENV`: Deprecated in Flask 3.0+
- JavaScript build tools: Vanilla JS requires no compilation
- `requirements.txt`: Using `uv` for dependency management

### ✅ Already Implemented
- Write-through caching pattern (PostgreSQL → Redis)
- User isolation via `user_client_id`
- History filtering (last N days)
- Atomic database transactions

---

## Summary

### New Files
1. `flask_app.py` - Flask backend with REST API
2. `static/index.html` - Frontend with vanilla JS

### Modified Files
1. `Dockerfile` - Copy static/, run Gunicorn
2. `pyproject.toml` - Add Flask dependencies

### Unchanged Files
- `app.py` (Streamlit backup)
- `chat_history_manager.py` (reused as-is)
- `deployment/build_container.sh` (already correct)
- `deployment/deploy_script.sh` (already container-based)
- `.env` / `.env.example` (no new vars needed)

### Key Features
- ✅ Exact visual match to `index.html` design
- ✅ Auto-sorted conversations (newest first)
- ✅ Chat moves to top after message
- ✅ Write-through caching (postgres → redis)
- ✅ SSO authentication via Azure Easy Auth
- ✅ No JavaScript build step required
- ✅ Container-based deployment

---

**End of Plan**
