# CLAUDE.md - AI Assistant Guide for Listify

> Comprehensive guide for AI assistants working on the Listify codebase
> Last Updated: 2026-01-24

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture & Tech Stack](#architecture--tech-stack)
3. [Directory Structure](#directory-structure)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [Database Schema](#database-schema)
7. [API Structure](#api-structure)
8. [Authentication & Authorization](#authentication--authorization)
9. [Common Tasks](#common-tasks)
10. [Testing Guidelines](#testing-guidelines)
11. [Security Considerations](#security-considerations)
12. [Key File Locations](#key-file-locations)

---

## Project Overview

**Listify** is a full-stack music curation platform that integrates with the Spotify API to help users discover, organize, and manage music playlists.

### Core Features
- User authentication with JWT tokens
- Spotify music search and discovery
- Personal playlist creation and management
- Music curation with shopping cart functionality
- Data visualization (genre distribution, listening stats)
- Admin notice system
- User profile management

### Technology Stack
- **Backend**: Flask 3.0.0 (Python 3.11)
- **Frontend**: React 19.2.3 with TypeScript 5.8
- **Database**: MySQL 8.0
- **Build Tool**: Vite 6.2.0
- **Deployment**: Docker + Docker Compose
- **External APIs**: Spotify Web API (via spotipy)

---

## Architecture & Tech Stack

### Backend Architecture (MVC + Service Layer)

```
Request → Route → Controller → Service → Model → Database
                                  ↓
                            External APIs
                            (Spotify)
```

**Layer Responsibilities**:
- **Routes** (`/backend/routes`): Define endpoints, minimal logic
- **Controllers** (`/backend/controllers`): Validate requests, orchestrate services
- **Services** (`/backend/services`): Business logic, validations, external API calls
- **Models** (`/backend/model`): Database access layer (DAO pattern)
- **Middleware** (`/backend/middleware`): JWT authentication utilities

### Frontend Architecture

```
App.tsx (State Container)
   ↓
Pages (Views) → Components (UI) → Services (API) → Backend
   ↓
Hooks (useAuth)
```

**Key Patterns**:
- Functional components with React hooks
- Centralized state management in `App.tsx`
- Service layer for API communication
- TypeScript interfaces for type safety (`types.ts`)
- Token-based authentication stored in localStorage

---

## Directory Structure

### Backend (`/home/user/Listify/backend`)

```
backend/
├── app.py                    # Flask application entry point
├── db.py                     # Database connection pool (DBUtils)
├── requirements.txt          # Python dependencies
├── Dockerfile               # Backend container configuration
├── seed_music.py            # Spotify data seeding script
│
├── middleware/
│   └── auth_utils.py        # JWT auth helpers (require_auth, require_admin)
│
├── routes/                  # Flask blueprints
│   ├── auth.py              # /auth/register, /auth/login, /auth/verify
│   ├── user.py              # /users/:id/profile, DELETE /users/:id
│   ├── playlist.py          # CRUD /playlist, /playlist/:id
│   ├── music.py             # /music/search, /music/:id
│   ├── music_list.py        # /music-list (playlist-music association)
│   └── notice.py            # /notice (admin notices)
│
├── controllers/             # Request handlers
│   ├── auth.py              # Registration, login, token verification
│   ├── user.py              # Profile get/update/delete
│   ├── playlist.py          # Playlist CRUD logic
│   ├── music.py             # Music search/retrieval
│   └── notice.py            # Notice management
│
├── services/                # Business logic
│   ├── auth.py              # Password hashing, JWT generation
│   ├── user.py              # User validation, profile updates
│   ├── playlist.py          # Playlist business rules
│   ├── music.py             # Spotify API integration
│   └── notice.py            # Notice validation
│
└── model/                   # Database access
    ├── auth.py              # User creation, lookup by email
    ├── user.py              # User CRUD operations
    ├── playlist.py          # Playlist database queries
    ├── music.py             # Music table queries
    ├── music_list.py        # Junction table operations
    └── notice.py            # Notice CRUD
```

### Frontend (`/home/user/Listify/frontend`)

```
frontend/
├── App.tsx                  # Main application (1000+ lines, state container)
├── types.ts                 # TypeScript interfaces
├── constants.ts             # API_URL, Spotify credentials
├── index.tsx                # React entry point
├── Dockerfile               # Multi-stage build (Node → Nginx)
├── nginx.conf               # Reverse proxy configuration
│
├── pages/                   # Main views
│   ├── HomePage.tsx         # Popular tracks display
│   ├── SearchPage.tsx       # Spotify music search
│   ├── LibraryPage.tsx      # User playlists view
│   ├── ProfilePage.tsx      # User profile & stats
│   └── NoticesPage.tsx      # Admin notices
│
├── components/              # Reusable UI components
│   ├── Header.tsx           # Navigation header
│   ├── Sidebar.tsx          # Left navigation menu
│   ├── CartSidebar.tsx      # Shopping cart for music
│   ├── PlayerBar.tsx        # Music player controls
│   ├── PlaylistCard.tsx     # Playlist display card
│   ├── PlaylistDetail.tsx   # Playlist details view
│   ├── Charts.tsx           # Data visualizations
│   ├── Login.tsx            # Login form
│   ├── Register.tsx         # Registration form
│   └── *Modal.tsx           # Various modal dialogs
│
├── services/                # API communication
│   ├── api.ts               # Generic fetch wrapper with auth
│   ├── authService.ts       # Login, register, verify
│   ├── userService.ts       # Profile operations
│   ├── playlistService.ts   # Playlist CRUD
│   ├── musicService.ts      # Music search
│   └── noticeService.ts     # Notice fetching
│
└── hooks/
    └── useAuth.ts           # Authentication hook
```

---

## Development Workflows

### Local Development Setup

#### Backend
```bash
cd backend
pip install -r requirements.txt

# Configure environment
cp ../.env.example .env
# Edit .env with database credentials and Spotify API keys

# Run development server
FLASK_ENV=development python -m flask run --host=0.0.0.0 --port=5001

# Seed database with Spotify data
python seed_music.py
```

#### Frontend
```bash
cd frontend
npm install

# Run development server (http://localhost:3000)
npm run dev

# Build for production
npm run build
```

### Docker Development

```bash
# Start all services (frontend, backend, database)
docker-compose up

# Start specific service
docker-compose up backend

# Rebuild after code changes
docker-compose up --build

# View logs
docker-compose logs -f backend
```

### Environment Variables

Required `.env` file (see `.env.example`):
```env
# Database
DB_HOST=localhost          # or 'db' for Docker
DB_PORT=3306
DB_USER=listify_user
DB_PASSWORD=your_password
DB_DATABASE=listify

# Spotify API (get from https://developer.spotify.com/)
SPOTIFY_CLIENT_ID=your_client_id
SPOTIFY_CLIENT_SECRET=your_client_secret

# JWT Secret (generate random string)
JWT_SECRET_KEY=your_jwt_secret_key

# Frontend API URL
VITE_API_URL=http://localhost:5001  # or /api for Docker
```

---

## Code Conventions

### Backend Conventions

#### File Organization
- **One class/module per file** when possible
- **Routes**: Register blueprints in `app.py`, define endpoints in route files
- **Database**: Use connection pool from `db.py`, always use `DictCursor`
- **Error Handling**: Return `{success: False, message: "error"}` format

#### Naming Conventions
```python
# Variables and functions: snake_case
def get_user_profile(user_no):
    return user_data

# Classes: PascalCase
class DatabaseManager:
    pass

# Constants: UPPER_SNAKE_CASE
JWT_SECRET_KEY = os.getenv('JWT_SECRET_KEY')

# Database tables: snake_case
# Columns: snake_case with _no suffix for IDs (user_no, playlist_no)
```

#### Response Format
```python
# Success
return jsonify({
    'success': True,
    'message': 'Operation successful',
    'data': result
}), 200

# Error
return jsonify({
    'success': False,
    'message': 'Error description'
}), 400
```

#### Database Access Pattern
```python
# Always use try-finally for connections
conn = get_connection()
try:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM user WHERE user_no = %s", (user_no,))
    result = cursor.fetchone()
    return result
finally:
    conn.close()
```

### Frontend Conventions

#### File Organization
- **Components**: One component per file, PascalCase names
- **Services**: Grouped by domain (auth, user, playlist)
- **Types**: Centralized in `types.ts`
- **Constants**: Centralized in `constants.ts`

#### Naming Conventions
```typescript
// Components and Types: PascalCase
interface User {
  user_no: number;
  nickname: string;
}

const HomePage: React.FC = () => { ... };

// Functions and variables: camelCase
const handleLogin = async () => { ... };
const [isLoading, setIsLoading] = useState(false);

// Constants: UPPER_SNAKE_CASE
export const API_URL = 'http://localhost:5001';
```

#### API Service Pattern
```typescript
// All API calls go through services/api.ts
import { request } from './api';

export async function loginUser(email: string, password: string) {
  return request<LoginResponse>('POST', '/auth/login', { email, password });
}

// Authentication handled automatically via getToken()
```

#### State Management
```typescript
// Use useState for local state
const [user, setUser] = useState<User | null>(null);

// Lift state to App.tsx for global data
// Pass down via props or context
```

---

## Database Schema

### Tables Overview

| Table | Primary Key | Purpose |
|-------|------------|---------|
| `user` | user_no | User accounts |
| `role` | role_no | User roles (1=USER, 2=ADMIN) |
| `playlist` | playlist_no | User-created playlists |
| `music` | music_no | Spotify tracks (cached) |
| `music_list` | (playlist_no, music_no) | Playlist-music junction |
| `genre` | genre_no | Music genres |
| `notice` | notice_no | Admin notices |

### Key Relationships

```sql
user.role_no → role.role_no
playlist.user_no → user.user_no
music_list.playlist_no → playlist.playlist_no
music_list.music_no → music.music_no
music.genre_no → genre.genre_no
notice.user_no → user.user_no (author)
```

### Important Columns

**user table**:
- `email` (UNIQUE, VARCHAR(255))
- `password` (hashed with bcrypt)
- `nickname` (VARCHAR(30))
- `is_deleted` (TINYINT, default 0) - Soft delete flag
- `profile_url` (TEXT, nullable)
- `created_at`, `updated_at` (TIMESTAMP)

**music table**:
- `spotify_track_id` (VARCHAR(255), UNIQUE)
- `track_name`, `artist_name`, `album_name`
- `album_image_url` (TEXT)
- `duration_ms` (INT)
- `popularity` (INT, 0-100)
- `spotify_url` (TEXT, UNIQUE)
- `preview_url` (TEXT, nullable)

**playlist table**:
- `title` (VARCHAR(255))
- `content` (TEXT, description)
- `user_no` (FK to user)

### Schema Location
Full schema: `/home/user/Listify/backend/schema_output.txt`

---

## API Structure

### Base URL
- **Development**: `http://localhost:5001`
- **Docker**: `http://localhost:80/api` (proxied via Nginx)

### Authentication Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/auth/register` | POST | No | Create new user account |
| `/auth/login` | POST | No | Login and get JWT token |
| `/auth/verify` | GET | Yes | Verify JWT token validity |

**Registration Request**:
```json
{
  "email": "user@example.com",
  "password": "secure123!",
  "nickname": "MyNickname"
}
```

**Login Response**:
```json
{
  "success": true,
  "data": {
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
    "token_type": "Bearer",
    "user_no": 1,
    "nickname": "MyNickname"
  }
}
```

### User Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/users/<user_no>/profile` | GET | Self/Admin | Get user profile |
| `/users/<user_no>/profile` | PUT | Self/Admin | Update profile |
| `/users/<user_no>` | DELETE | Self/Admin | Delete account (soft delete) |

### Playlist Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/playlist` | GET | No | List all playlists |
| `/playlist` | POST | Yes | Create playlist |
| `/playlist/<id>` | GET | No | Get playlist details |
| `/playlist/<id>` | PUT | Owner | Update playlist |
| `/playlist/<id>` | DELETE | Owner | Delete playlist |

**Create Playlist Request**:
```json
{
  "title": "My Favorite Songs",
  "content": "A collection of my favorite K-pop tracks"
}
```

### Music Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/music/search` | GET | No | Search Spotify (query param) |
| `/music/<music_no>` | GET | No | Get music details |
| `/music-list` | POST | Yes | Add music to playlist |
| `/music-list` | DELETE | Yes | Remove music from playlist |

**Add to Playlist Request**:
```json
{
  "playlist_no": 1,
  "music_no": 42
}
```

### Notice Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/notice` | GET | No | List all notices |
| `/notice/<id>` | GET | No | Get notice details |
| `/notice` | POST | Admin | Create notice |
| `/notice/<id>` | PUT | Admin | Update notice |
| `/notice/<id>` | DELETE | Admin | Delete notice |

### Health Check

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Database connectivity check |
| `/test` | GET | Basic endpoint test |

---

## Authentication & Authorization

### JWT Token System

**Token Generation** (`backend/services/auth.py`):
```python
import jwt
from datetime import datetime, timedelta

def generate_token(user_no, role_no):
    payload = {
        'user_no': user_no,
        'role_no': role_no,
        'exp': datetime.utcnow() + timedelta(hours=24)
    }
    return jwt.encode(payload, JWT_SECRET_KEY, algorithm='HS256')
```

**Token Validation** (`backend/middleware/auth_utils.py`):
```python
def require_auth():
    """Returns (user_no, role_no, error_response)"""
    token = request.headers.get('Authorization', '').replace('Bearer ', '')
    try:
        payload = jwt.decode(token, JWT_SECRET_KEY, algorithms=['HS256'])
        return payload['user_no'], payload['role_no'], None
    except jwt.ExpiredSignatureError:
        return None, None, jsonify({'success': False, 'message': 'Token expired'})
    except jwt.InvalidTokenError:
        return None, None, jsonify({'success': False, 'message': 'Invalid token'})
```

### Authorization Levels

| Role | role_no | Permissions |
|------|---------|-------------|
| USER | 1 | Create playlists, manage own data |
| ADMIN | 2 | All USER permissions + notice management |

### Authorization Helpers

```python
# Require any authenticated user
user_no, role_no, error = require_auth()
if error:
    return error, 401

# Require admin role
user_no, role_no, error = require_admin()
if error:
    return error, 403

# Require self or admin (for profile access)
user_no, role_no, error = require_self_or_admin(target_user_no)
if error:
    return error, 403
```

### Frontend Token Storage

```typescript
// Store token after login
localStorage.setItem('access_token', token);

// Include in API requests
const token = localStorage.getItem('access_token');
headers['Authorization'] = `Bearer ${token}`;

// Clear on logout
localStorage.removeItem('access_token');
```

### Password Security

- **Hashing**: bcrypt with automatic salt generation
- **Validation**: 6-30 characters, must contain 2+ of (letters, digits, special chars)
- **Storage**: Never store plain text passwords

```python
import bcrypt

# Hash password
hashed = bcrypt.hashpw(password.encode('utf-8'), bcrypt.gensalt())

# Verify password
bcrypt.checkpw(password.encode('utf-8'), stored_hash.encode('utf-8'))
```

---

## Common Tasks

### Adding a New API Endpoint

1. **Create Model Function** (`backend/model/your_module.py`):
```python
def get_data_from_db(param):
    conn = get_connection()
    try:
        cursor = conn.cursor()
        cursor.execute("SELECT * FROM table WHERE column = %s", (param,))
        return cursor.fetchall()
    finally:
        conn.close()
```

2. **Create Service Function** (`backend/services/your_module.py`):
```python
from model.your_module import get_data_from_db

def process_data(param):
    # Business logic
    raw_data = get_data_from_db(param)
    # Transform/validate
    return processed_data
```

3. **Create Controller** (`backend/controllers/your_module.py`):
```python
from services.your_module import process_data

def handle_request():
    param = request.json.get('param')
    if not param:
        return jsonify({'success': False, 'message': 'Missing param'}), 400

    result = process_data(param)
    return jsonify({'success': True, 'data': result}), 200
```

4. **Create Route** (`backend/routes/your_module.py`):
```python
from flask import Blueprint
from controllers.your_module import handle_request

your_module_bp = Blueprint('your_module', __name__)

@your_module_bp.route('/your-endpoint', methods=['POST'])
def your_endpoint():
    return handle_request()
```

5. **Register Blueprint** (`backend/app.py`):
```python
from routes.your_module import your_module_bp
app.register_blueprint(your_module_bp)
```

6. **Create Frontend Service** (`frontend/services/yourService.ts`):
```typescript
import { request } from './api';

export async function fetchData(param: string) {
  return request<YourDataType>('POST', '/your-endpoint', { param });
}
```

7. **Use in Component**:
```typescript
import { fetchData } from '../services/yourService';

const data = await fetchData(param);
```

### Adding a New Frontend Page

1. **Create Page Component** (`frontend/pages/YourPage.tsx`):
```typescript
import React from 'react';

const YourPage: React.FC = () => {
  return (
    <div className="p-6">
      <h1>Your Page</h1>
    </div>
  );
};

export default YourPage;
```

2. **Import in App.tsx**:
```typescript
import YourPage from './pages/YourPage';
```

3. **Add to View State**:
```typescript
type View = 'home' | 'search' | 'library' | 'profile' | 'notices' | 'your-page';
const [view, setView] = useState<View>('home');
```

4. **Add Routing Logic**:
```typescript
{view === 'your-page' && <YourPage />}
```

5. **Add Navigation**:
```typescript
// In Sidebar.tsx or Header.tsx
<button onClick={() => setView('your-page')}>Your Page</button>
```

### Adding Database Migration

1. **Connect to Database**:
```bash
mysql -u listify_user -p listify
```

2. **Execute Migration**:
```sql
ALTER TABLE your_table ADD COLUMN new_column VARCHAR(255);
```

3. **Update Model** (`backend/model/your_module.py`):
```python
# Update SQL queries to include new column
cursor.execute("SELECT ..., new_column FROM your_table")
```

4. **Update TypeScript Types** (`frontend/types.ts`):
```typescript
interface YourType {
  // ...existing fields
  newColumn?: string;
}
```

### Seeding Spotify Data

```bash
cd backend
python seed_music.py
```

This script:
- Fetches tracks from Spotify for configured genres
- Checks for duplicates using `spotify_url`
- Inserts new tracks into `music` table
- Links tracks to genres

### Running Tests

**Backend**:
```bash
cd backend
python test.py
python test_api.py
python test_playlist.py
```

**Frontend**:
```bash
cd frontend
npm run dev  # Manual testing via browser
```

**API Testing**:
- Open `/home/user/Listify/backend/API_TEST_GUIDE.md` for detailed examples
- Use provided HTML test page at `/test_api.html`
- Use curl, Postman, or Thunder Client

---

## Testing Guidelines

### Backend Testing Approach

**Unit Tests** (`test.py`):
- Password validation rules
- Email format validation
- JWT token generation/verification
- Hash functions

**API Tests** (`test_api.py`, `test_playlist.py`):
- Authentication flow (register, login, verify)
- CRUD operations for all resources
- Authorization checks (self/admin access)
- Error handling

**Integration Tests**:
- Database connectivity
- Spotify API integration
- End-to-end workflows

### Frontend Testing Approach

**Manual Testing Checklist**:
- [ ] Registration with valid/invalid inputs
- [ ] Login/logout flow
- [ ] Token expiry handling
- [ ] Playlist creation/editing/deletion
- [ ] Music search via Spotify
- [ ] Adding/removing music from playlists
- [ ] Profile editing
- [ ] Admin notice management
- [ ] Responsive design on mobile/desktop

**API Integration Testing**:
- Check browser console for errors
- Verify network requests in DevTools
- Test error states (network failures, 401, 403)

### Test Data

**Test Users**:
```json
{
  "regular_user": {
    "email": "user@test.com",
    "password": "Test123!",
    "nickname": "TestUser"
  },
  "admin_user": {
    "email": "admin@test.com",
    "password": "Admin123!",
    "nickname": "AdminUser",
    "role_no": 2
  }
}
```

**Sample Music** (from Spotify):
- Run `seed_music.py` to populate test data
- Genres: K-pop, Pop, Hip hop, R&B, Rock, Jazz, Electronic, Classical

---

## Security Considerations

### Current Security Measures

✅ **Implemented**:
- Password hashing with bcrypt (salt + hash)
- JWT token authentication with expiry (24 hours)
- CORS configuration for frontend origins
- Input validation (email, password strength, nickname length)
- Parameterized SQL queries (prevents SQL injection)
- Soft delete for user accounts (`is_deleted` flag)
- Authorization checks (self/admin access)

### Security Best Practices

⚠️ **Recommendations for Production**:

1. **Environment Variables**:
   - Move Spotify credentials from `frontend/constants.ts` to `.env`
   - Use different secrets for dev/staging/production
   - Never commit `.env` files

2. **HTTPS/SSL**:
   - Enable HTTPS in production (Let's Encrypt + Nginx)
   - Set `secure` flag on cookies
   - Update CORS to only allow HTTPS origins

3. **Rate Limiting**:
   ```python
   # Add to backend
   from flask_limiter import Limiter

   limiter = Limiter(app, key_func=get_remote_address)

   @app.route('/auth/login', methods=['POST'])
   @limiter.limit("5 per minute")
   def login():
       ...
   ```

4. **Refresh Tokens**:
   - Implement refresh token mechanism
   - Short-lived access tokens (15 min)
   - Long-lived refresh tokens (7 days)

5. **Input Sanitization**:
   ```python
   # Add HTML escaping for user-generated content
   from markupsafe import escape

   title = escape(request.json.get('title'))
   ```

6. **Database Security**:
   - Use least-privilege database user
   - Enable SSL for database connections
   - Regular backups

7. **Monitoring & Logging**:
   ```python
   # Add request logging
   import logging

   @app.before_request
   def log_request():
       logging.info(f"{request.method} {request.path} - {request.remote_addr}")
   ```

8. **Security Headers**:
   ```python
   @app.after_request
   def set_security_headers(response):
       response.headers['X-Content-Type-Options'] = 'nosniff'
       response.headers['X-Frame-Options'] = 'DENY'
       response.headers['X-XSS-Protection'] = '1; mode=block'
       return response
   ```

### Vulnerability Checklist

When modifying code, check for:
- [ ] SQL Injection (use parameterized queries)
- [ ] XSS (escape user input in frontend)
- [ ] CSRF (implement CSRF tokens for state-changing operations)
- [ ] Authentication bypass (verify JWT on protected routes)
- [ ] Authorization bypass (check user_no/role_no)
- [ ] Sensitive data exposure (don't log passwords/tokens)
- [ ] Insecure dependencies (run `npm audit`, `pip check`)

---

## Key File Locations

### Critical Configuration Files

| File | Path | Purpose |
|------|------|---------|
| Backend Entry | `/home/user/Listify/backend/app.py` | Flask app initialization |
| Frontend Entry | `/home/user/Listify/frontend/App.tsx` | React app root |
| Database Config | `/home/user/Listify/backend/db.py` | Connection pool setup |
| API Constants | `/home/user/Listify/frontend/constants.ts` | API URL, Spotify config |
| Type Definitions | `/home/user/Listify/frontend/types.ts` | TypeScript interfaces |
| Docker Compose | `/home/user/Listify/docker-compose.yml` | Service orchestration |
| Nginx Config | `/home/user/Listify/frontend/nginx.conf` | Reverse proxy rules |
| Environment Template | `/home/user/Listify/.env.example` | Required env vars |

### Documentation Files

| File | Path | Purpose |
|------|------|---------|
| API Test Guide | `/home/user/Listify/backend/API_TEST_GUIDE.md` | API testing examples |
| Docker Guide | `/home/user/Listify/DOCKER_DEPLOYMENT.md` | Deployment instructions |
| Database Schema | `/home/user/Listify/backend/schema_output.txt` | Full schema dump |
| README | `/home/user/Listify/README.md` | Project overview |
| This Guide | `/home/user/Listify/CLAUDE.md` | AI assistant guide |

### Main Directories

| Directory | Absolute Path | Contents |
|-----------|--------------|----------|
| Backend Root | `/home/user/Listify/backend` | Flask application |
| Frontend Root | `/home/user/Listify/frontend` | React application |
| Routes | `/home/user/Listify/backend/routes` | API endpoint definitions |
| Controllers | `/home/user/Listify/backend/controllers` | Request handlers |
| Services | `/home/user/Listify/backend/services` | Business logic |
| Models | `/home/user/Listify/backend/model` | Database access |
| Middleware | `/home/user/Listify/backend/middleware` | Auth utilities |
| Pages | `/home/user/Listify/frontend/pages` | Main views |
| Components | `/home/user/Listify/frontend/components` | UI components |
| Frontend Services | `/home/user/Listify/frontend/services` | API clients |
| Hooks | `/home/user/Listify/frontend/hooks` | Custom React hooks |

---

## Quick Reference

### Development Commands

```bash
# Backend
cd backend && python -m flask run --host=0.0.0.0 --port=5001

# Frontend
cd frontend && npm run dev

# Docker (all services)
docker-compose up

# Docker (rebuild)
docker-compose up --build

# Database seed
cd backend && python seed_music.py

# Tests
cd backend && python test.py
```

### Common Patterns

**Backend API Response**:
```python
return jsonify({'success': True, 'data': result}), 200
return jsonify({'success': False, 'message': 'Error'}), 400
```

**Frontend API Call**:
```typescript
const response = await request<DataType>('POST', '/endpoint', { data });
if (response.success) {
  // Handle success
}
```

**Database Query**:
```python
conn = get_connection()
try:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM table WHERE id = %s", (id,))
    return cursor.fetchone()
finally:
    conn.close()
```

**JWT Authentication**:
```python
# Backend
user_no, role_no, error = require_auth()
if error:
    return error, 401
```

```typescript
// Frontend
const token = localStorage.getItem('access_token');
headers['Authorization'] = `Bearer ${token}`;
```

### Port Reference

| Service | Port | URL |
|---------|------|-----|
| Frontend (dev) | 3000 | http://localhost:3000 |
| Frontend (Docker) | 80 | http://localhost:80 |
| Backend | 5001 | http://localhost:5001 |
| MySQL | 3306 | localhost:3306 (internal) |
| MySQL (Docker) | 3307 | localhost:3307 (external) |

---

## Additional Resources

- **Spotify API Documentation**: https://developer.spotify.com/documentation/web-api
- **Flask Documentation**: https://flask.palletsprojects.com/
- **React 19 Documentation**: https://react.dev/
- **TypeScript Handbook**: https://www.typescriptlang.org/docs/
- **MySQL 8.0 Reference**: https://dev.mysql.com/doc/refman/8.0/en/
- **Docker Compose**: https://docs.docker.com/compose/

---

## Change Log

| Date | Version | Changes |
|------|---------|---------|
| 2026-01-24 | 1.0 | Initial comprehensive guide created |

---

## Notes for AI Assistants

### General Guidelines
1. **Read before modifying**: Always read existing code before making changes
2. **Follow conventions**: Match existing code style and patterns
3. **Layer separation**: Keep MVC boundaries clear (don't put business logic in routes)
4. **Type safety**: Maintain TypeScript types when modifying frontend
5. **Security first**: Never skip authentication/authorization checks
6. **Test changes**: Verify endpoints with curl or browser before committing
7. **Documentation**: Update API_TEST_GUIDE.md when adding endpoints

### When Adding Features
1. Start with database schema (if needed)
2. Create model layer (database access)
3. Create service layer (business logic)
4. Create controller (request handling)
5. Create route (endpoint definition)
6. Register blueprint in app.py
7. Create frontend service
8. Create/update UI components
9. Test end-to-end flow

### When Debugging
1. Check Flask logs for backend errors
2. Check browser console for frontend errors
3. Verify JWT token in localStorage
4. Test API endpoints with curl
5. Check database state directly
6. Verify environment variables
7. Check CORS configuration if cross-origin issues

### Git Workflow
- Branch: `claude/claude-md-mksbkkah1n235pp5-fZEEP`
- Commit messages: Clear, descriptive (e.g., "feat: Add user profile editing")
- Push when feature complete: `git push -u origin <branch-name>`
- Never push to main without PR

---

**End of Guide** - This document is maintained for AI assistants working on Listify. Keep it updated as the codebase evolves.
