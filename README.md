# Watch Together 🎬

A realtime video streaming platform that allows users to create private/public rooms, schedule movie sessions, and watch movies together with synchronized playback.  
The system also supports realtime voice/video communication and online group chat to simulate a cinema-like social experience remotely.

---

# Project Overview

## Objective

Build a scalable full-stack web application where multiple users can:

- Watch movies simultaneously in synchronized playback
- Communicate through realtime chat and video call
- Create private/public watch rooms
- Manage room permissions and participants
- Schedule future movie sessions

This project focuses on:

- Realtime communication
- Distributed synchronization
- WebSocket architecture
- Media streaming coordination
- Permission & session management
- Containerized deployment

---

# Technologies

## Frontend

- React + TypeScript
- TailwindCSS

## Backend

- FastAPI
- WebSocket
- Redis Pub/Sub
- JWT Authentication
- SQLAlchemy
- PostgreSQL

## Infrastructure / DevOps

- Docker & Docker Compose
- Nginx Reverse Proxy
- Redis Cache

---

# Core Features

# 1. Authentication System

## Features

- User Registration
- User Login
- JWT Authentication
- Refresh Token
- Password Hashing
- Email Validation (optional)
- OAuth Login (Google/GitHub - optional)

## User Profile

Users can:

- Upload avatar
- Change username/password
- View watch history
- View joined rooms
- Manage favorite movies

---

# 2. Movie Management

## Features

- Browse movie catalog
- Search movie by:
  - Title
  - Genre
  - Release year
- Movie detail page
- Trending / Recommended movies
- Pagination & filtering

## Movie Metadata

Each movie contains:

- Title
- Description
- Thumbnail
- Duration
- Genres
- Rating
- Streaming URL
- Subtitle support

---

# 3. Watch Room System

## Room Creation

Users can create watch rooms with configurable settings:

| Setting         | Description                  |
| --------------- | ---------------------------- |
| Room Name       | Custom room title            |
| Room Type       | Public / Private             |
| Room Capacity   | Maximum participants         |
| Password        | Optional password protection |
| Scheduled Time  | Future watch session         |
| Movie Selection | Selected movie               |
| Voice Chat      | Enable/Disable               |
| Video Call      | Enable/Disable               |

---

## Room Lifecycle

### Room States

- Waiting
- Scheduled
- Live
- Ended

### Room Actions

Room owner can:

- Start movie
- Pause/Resume movie
- Seek timeline
- Kick members
- Transfer ownership
- End room session
- Lock/unlock room

---

# 4. Synchronized Video Playback

## Core Realtime Logic

All users inside a room will watch the same movie state:

- Current playback time
- Pause/Play status
- Seeking position
- Playback synchronization

## Synchronization Events

Example events:

```json
{
  "event": "VIDEO_PAUSE",
  "timestamp": 1520,
  "room_id": "room_01"
}
```

## Challenges

- Handle latency differences
- Resync delayed clients
- Prevent playback drift
- Handle reconnect synchronization

---

# 5. Realtime Chat System

## Features

- Group chat inside room
- Typing indicator
- Emoji support
- Message timestamp
- User online/offline status
- Message persistence

## Realtime Technology

- WebSocket
- Redis Pub/Sub

---

# 6. WebRTC Voice / Video Call

## Features

- Voice call inside room
- Group video call
- Screen sharing (optional)
- Mute/unmute microphone
- Toggle camera
- Peer connection management

## Technical Challenges

- NAT traversal
- STUN/TURN configuration
- Media stream optimization

---

# 7. Permission System

## Roles

| Role       | Permissions         |
| ---------- | ------------------- |
| Guest      | View public rooms   |
| Member     | Join/watch/chat     |
| Room Owner | Full room control   |
| Admin      | Platform management |

## Permission Examples

- Only owner can control playback
- Only owner/admin can kick users
- Private room requires password
- Capacity limit validation

---

# 8. Scheduling System

## Features

- Schedule future watch sessions
- Countdown before start
- Reminder notifications
- Auto room activation

## Optional Enhancements

- Email reminder
- Push notification
- Calendar integration

---

# 9. Notification System

## Realtime Notifications

- User joined room
- User left room
- Room started
- Room ended
- Kick notification
- Schedule reminder

---

# 10. Admin Dashboard (Optional)

## Features

- Manage users
- Ban users
- Manage movies
- Monitor active rooms
- View analytics
- System health monitoring

---

# Realtime Architecture

## Communication Flow

```text
Client
   ↓
WebSocket Gateway
   ↓
Redis Pub/Sub
   ↓
Room Event Broadcasting
```

## Important Events

- USER_JOIN
- USER_LEAVE
- VIDEO_PLAY
- VIDEO_PAUSE
- VIDEO_SEEK
- CHAT_MESSAGE
- ROOM_TERMINATED

---

# Database Design (Basic)

## Users Table

```text
id
username
email
password_hash
avatar_url
created_at
```

## Rooms Table

```text
id
owner_id
movie_id
room_name
room_type
capacity
password_hash
scheduled_time
status
created_at
```

## Messages Table

```text
id
room_id
sender_id
message
created_at
```

---

# API Design Example

## REST APIs

### Authentication

```http
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
```

### Rooms

```http
GET    /api/rooms
POST   /api/rooms
GET    /api/rooms/{id}
POST   /api/rooms/{id}/join
DELETE /api/rooms/{id}
```

---

# WebSocket Events

## Client → Server

```json
{
  "event": "VIDEO_SEEK",
  "timestamp": 523
}
```

## Server → Clients

```json
{
  "event": "SYNC_VIDEO",
  "timestamp": 523,
  "paused": false
}
```

---

# Docker Architecture

## Services

```yaml
services:
  frontend:
  backend:
  redis:
  postgres:
  nginx:
```

---

# Security Considerations

- JWT authentication
- Password hashing (bcrypt)
- Rate limiting
- WebSocket authentication
- CORS protection
- Room access validation
- Input sanitization

---

# Scalability Considerations

## Future Improvements

- Microservice architecture
- Kubernetes deployment
- CDN for video delivery
- Distributed WebSocket gateway
- Horizontal scaling with Redis adapter

---

# Possible Advanced Features

## AI Features

- AI movie recommendation
- Smart subtitle translation
- Watch sentiment analysis

## Social Features

- Friend system
- Watch party invitations
- Reaction system
- Shared playlist

## Premium Features

- Recording session highlights
- Cloud watch history
- Multi-language subtitles

---

# Technical Challenges

## Main Challenges

1. Realtime synchronization
2. WebRTC scalability
3. Handling disconnect/reconnect
4. Latency compensation
5. State consistency
6. Distributed event broadcasting

---

# Learning Outcomes

This project helps improve skills in:

- Full-stack development
- Realtime systems
- WebSocket architecture
- WebRTC communication
- Distributed systems
- Docker orchestration
- Authentication & authorization
- System scalability design

---

# Suggested Folder Structure

```text
watch-together/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── Dockerfile
│
├── backend/
│   ├── app/
│   ├── websocket/
│   ├── services/
│   ├── models/
│   └── Dockerfile
│
├── nginx/
│
├── docker-compose.yml
│
└── README.md
```

---

# Future Roadmap

## Phase 1

- Authentication
- Room management
- Basic synchronized playback

## Phase 2

- Realtime chat
- WebRTC voice/video

## Phase 3

- Scheduling system
- Notification system
- Admin dashboard

## Phase 4

- Scalability optimization
- Cloud deployment
- AI/social features

---

# Template API urls
