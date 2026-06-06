# Dig In - Food Ready Notification App

A mobile application that notifies customers when their food order is ready using QR code scanning and real-time alerts.

## Overview

Dig In is a cross-platform mobile app (iOS & Android) that helps restaurants notify customers when their food is ready. Customers scan a QR code to register their order, and when restaurant staff marks the order as ready, the customer receives a sound beep and visual alert.

## Features

- **QR Code Scanning** - Customers scan a QR code to register their order
- **Real-Time Notifications** - Receive instant alerts when food is ready
- **Sound Beep** - Audible notification to get customer's attention
- **Visual Alert** - On-screen notification for easy visibility
- **Dismissible Alerts** - Customers can dismiss the notification when they pick up their food
- **Cross-Platform** - Works on both iOS and Android

## Tech Stack

- **Frontend:** React Native (JavaScript/TypeScript)
- **Backend:** Firebase Realtime Database
- **QR Code Scanning:** React Native QR code library
- **Notifications:** React Native notifications library

## Project Structure

```
dig-in/
├── src/
│   ├── screens/          # App screens
│   ├── components/       # Reusable components
│   ├── services/         # Firebase and API services
│   ├── utils/            # Utility functions
│   └── navigation/       # Navigation configuration
├── assets/               # Images, icons, fonts
├── App.js               # Main app component
├── package.json         # Dependencies
└── README.md            # This file
```

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Xcode (for iOS development)
- Android Studio (for Android development)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/liyafathimaq5-blip/dig-in.git
cd dig-in
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Configure Firebase:
   - Create a Firebase project
   - Add your Firebase configuration to the app
   - Enable Realtime Database

4. Start the development server:
```bash
npm start
```

5. Run on iOS or Android:
```bash
# iOS
npm run ios

# Android
npm run android
```

## Development Workflow

1. Create a new branch for each feature
2. Make changes and test locally
3. Create a pull request for review
4. Merge to main branch after testing

## Features Roadmap

- [ ] QR Code scanning functionality
- [ ] Firebase integration
- [ ] Customer order registration
- [ ] Real-time notification system
- [ ] Sound and visual alert implementation
- [ ] Alert dismissal functionality
- [ ] Staff dashboard (future)
- [ ] Order history tracking (future)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - feel free to use this project for learning and development.

## Contact

Created by liyafathimaq5-blip
