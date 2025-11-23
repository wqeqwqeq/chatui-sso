# Video Recording Feature Implementation Plan

## Overview

Add a video gallery feature that displays standup videos from Azure Blob Storage. Users can click "Video recording" in the sidebar to view a 6×5 grid of videos, click a video to play it in the main panel, and prepare for future chat-to-video functionality.

## Requirements Summary

- **View Mode**: Display existing videos from storage (no recording functionality for now)
- **Video Discovery**: Backend queries storage account for actual .mp4 files
- **Layout**: 6×5 grid (30 videos visible) with scrolling support
- **Playback**: Clicking a video takes over the main panel (video + message input box)
- **Storage**: Azure Storage Account with VNet integration and RBAC
- **Access**: Anonymous public read access for blob URLs
- **Future**: Message input box reserved for chat-to-video feature

## Architecture Changes

### Current State
- **Storage**: PostgreSQL (conversations) + Redis (cache)
- **Views**: Welcome screen, Conversation view
- **Sidebar**: New chat, Search chats, Video recording (placeholder)

### New State
- **Storage**: Add Azure Storage Account for video blobs
- **Views**: Add Video gallery view, Video player view
- **API**: Add `/api/videos` endpoint for blob listing

## Implementation Phases

### Phase 1: Azure Infrastructure - Storage Account with VNet + RBAC

**Add to `deployment/simplified.bicep`:**

#### Storage Account
```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: '${replace(resourcePrefix, '-', '')}stg'  // e.g., "stanleydevuistg"
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    publicNetworkAccess: 'Enabled'  // Required for anonymous blob read
    networkAcls: {
      defaultAction: 'Deny'
      bypass: 'None'
      virtualNetworkRules: [
        {
          id: appServiceSubnet.id
          action: 'Allow'
        }
      ]
    }
    allowBlobPublicAccess: true  // Enable anonymous blob read
  }
}
```

#### Blob Container
```bicep
resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-01-01' = {
  parent: storageAccount
  name: 'default'
}

resource standupContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-01-01' = {
  parent: blobService
  name: 'standup-recordings'
  properties: {
    publicAccess: 'Blob'  // Anonymous read for individual blobs
  }
}
```

#### RBAC Role Assignment
```bicep
// Built-in role: Storage Blob Data Reader
var storageBlobDataReaderRoleId = '2a2b9908-6b94-4a93-8b4c-2a93f3ab623b'

resource blobDataReaderRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storageAccount.id, userAssignedIdentity.id, 'BlobDataReader')
  scope: storageAccount
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', storageBlobDataReaderRoleId)
    principalId: userAssignedIdentity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}
```

**Key Points:**
- Storage account name: Derived from resource prefix (remove hyphens, add "stg")
- VNet integration: App Service subnet whitelisted for Managed Identity access
- Public access: Enabled at blob level for anonymous read (no auth required for video playback)
- RBAC: User-assigned Managed Identity gets Storage Blob Data Reader role
- No access keys needed in app configuration

---

### Phase 2: Backend API - Video Listing with Managed Identity

**Update `pyproject.toml` dependencies:**
```toml
dependencies = [
    # ... existing dependencies ...
    "azure-storage-blob>=12.19.0",
    "azure-identity>=1.15.0",
]
```

**Add to `flask_app.py`:**

```python
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient
from datetime import datetime

# Derive storage account name from resource prefix
RESOURCE_PREFIX = os.getenv('RESOURCE_PREFIX', 'stanley-dev-ui')
STORAGE_ACCOUNT_NAME = f"{RESOURCE_PREFIX.replace('-', '')}stg"
CONTAINER_NAME = 'standup-recordings'

@app.route('/api/videos', methods=['GET'])
def list_videos():
    """List all videos in the standup-recordings container"""
    try:
        # Use Managed Identity for authentication
        credential = DefaultAzureCredential()
        account_url = f"https://{STORAGE_ACCOUNT_NAME}.blob.core.windows.net"

        # Create blob service client
        blob_service_client = BlobServiceClient(account_url, credential=credential)
        container_client = blob_service_client.get_container_client(CONTAINER_NAME)

        # List all .mp4 blobs
        videos = []
        for blob in container_client.list_blobs():
            if blob.name.endswith('.mp4'):
                # Extract title from filename (e.g., "2025-11-21-standup.mp4" -> "2025-11-21 Standup")
                title = blob.name.replace('.mp4', '').replace('-standup', ' Standup')

                videos.append({
                    'filename': blob.name,
                    'title': title,
                    'blob_url': f"{account_url}/{CONTAINER_NAME}/{blob.name}",
                    'last_modified': blob.last_modified.isoformat() if blob.last_modified else None,
                    'size_mb': round(blob.size / (1024 * 1024), 2) if blob.size else 0
                })

        # Sort by filename (most recent first)
        videos.sort(key=lambda x: x['filename'], reverse=True)

        return jsonify({'videos': videos}), 200

    except Exception as e:
        logger.error(f"Error listing videos: {str(e)}")
        return jsonify({'error': 'Failed to fetch videos', 'details': str(e)}), 500
```

**Environment variable (optional):**
- `RESOURCE_PREFIX`: Defaults to 'stanley-dev-ui', used to derive storage account name

---

### Phase 3: Frontend - Video Gallery View (6×5 Grid)

**Update `static/script.js`:**

```javascript
// State management (add to existing state variables)
let currentView = 'chat';  // 'chat', 'video-gallery', 'video-player'
let currentVideoUrl = null;
let currentVideoTitle = null;

// Fetch videos from backend
async function fetchVideos() {
    try {
        const response = await fetch('/api/videos');
        const data = await response.json();
        return data.videos || [];
    } catch (error) {
        console.error('Error fetching videos:', error);
        return [];
    }
}

// Render video gallery view
function renderVideoGallery(videos) {
    currentView = 'video-gallery';
    const canvas = document.getElementById('chat-canvas');
    canvas.className = 'chat-canvas video-gallery';

    if (videos.length === 0) {
        canvas.innerHTML = `
            <div class="empty-state">
                <p>No videos found</p>
                <p class="subtitle">Upload videos to the standup-recordings container</p>
            </div>
        `;
        return;
    }

    canvas.innerHTML = `
        <div class="video-gallery-view">
            <div class="video-grid">
                ${videos.map(video => `
                    <div class="video-card" onclick="selectVideo('${video.blob_url}', '${video.title}')">
                        <div class="video-thumbnail">
                            <video src="${video.blob_url}" preload="metadata"></video>
                            <div class="play-overlay">
                                <svg class="play-icon" viewBox="0 0 24 24" fill="white">
                                    <path d="M8 5v14l11-7z"/>
                                </svg>
                            </div>
                        </div>
                        <div class="video-info">
                            <h3 class="video-title">${video.title}</h3>
                            <p class="video-meta">${video.size_mb} MB</p>
                        </div>
                    </div>
                `).join('')}
            </div>
            <div class="input-container decorative">
                <textarea placeholder="Future: search videos or add notes..." disabled></textarea>
                <button class="send-btn" disabled>
                    <svg viewBox="0 0 24 24" fill="currentColor">
                        <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/>
                    </svg>
                </button>
            </div>
        </div>
    `;
}

// Update video recording button click handler
document.getElementById('video-recording-btn').addEventListener('click', async () => {
    const videos = await fetchVideos();
    renderVideoGallery(videos);
});
```

**HTML Structure:**
```html
<div class="video-gallery-view">
  <div class="video-grid">
    <!-- 30 video cards (6 columns × 5 rows) -->
    <div class="video-card">
      <div class="video-thumbnail">
        <video src="blob-url" preload="metadata"></video>
        <div class="play-overlay">
          <svg class="play-icon">...</svg>
        </div>
      </div>
      <div class="video-info">
        <h3 class="video-title">2025-11-21 Standup</h3>
        <p class="video-meta">15.3 MB</p>
      </div>
    </div>
  </div>
  <div class="input-container decorative">
    <textarea disabled placeholder="Future: search or chat..."></textarea>
  </div>
</div>
```

---

### Phase 4: Frontend - Video Player View (Full Panel)

**Add to `static/script.js`:**

```javascript
// Select and play a video
function selectVideo(videoUrl, title) {
    currentView = 'video-player';
    currentVideoUrl = videoUrl;
    currentVideoTitle = title;
    renderVideoPlayer();
}

// Render video player view
function renderVideoPlayer() {
    const canvas = document.getElementById('chat-canvas');
    canvas.className = 'chat-canvas video-player';

    canvas.innerHTML = `
        <div class="video-player-view">
            <div class="video-header">
                <button class="back-btn" onclick="backToGallery()">
                    <svg viewBox="0 0 24 24" fill="currentColor">
                        <path d="M20 11H7.83l5.59-5.59L12 4l-8 8 8 8 1.41-1.41L7.83 13H20v-2z"/>
                    </svg>
                    Back to Videos
                </button>
                <h2 class="video-title">${currentVideoTitle}</h2>
            </div>
            <div class="video-container">
                <video src="${currentVideoUrl}" controls autoplay controlsList="nodownload">
                    Your browser does not support the video tag.
                </video>
            </div>
            <div class="input-container">
                <textarea placeholder="Chat about this video (coming soon)..." disabled></textarea>
                <button class="send-btn" disabled>
                    <svg viewBox="0 0 24 24" fill="currentColor">
                        <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/>
                    </svg>
                </button>
            </div>
        </div>
    `;
}

// Back to video gallery
async function backToGallery() {
    const videos = await fetchVideos();
    renderVideoGallery(videos);
}
```

**HTML Structure:**
```html
<div class="video-player-view">
  <div class="video-header">
    <button class="back-btn">← Back to Videos</button>
    <h2 class="video-title">2025-11-21 Standup</h2>
  </div>
  <div class="video-container">
    <video src="blob-url" controls autoplay></video>
  </div>
  <div class="input-container">
    <textarea disabled placeholder="Chat about this video..."></textarea>
    <button class="send-btn" disabled>Send</button>
  </div>
</div>
```

**Yes, we use HTML5 `<video>` tag** for both thumbnail preview and playback.

---

### Phase 5: Styling - Gallery Grid & Video Player

**Add to `static/styles.css`:**

```css
/* Video Gallery View */
.video-gallery-view {
    display: flex;
    flex-direction: column;
    height: 100%;
    padding: 2rem;
    max-width: 1400px;
    margin: 0 auto;
}

.video-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 1.5rem;
    margin-bottom: 3rem;
    overflow-y: auto;
}

.video-card {
    background: #fff;
    border: 1px solid #e0e0e0;
    border-radius: 12px;
    overflow: hidden;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
}

.video-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.video-thumbnail {
    position: relative;
    width: 100%;
    padding-top: 56.25%; /* 16:9 aspect ratio */
    background: #000;
    overflow: hidden;
}

.video-thumbnail video {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.play-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(0,0,0,0.3);
    opacity: 0;
    transition: opacity 0.2s;
}

.video-card:hover .play-overlay {
    opacity: 1;
}

.play-icon {
    width: 48px;
    height: 48px;
}

.video-info {
    padding: 1rem;
}

.video-title {
    font-size: 0.95rem;
    font-weight: 600;
    margin: 0 0 0.5rem 0;
    color: #333;
}

.video-meta {
    font-size: 0.85rem;
    color: #666;
    margin: 0;
}

/* Decorative input in gallery */
.input-container.decorative {
    margin-top: auto;
    pointer-events: none;
    opacity: 0.6;
}

/* Video Player View */
.video-player-view {
    display: flex;
    flex-direction: column;
    height: 100%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem;
}

.video-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1.5rem;
}

.back-btn {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.5rem 1rem;
    background: #f4f4f4;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.95rem;
    transition: background 0.2s;
}

.back-btn:hover {
    background: #e0e0e0;
}

.back-btn svg {
    width: 20px;
    height: 20px;
}

.video-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #000;
    border-radius: 12px;
    overflow: hidden;
    margin-bottom: 2rem;
}

.video-container video {
    width: 100%;
    max-height: 70vh;
    object-fit: contain;
}

/* Responsive */
@media (max-width: 1400px) {
    .video-grid {
        grid-template-columns: repeat(5, 1fr);
    }
}

@media (max-width: 1024px) {
    .video-grid {
        grid-template-columns: repeat(4, 1fr);
    }
}

@media (max-width: 768px) {
    .video-grid {
        grid-template-columns: repeat(3, 1fr);
        gap: 1rem;
    }

    .video-gallery-view,
    .video-player-view {
        padding: 1rem;
    }
}

@media (max-width: 480px) {
    .video-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Empty state */
.empty-state {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100%;
    color: #666;
}

.empty-state .subtitle {
    font-size: 0.9rem;
    color: #999;
}
```

---

### Phase 6: Deployment & Testing

#### Step 1: Deploy Infrastructure

```bash
cd deployment
./deploy_infra.sh app
```

This will:
- Create storage account `${resourcePrefix}stg`
- Assign Storage Blob Data Reader role to Managed Identity
- Create `standup-recordings` container with public blob access
- Configure VNet integration and firewall rules

#### Step 2: Upload Test Videos

Using Azure CLI:
```bash
# Set variables
RESOURCE_PREFIX="stanley-dev-ui"
STORAGE_ACCOUNT="${RESOURCE_PREFIX//\-/}stg"  # Remove hyphens
CONTAINER="standup-recordings"

# Upload videos
az storage blob upload-batch \
  --account-name $STORAGE_ACCOUNT \
  --destination $CONTAINER \
  --source ./test-videos \
  --pattern "*.mp4" \
  --auth-mode login
```

Or using Azure Portal:
1. Navigate to Storage Account → Containers → `standup-recordings`
2. Click "Upload" and select .mp4 files
3. Ensure files follow naming pattern: `YYYY-MM-DD-standup.mp4`

#### Step 3: Install Dependencies

```bash
cd /Users/wqeq/Desktop/project/chatui-sso
uv sync  # Installs azure-storage-blob and azure-identity
```

#### Step 4: Deploy Application

```bash
cd deployment
./build_container.sh all    # Build and push to ACR
./deploy_script.sh app      # Deploy to App Service
```

#### Step 5: Verify Deployment

**Check RBAC:**
```bash
az role assignment list \
  --scope /subscriptions/{sub-id}/resourceGroups/{rg}/providers/Microsoft.Storage/storageAccounts/${STORAGE_ACCOUNT} \
  --query "[?principalType=='ServicePrincipal']"
```

**Test API endpoint:**
```bash
curl https://your-app.azurewebsites.net/api/videos
```

**Test frontend:**
1. Navigate to app URL
2. Click "Video recording" in sidebar
3. Verify video grid displays
4. Click a video card
5. Verify video player opens and plays
6. Click "Back to Videos"
7. Verify return to gallery

---

## Success Criteria

- [ ] Storage account created with VNet integration
- [ ] RBAC role assigned to Managed Identity
- [ ] `standup-recordings` container exists with public blob access
- [ ] `/api/videos` endpoint returns list of videos
- [ ] Video gallery displays 6×5 grid
- [ ] Video cards show thumbnail and title
- [ ] Clicking video opens player in main panel
- [ ] Video plays with HTML5 controls
- [ ] Back button returns to gallery
- [ ] Message input box present (disabled, ready for future)
- [ ] Responsive design works on mobile/tablet
- [ ] No access keys stored in app configuration

---

## Future Enhancements

1. **Chat-to-Video Feature**
   - Enable message input box in video player view
   - Send video context + user message to LLM
   - Display conversation below video player
   - Store video-related conversations in PostgreSQL

2. **Video Upload**
   - Add "Upload Video" button in gallery
   - File upload form with validation
   - Upload to blob storage via backend
   - Update RBAC to Storage Blob Data Contributor

3. **Search & Filter**
   - Enable search input in decorative box
   - Filter videos by date range
   - Tag videos with categories

4. **Pagination**
   - Load more videos on scroll
   - Virtual scrolling for large datasets

5. **Video Metadata**
   - Store metadata in PostgreSQL (duration, tags, description)
   - Extract video duration and thumbnails

---

## Security Considerations

- **Anonymous Access**: Blob URLs are publicly accessible (anyone with link can view)
- **VNet Isolation**: Backend listing requires VNet access (Managed Identity)
- **RBAC**: Managed Identity has minimal permissions (read-only)
- **No Secrets**: No access keys stored in app configuration
- **SSO**: User already authenticated via Azure Easy Auth (no additional auth needed)

---

## File Changes Summary

| File | Type | Description |
|------|------|-------------|
| `deployment/simplified.bicep` | Modified | Add Storage Account, container, RBAC |
| `pyproject.toml` | Modified | Add azure-storage-blob, azure-identity |
| `flask_app.py` | Modified | Add `/api/videos` endpoint |
| `static/script.js` | Modified | Add gallery & player views, fetch logic |
| `static/styles.css` | Modified | Add gallery & player styling |
| `doc/VIDEO_RECORDING_PLAN.md` | New | This document |
