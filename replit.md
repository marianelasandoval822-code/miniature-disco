# BenitaFrame - Digital Photo Frame

A beautiful fullscreen photo frame application that displays your Dropbox photos with Google Calendar events overlay.

## Features

- **Dropbox Integration**: Automatically displays photos from your Dropbox folder
- **Google Calendar**: Shows upcoming calendar events with time-based notifications
- **Smart Notifications**: Event notifications appear 1 hour before events (only during daytime hours 7 AM - 10 PM)
- **Auto-rotating Slideshow**: Photos change every 30 seconds with smooth transitions
- **Real-time Clock**: Large, elegant clock display with current date
- **Responsive Design**: Optimized for fullscreen display

## Setup

1. Run the application
2. On first launch, connect your Dropbox account
3. Connect your Google Calendar account
4. The photo frame will start automatically

## Architecture

### Frontend
- React with TypeScript
- TanStack Query for data fetching
- Wouter for routing
- Shadcn/ui components

### Backend
- Express.js server
- Dropbox API integration via Replit connector
- Google Calendar API integration via Replit connector
- In-memory storage for settings

### Security Model

This application is designed for personal use on Replit:
- All API routes are protected by session middleware
- OAuth tokens are managed securely through Replit's connector system
- The application inherits Replit's authentication and environment isolation
- Not intended for public deployment without additional authentication

## API Routes

- `GET /api/settings` - Get user settings
- `PUT /api/settings` - Update settings (with Zod validation)
- `GET /api/dropbox/photos` - Fetch photos from Dropbox
- `GET /api/calendar/events` - Fetch upcoming calendar events

## Development

The application uses:
- Vite for frontend bundling
- Hot module replacement for development
- TypeScript for type safety
- Express sessions for state management
