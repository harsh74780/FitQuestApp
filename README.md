# FitQuest

FitQuest is a gamified fitness tracking Android application that helps users maintain a healthy lifestyle by tracking their daily activities including steps, water intake, and sleep patterns. The app incorporates RPG-style elements with levels, experience points, and coins to motivate users to achieve their fitness goals.

## Features

### Core Tracking Features
- **Step Counter**: Real-time step tracking using device sensors with daily goal setting
- **Water Intake Tracker**: Monitor and log daily water consumption with customizable goals
- **Sleep Tracker**: Record and track sleep duration with visual analytics

### Gamification Elements
- **Level System**: Progress through levels by completing daily fitness goals
- **Experience Points (XP)**: Earn XP by achieving step goals, drinking water, and maintaining sleep schedule
- **Health Points**: RPG-style health bar representing overall fitness status
- **Coins**: Earn in-game currency for completing challenges
- **Shop**: Purchase items and rewards using earned coins

### Data Visualization
- Interactive charts and graphs showing weekly/daily progress
- Progress bars and circular indicators for goal tracking
- Historical data analysis for steps, water intake, and sleep

### User Management
- User authentication and registration
- Personalized user profiles
- Secure data storage with Firebase

## Screenshots

The app features:
- A modern Material Design interface
- Dashboard with quick access to all tracking features
- Navigation drawer for easy app navigation
- Real-time progress indicators
- Interactive charts for data visualization

## Technical Details

### Built With
- **Language**: Kotlin
- **Minimum SDK**: API 28 (Android 9.0)
- **Target SDK**: API 33 (Android 13)
- **Compile SDK**: API 34

### Architecture
- **Package**: `ca.unb.mobiledev.fitquest`
- **Activities**:
  - `LoginActivity` - User authentication
  - `SignupActivity` - New user registration
  - `MainActivity` - Main dashboard and step tracking
  - `StepCounterActivity` - Detailed step analytics
  - `WaterIntake` - Water consumption tracking
  - `RecordSleepActivity` - Sleep tracking and recording
  - `ShopActivity` - In-app shop for rewards

### Key Dependencies
- **AndroidX Core KTX** (1.9.0)
- **Material Components** (1.10.0) - Modern UI design
- **Firebase**:
  - Firebase Database (20.3.0)
  - Firebase Firestore (24.9.1)
- **MPAndroidChart** (3.1.0) - Data visualization
- **CircularProgressBar** (3.1.0) - Visual progress indicators
- **TimeRangePicker** (1.0.0) - Time selection for sleep tracking

### Permissions
- `ACTIVITY_RECOGNITION` - Required for step counting functionality

## Installation

### Prerequisites
- Android Studio (Arctic Fox or later)
- JDK 8 or higher
- Android device or emulator running Android 9.0 (API 28) or higher
- Firebase account for backend services

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/harsh74780/FitQuestApp.git
   cd FitQuestApp
   ```

2. **Configure Firebase**
   - Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Add an Android app to your Firebase project
   - Download the `google-services.json` file
   - Place it in the `app/` directory
   - Enable Firestore Database in your Firebase project

3. **Open in Android Studio**
   - Open Android Studio
   - Select "Open an existing project"
   - Navigate to the cloned repository
   - Wait for Gradle sync to complete

4. **Build and Run**
   - Connect an Android device or start an emulator
   - Click the "Run" button or press Shift+F10
   - The app will be installed and launched on your device

## Project Structure

```
FitQuestApp/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/ca/unb/mobiledev/fitquest/
│   │   │   │   ├── LoginActivity.kt
│   │   │   │   ├── SignupActivity.kt
│   │   │   │   ├── MainActivity.kt
│   │   │   │   ├── StepCounterActivity.kt
│   │   │   │   ├── WaterIntake.kt
│   │   │   │   ├── RecordSleepActivity.kt
│   │   │   │   └── ShopActivity.kt
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   ├── drawable/
│   │   │   │   └── values/
│   │   │   └── AndroidManifest.xml
│   │   ├── androidTest/
│   │   └── test/
│   ├── build.gradle.kts
│   └── google-services.json
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## How to Use

### First Time Setup
1. Launch the app and create a new account
2. Log in with your credentials
3. Grant permission for activity recognition when prompted

### Daily Usage
1. **Tracking Steps**: Steps are automatically tracked in the background. View your progress on the main dashboard or tap the step card for detailed analytics.
2. **Logging Water**: Tap the water card and use the +/- buttons to log glasses of water consumed.
3. **Recording Sleep**: Tap the sleep card to record your sleep duration and quality.
4. **Earning Rewards**: Complete daily goals to earn XP and coins. Level up to unlock new features!
5. **Shopping**: Visit the shop to spend your earned coins on rewards and power-ups.

### Setting Goals
- Customize your daily step goal in the step counter screen
- Set water intake targets in the water tracking section
- Configure sleep goals in the sleep tracker

## Development

### Building for Release
```bash
./gradlew assembleRelease
```

### Running Tests
```bash
./gradlew test
./gradlew connectedAndroidTest
```

## Data Privacy

FitQuest stores user data securely using Firebase Firestore. All health and fitness data is associated with your user account and is not shared with third parties. The app requires activity recognition permission solely for step counting functionality.

## Contributing

Contributions are welcome! If you'd like to contribute:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Future Enhancements

Potential features for future releases:
- Calorie tracking
- Workout routines and exercises
- Social features and friend challenges
- Nutrition logging
- Integration with wearable devices
- More detailed analytics and insights
- Achievement badges and milestones

## License

This project is part of a mobile development course at the University of New Brunswick (UNB).

## Acknowledgments

- University of New Brunswick - Mobile Development Course
- Firebase for backend infrastructure
- MPAndroidChart for chart visualization
- Material Design for UI components

## Contact

For questions or feedback, please open an issue on the GitHub repository.

---

**Note**: This app is designed for educational purposes and should not replace professional medical advice for health and fitness management.
