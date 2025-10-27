# Rideshare

Rideshare is a simple, functional ride-sharing application demo built using Firebase Realtime Database for live communication between riders and drivers.

It's a foundational project intended to showcase real-time location tracking, live ride matching, and a driver/rider workflow using basic web technologies (HTML, CSS, JavaScript) and Firebase as the backend.
## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/AsGuizar/Rideshare-App
cd rideshare-app
```

### 2. Firebase Configuration

1. Copy the example config file:
   ```bash
   cp firebase-config.example.js firebase-config.js
   ```

2. Edit `firebase-config.js` and add your Firebase credentials from the [Firebase Console](https://console.firebase.google.com)

3. **Never commit `firebase-config.js`** - it's already in `.gitignore`

### 3. Run the Application

Using Python:
```bash
python3 -m http.server 8000
```

Or using Node.js:
```bash
npx http-server
```

### 4. Access on Mobile Devices

1. Find your local IP address:
   - Mac/Linux: `ifconfig | grep "inet "`
   - Windows: `ipconfig`

2. On both phones, open:
   ```
   http://YOUR_IP_ADDRESS:8000/index.html
   ```

3. **Phone 1**: Stay in Rider mode
4. **Phone 2**: Switch to Driver mode

## Usage

### As a Rider:
1. Enter pickup location and destination
2. Click "Request Ride"
3. Wait for a driver to accept
4. Track driver's location in real-time

### As a Driver:
1. Enter your name
2. Click "Go Online"
3. See incoming ride requests
4. Accept a ride
5. Complete the trip when finished

## Features

- ✅ Real-time location tracking
- ✅ Live ride matching
- ✅ Driver/Rider communication via Firebase
- ✅ Simple, functional UI
- ✅ Works on mobile browsers

## Firebase Security Rules

For production, update your Firebase Realtime Database rules:

```json
{
  "rules": {
    "rides": {
      ".read": true,
      ".write": true
    },
    "drivers": {
      ".read": true,
      ".write": true
    }
  }
}
```

**Note**: These are permissive rules for demo purposes. Implement proper authentication for production.

## Project Structure

```
rideshare-app/
├── index.html              # Main application file
├── firebase-config.js      # Firebase credentials (gitignored)
├── firebase-config.example.js  # Template for config
├── .gitignore             # Git ignore rules
├── .env.example           # Environment variables template
└── README.md              # This file
```

## Security Note

⚠️ **Important**: The `firebase-config.js` file contains sensitive API keys and should NEVER be committed to version control. It's included in `.gitignore` to prevent accidental commits.

For collaborators: Copy `firebase-config.example.js` to `firebase-config.js` and add your credentials.

## License

MIT
