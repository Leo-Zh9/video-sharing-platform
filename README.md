# Video Sharing Platform

**Reactflix** is a full-stack video sharing platform combining YouTube-style features with a Netflix-inspired interface. Users can upload and stream videos, subscribe to channels, organize playlists, and interact through comments and likes. The Express API stores application data in MongoDB and video files in AWS S3.

## Features

- User authentication and authorization
- Video upload and streaming
- Video search and discovery
- Playlists management
- Comments and likes
- User subscriptions
- Password reset functionality
- Responsive Netflix-inspired interface

## Tech Stack

### Frontend
- React 18
- Vite
- React Router
- Tailwind CSS
- Axios
- Swiper

### Backend
- Node.js
- Express
- MongoDB with Mongoose
- JWT authentication
- AWS S3 for video storage
- FFmpeg for video processing
- Multer for file uploads

## Installation

Clone the repository and install root, client, and server dependencies:

```bash
git clone https://github.com/Leo-Zh9/video-sharing-platform.git
cd video-sharing-platform
npm install
npm run install:all
```

Then, to reinstall either application separately:

```bash
npm run install:client
npm run install:server
```

## Configuration

Create `.env` files in both `client` and `server` directories with the required environment variables:

### Server (.env)
- MongoDB connection string
- JWT secret
- AWS credentials (S3 bucket, access key, secret key)
- Email service credentials

### Client (.env)
- API base URL

## Running the Application

Start both client and server concurrently from the repository root:

```bash
npm run dev
```

Or run separately:

```bash
npm run dev:client  # Frontend only
npm run dev:server  # Backend only
```

The frontend runs on http://localhost:5173 and the API on http://localhost:5000.

## Project Structure

```
video-sharing-platform/
├── client/              # React frontend
│   ├── src/
│   │   ├── components/  # Reusable components
│   │   ├── pages/       # Page components
│   │   ├── services/    # API services
│   │   ├── hooks/       # Custom hooks
│   │   └── utils/       # Utility functions
│   └── ...
├── server/              # Express backend
│   ├── src/
│   │   ├── models/      # MongoDB models
│   │   ├── routes/      # API routes
│   │   ├── middleware/  # Custom middleware
│   │   ├── services/    # Business logic
│   │   └── config/      # Configuration files
│   └── ...
└── package.json         # Root package file
```

## License

ISC

