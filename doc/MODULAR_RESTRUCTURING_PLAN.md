# Modular Restructuring Plan

**Status**: Planning
**Created**: 2025-11-20
**Goal**: Restructure the Flask project into a modular architecture with separated storage backends following best practices

---

## Overview

This document outlines the plan to restructure the chatui-sso Flask application from a flat file structure into a proper modular architecture. The main objectives are:

1. **Separate storage backends** - Split `chat_history_manager.py` into individual backend modules
2. **Organize static files** - Move `static/` directory under `app/` for better organization
3. **Follow Flask best practices** - Create proper module structure for scalability
4. **Update containerization** - Ensure Docker build works with new structure

---

## Current Structure

```
chatui-sso/
├── flask_app.py                 # Main Flask application (347 lines)
├── chat_history_manager.py      # Monolithic storage layer (908 lines)
│   ├── PostgreSQLBackend        # Lines 31-290
│   ├── RedisBackend             # Lines 292-628
│   └── ChatHistoryManager       # Lines 630-908 (includes local JSON logic)
├── static/                      # Frontend assets (root level)
│   ├── index.html
│   ├── script.js
│   └── styles.css
├── app/                         # Empty directory (unused)
├── deployment/
│   ├── simplified.bicep
│   ├── build_container.sh
│   ├── deploy_script.sh
│   └── init.sql
├── Dockerfile
└── pyproject.toml
```

**Issues with Current Structure:**
- All storage backends in single 908-line file
- Static files at root level instead of under `app/`
- No clear module separation
- Difficult to test individual backends
- Not following Flask conventions

---

## Target Structure

```
chatui-sso/
├── app/
│   ├── __init__.py              # Flask app initialization (empty for now)
│   ├── storage/
│   │   ├── __init__.py          # Public API exports
│   │   ├── local.py             # Local JSON backend (~100 lines)
│   │   ├── postgresql.py        # PostgreSQL backend (~260 lines)
│   │   ├── redis.py             # Redis cache backend (~340 lines)
│   │   └── manager.py           # ChatHistoryManager orchestrator (~280 lines)
│   └── static/                  # Frontend assets (moved)
│       ├── index.html
│       ├── script.js
│       └── styles.css
├── flask_app.py                 # Main entry point (updated imports)
├── deployment/                  # No changes needed
├── Dockerfile                   # Updated COPY commands
└── pyproject.toml              # Unchanged
```

**Benefits:**
- ✅ Each backend isolated in its own file
- ✅ Clear separation of concerns
- ✅ Easier unit testing
- ✅ Better maintainability
- ✅ Follows Flask best practices
- ✅ Scalable for future services layer

---

## Implementation Plan

### Phase 1: Create Module Structure

#### Step 1.1: Create Directory Structure
```bash
mkdir -p app/storage
touch app/__init__.py
touch app/storage/__init__.py
```

#### Step 1.2: Create Public API Export
**File: `app/storage/__init__.py`**
```python
"""Storage backends for chat history."""
from .manager import ChatHistoryManager

__all__ = ['ChatHistoryManager']
```

---

### Phase 2: Extract Storage Backends

#### Step 2.1: Create Local JSON Backend
**File: `app/storage/local.py`**

Extract local JSON storage logic from `ChatHistoryManager` class.

**Content:**
- Class: `LocalBackend(base_dir: Path)`
- Methods:
  - `list_conversations() -> List[Tuple[str, Dict]]`
  - `get_conversation(conversation_id: str) -> Optional[Dict]`
  - `save_conversation(conversation_id: str, conversation: Dict) -> None`
  - `delete_conversation(conversation_id: str) -> None`
  - `close() -> None`
- Helper methods:
  - `_ensure_dir(path: Path) -> None`
  - `_iter_json_files(directory: Path) -> Iterable[Path]`
  - `_safe_read_json(path: Path) -> Optional[Dict]`

**Source:** Extract from `ChatHistoryManager.__init__()` (mode="local" logic) and related methods

**Imports needed:**
```python
import json
import os
from datetime import datetime, timezone
from pathlib import Path
from typing import Dict, Iterable, List, Optional, Tuple
```

---

#### Step 2.2: Move PostgreSQL Backend
**File: `app/storage/postgresql.py`**

Move `PostgreSQLBackend` class from `chat_history_manager.py` lines 31-290.

**Content:**
- Class: `PostgreSQLBackend`
- All existing methods (no changes):
  - `__init__(connection_string: str)`
  - `list_conversations(user_id: str, days: int) -> List[Tuple[str, Dict]]`
  - `get_conversation(conversation_id: str, user_id: str) -> Optional[Dict]`
  - `save_conversation(conversation_id: str, user_id: str, conversation: Dict) -> None`
  - `delete_conversation(conversation_id: str, user_id: str) -> None`
  - `close() -> None`
  - Internal methods: `_get_conn()`, `_put_conn()`

**Imports needed:**
```python
import logging
from datetime import datetime, timedelta, timezone
from typing import Dict, List, Optional, Tuple

try:
    import psycopg2
    from psycopg2 import pool, sql
    from psycopg2.extras import RealDictCursor
    PSYCOPG2_AVAILABLE = True
except ImportError:
    PSYCOPG2_AVAILABLE = False

logger = logging.getLogger(__name__)
```

**No implementation changes** - direct copy/paste from existing code.

---

#### Step 2.3: Move Redis Backend
**File: `app/storage/redis.py`**

Move `RedisBackend` class from `chat_history_manager.py` lines 292-628.

**Content:**
- Class: `RedisBackend`
- All existing methods (no changes):
  - `__init__(redis_host: str, redis_password: str, ...)`
  - `is_available() -> bool`
  - `get_conversations_list(user_id: str, days: int) -> Optional[List[Tuple[str, Dict]]]`
  - `set_conversations_list(user_id: str, conversations: List[Tuple[str, Dict]]) -> bool`
  - `get_conversation_messages(conversation_id: str, user_id: str) -> Optional[Dict]`
  - `set_conversation_messages(conversation_id: str, messages: List[Dict]) -> bool`
  - `update_conversation_metadata(...) -> bool`
  - `append_messages(...) -> bool`
  - `delete_conversation_cache(user_id: str, conversation_id: str) -> bool`
  - `close() -> None`

**Imports needed:**
```python
import json
import logging
from datetime import datetime, timedelta, timezone
from typing import Dict, List, Optional, Tuple

try:
    import redis
    REDIS_AVAILABLE = True
except ImportError:
    REDIS_AVAILABLE = False

logger = logging.getLogger(__name__)
```

**No implementation changes** - direct copy/paste from existing code.

---

#### Step 2.4: Create Storage Manager
**File: `app/storage/manager.py`**

Move `ChatHistoryManager` class from `chat_history_manager.py` lines 630-908, with modifications.

**Key Changes:**
1. **Update imports:**
   ```python
   from __future__ import annotations

   import json
   import os
   import logging
   from pathlib import Path
   from typing import Dict, List, Optional, Tuple

   from .local import LocalBackend
   from .postgresql import PostgreSQLBackend
   from .redis import RedisBackend

   logger = logging.getLogger(__name__)
   ```

2. **Refactor `__init__` method** to use `LocalBackend`:
   ```python
   if self.mode == "local":
       self.store_dir = self.base_dir / ".chat_history"
       self.backend = LocalBackend(self.store_dir)
   ```

3. **Refactor `list_conversations()` for local mode:**
   ```python
   if self.mode == "local":
       return self.backend.list_conversations()
   ```

4. **Refactor `get_conversation()` for local mode:**
   ```python
   if self.mode == "local":
       return self.backend.get_conversation(conversation_id)
   ```

5. **Refactor `save_conversation()` for local mode:**
   ```python
   if self.mode == "local":
       self.backend.save_conversation(conversation_id, conversation)
   ```

6. **Refactor `delete_conversation()` for local mode:**
   ```python
   if self.mode == "local":
       self.backend.delete_conversation(conversation_id)
   ```

7. **Remove static helper methods** (moved to `LocalBackend`):
   - `_ensure_dir()`
   - `_iter_json_files()`
   - `_safe_read_json()`

**All other logic remains unchanged** - postgres/redis modes work the same.

---

### Phase 3: Move Static Files

#### Step 3.1: Move Frontend Assets
```bash
mv static/ app/static/
```

**Result:**
- `app/static/index.html`
- `app/static/script.js`
- `app/static/styles.css`

**No file content changes** - just relocation.

---

### Phase 4: Update Flask Application

#### Step 4.1: Update `flask_app.py`

**Change 1 - Import statement (around line 5):**
```python
# OLD
from chat_history_manager import ChatHistoryManager

# NEW
from app.storage import ChatHistoryManager
```

**Change 2 - Static folder path (around line 20):**
```python
# OLD
app = Flask(__name__, static_folder='static')

# NEW
app = Flask(__name__, static_folder='app/static')
```

**No other changes needed** - all ChatHistoryManager usage remains identical.

---

### Phase 5: Update Containerization

#### Step 5.1: Update Dockerfile

**File: `Dockerfile` (lines 14-17)**

**OLD:**
```dockerfile
# Copy Flask application files
COPY flask_app.py chat_history_manager.py ./
COPY static/ ./static/
COPY .env .
```

**NEW:**
```dockerfile
# Copy Flask application files
COPY flask_app.py ./
COPY app/ ./app/
COPY .env .
```

**Explanation:**
- Remove `chat_history_manager.py` (now split into `app/storage/` modules)
- Copy entire `app/` directory (includes `app/storage/` and `app/static/`)
- Keep `.env` copy unchanged

#### Step 5.2: Verify Deployment Scripts

**No changes needed** for deployment scripts:
- `deployment/build_container.sh` - Just builds Dockerfile
- `deployment/deploy_script.sh` - Just restarts App Service to pull new image

Both scripts are container-agnostic and work with any Dockerfile structure.

---

### Phase 6: Cleanup

#### Step 6.1: Remove Old Files
```bash
rm chat_history_manager.py
rmdir static  # Should be empty after move
```

**Files removed:**
- `chat_history_manager.py` - Functionality moved to `app/storage/` modules

---

## Verification Steps

### Test 1: Import Verification
```bash
python -c "from app.storage import ChatHistoryManager; print('✓ Import successful')"
```

**Expected**: No errors, prints "✓ Import successful"

---

### Test 2: Local Mode Testing
```bash
# Set environment
export CHAT_HISTORY_MODE=local

# Run Flask app
python flask_app.py
```

**Expected**:
- App starts without errors
- Can create conversations via API
- Conversations saved to `.chat_history/` directory
- Static files served correctly at `http://localhost:8000`

---

### Test 3: PostgreSQL Mode Testing
```bash
# Set environment
export CHAT_HISTORY_MODE=local_psql
export POSTGRES_HOST=your-server.postgres.database.azure.com
# ... other postgres env vars

# Run Flask app
python flask_app.py
```

**Expected**:
- App starts without errors
- Can create conversations via API
- Conversations saved to PostgreSQL
- No local JSON files created

---

### Test 4: Redis Mode Testing
```bash
# Set environment
export CHAT_HISTORY_MODE=local_redis
export POSTGRES_HOST=your-server.postgres.database.azure.com
export REDIS_HOST=your-server.redis.cache.windows.net
# ... other env vars

# Run Flask app
python flask_app.py
```

**Expected**:
- App starts without errors
- Redis cache hit/miss logs appear
- Conversations cached in Redis with TTL
- PostgreSQL still has all data (source of truth)

---

### Test 5: Container Build
```bash
cd deployment
./build_container.sh build
```

**Expected**:
- Docker build succeeds
- Image size reasonable (~200-300MB)
- No COPY errors related to missing files

---

### Test 6: Container Run
```bash
docker run -p 8000:8000 stanley-dev-ui-app:latest
```

**Expected**:
- Container starts successfully
- App accessible at `http://localhost:8000`
- Static files load correctly
- API endpoints respond

---

## Rollback Plan

If restructuring causes issues:

### Quick Rollback
```bash
git checkout HEAD -- chat_history_manager.py static/
git clean -fd app/  # Remove new modules
git checkout HEAD -- flask_app.py Dockerfile
```

### Restore Original State
All changes are tracked in git. Use `git reset --hard` to original commit.

---

## Future Enhancements

After this restructuring is complete, consider:

### Phase 2: Services Layer
Create `app/services/` for business logic:
- `app/services/auth.py` - SSO authentication logic
- `app/services/conversation.py` - Conversation management
- `app/services/llm.py` - LLM integration (replace stub)

### Phase 3: Routes Separation
Split `flask_app.py` into:
- `app/routes/api.py` - API endpoints
- `app/routes/frontend.py` - Frontend routes
- `flask_app.py` - Application factory only

### Phase 4: Configuration Module
Create `app/config.py`:
- `DevelopmentConfig`, `ProductionConfig`, `TestConfig` classes
- Centralized environment variable handling

### Phase 5: Testing
Add `tests/` directory:
- `tests/test_storage_local.py`
- `tests/test_storage_postgresql.py`
- `tests/test_storage_redis.py`
- `tests/test_api.py`

---

## File Summary

### Files to Create (6 new files)
1. `app/__init__.py` - Empty module marker
2. `app/storage/__init__.py` - Public API exports (~5 lines)
3. `app/storage/local.py` - Local JSON backend (~100 lines)
4. `app/storage/postgresql.py` - PostgreSQL backend (~260 lines)
5. `app/storage/redis.py` - Redis cache backend (~340 lines)
6. `app/storage/manager.py` - Storage orchestrator (~280 lines)

### Files to Modify (2 files)
1. `flask_app.py` - Update import and static folder path (2 changes)
2. `Dockerfile` - Update COPY commands (lines 14-17)

### Files to Delete (1 file)
1. `chat_history_manager.py` - Functionality moved to modules (~908 lines)

### Files to Move (3 files)
1. `static/index.html` → `app/static/index.html`
2. `static/script.js` → `app/static/script.js`
3. `static/styles.css` → `app/static/styles.css`

### Files Unchanged
- `pyproject.toml` - Dependencies unchanged
- `deployment/build_container.sh` - Container-agnostic
- `deployment/deploy_script.sh` - Container-agnostic
- `deployment/simplified.bicep` - Infrastructure unchanged
- `.env` / `.env.example` - Configuration unchanged

---

## Timeline Estimate

| Phase | Task | Effort |
|-------|------|--------|
| 1 | Create module structure | 5 minutes |
| 2 | Extract storage backends | 30 minutes |
| 3 | Move static files | 2 minutes |
| 4 | Update Flask app | 5 minutes |
| 5 | Update Dockerfile | 3 minutes |
| 6 | Cleanup | 2 minutes |
| 7 | Testing & verification | 20 minutes |
| **Total** | | **~1 hour** |

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Import errors | Low | High | Test imports before deployment |
| Static files not loading | Low | Medium | Verify Flask static_folder path |
| Docker build failure | Low | Medium | Test container build locally first |
| PostgreSQL backend broken | Very Low | High | No code changes, just moved |
| Redis backend broken | Very Low | High | No code changes, just moved |
| Local mode broken | Medium | Medium | New extraction, test thoroughly |

**Overall Risk**: Low - Mostly file movement with minimal code changes.

---

## Success Criteria

Restructuring is successful when:

- ✅ All storage modes work (local, postgres, redis)
- ✅ Static files load correctly in browser
- ✅ Container builds without errors
- ✅ App deploys successfully to Azure
- ✅ All existing API endpoints function unchanged
- ✅ Chat history persists correctly in all modes
- ✅ No regression in functionality

---

## References

- Flask Project Structure: https://flask.palletsprojects.com/en/stable/patterns/packages/
- Python Module System: https://docs.python.org/3/tutorial/modules.html
- Docker Multi-stage Builds: https://docs.docker.com/build/building/multi-stage/

---

**Document Version**: 1.0
**Last Updated**: 2025-11-20
**Author**: Generated by Claude Code
