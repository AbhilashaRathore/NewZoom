# Apna Video Call - Fixed Project

## Issues Fixed
1. Login / Signup / Register now work (environment pointed to localhost)
2. Video toggle (on/off) properly enables/disables camera track
3. Audio toggle properly enables/disables mic track
4. End call stops all media tracks and peer connections
5. Chat messages are cleared when joining a new meeting (no previous chats leak)
6. Auth form states initialized correctly + better error handling
7. Infinite permission request loop fixed
8. History page null-safety improved
9. Image assets renamed so they load correctly

## Prerequisites
- Node.js 18+ 
- MongoDB Atlas connection (already in code) OR local MongoDB

## Run Commands

### 1. Backend
```bash
cd backend
npm install
npm run dev
```
Backend runs on http://localhost:8000

### 2. Frontend (new terminal)
```bash
cd frontend
npm install
npm start
```
Frontend runs on http://localhost:3000

## Usage
1. Open http://localhost:3000
2. Click Register / Login
3. Create account → Login
4. Enter a meeting code and Join
5. Allow camera/mic permissions
6. Toggle video/audio, chat, end call

## Notes
- Token is stored in localStorage
- Each user only sees their own meeting history
- Chat is real-time per room and resets when you join a new meeting
- For production set `IS_PROD = true` in `frontend/src/environment.js`
