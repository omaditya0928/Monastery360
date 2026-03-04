# Monastery360

A platform showcasing the monasteries and festivals of Sikkim with interactive maps, virtual tours, and volunteer opportunities.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React.js, Vite, Leaflet.js, Three.js |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose ODM) |
| Auth | Firebase Authentication |
| Storage | Google Cloud Storage |
| Media | IIIF Image API, FFmpeg |
| PWA | vite-plugin-pwa, Workbox |

## Project Structure

```
Monastery360/
├── Backend/
│   ├── models/          # Mongoose schemas
│   ├── utils/           # GCS, IIIF, FFmpeg utilities
│   ├── seeds/           # One-time data migration script
│   ├── index.js         # Express server + API routes
│   └── .env.example     # Environment variable template
├── Frontend/
│   ├── src/
│   │   ├── Pages/       # Route pages (Home, Monasteries, Festivals, etc.)
│   │   └── component/   # Reusable components (Header, Footer, Map, etc.)
│   ├── public/assets/   # Static images and media
│   ├── vite.config.js   # Vite + PWA configuration
│   └── index.html       # Entry HTML with PWA meta tags
└── README.md
```

## Setup

### Prerequisites
- Node.js 18+
- MongoDB Atlas account (or local MongoDB)

### Backend

```bash
cd Backend
cp .env      
npm install
npm run seed              
npm start                 
```

### Frontend

```bash
cd Frontend
npm install
npm run dev                
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/monasteries` | All monasteries |
| GET | `/api/monasteries/:name` | Single monastery by name |
| GET | `/api/festivals` | All festivals |
| GET | `/api/festivals/:name` | Single festival by name |
| GET | `/api/places?monasteryId=` | Nearby places for a monastery |
| GET | `/api/volunteer` | Volunteer opportunities |
| GET | `/api/events?month=&year=` | Calendar events |
| GET | `/api/media?type=&monasteryId=` | Media assets |
| POST | `/chat` | Chatbot |

## Features

- Interactive Leaflet.js maps with monastery markers
- Search and filter on Monasteries, Festivals, and Volunteer pages
- Responsive design with Karla font family
- PWA support with offline caching
- MongoDB text indexes for fast search
- IIIF-ready image delivery pipeline
- FFmpeg video processing utilities
- Google Cloud Storage integration

## Environment Variables

| Variable | Description |
|----------|-------------|
| `MONGO_URI` | MongoDB connection string |
| `PORT` | Server port (default 5000) |
| `GCS_PROJECT_ID` | Google Cloud project ID |
| `GCS_BUCKET_NAME` | GCS bucket name |
| `GCS_KEY_FILE` | Path to GCS service account JSON |
| `IIIF_BASE_URL` | IIIF image server base URL |
| `OPENAI_API_KEY` | OpenAI API key for chatbot |
