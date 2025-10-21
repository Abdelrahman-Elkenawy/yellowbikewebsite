# Yellow Bike Website

A React Native (Expo) project for Yellow Bike, configured for Web, iOS, and Android platforms.

## Getting Started

### Prerequisites
- Node.js v24.6.0
- npm v11.5.1

### Installation

Dependencies are already installed. If you need to reinstall:

```bash
npm install
```

### Running the Project

#### Web Development (Primary)
```bash
npm run web
```

This will start the development server at:
- http://localhost:8081 (Metro Bundler)
- http://localhost:19006 (Web app)

Your browser should automatically open to view the app.

#### iOS
```bash
npm run ios
```

#### Android
```bash
npm run android
```

#### All Platforms
```bash
npm start
```

Then press:
- `w` for web
- `i` for iOS simulator
- `a` for Android emulator

## Project Structure

```
yellowbikewebsite/
├── App.js              # Main app component
├── index.js            # Entry point
├── app.json            # Expo configuration
├── assets/             # Images and static files
├── package.json        # Dependencies and scripts
└── .env                # Environment variables
```

## Notes

- Expo telemetry is disabled by default to avoid permission issues
- Web platform is configured as the primary development target
- All standard Expo and React Native features are available

## Troubleshooting

If you encounter permission issues with Expo:
- The project is already configured with `EXPO_NO_TELEMETRY=1`
- All npm scripts include this flag
- If issues persist, clear npm cache: `npm cache clean --force`


