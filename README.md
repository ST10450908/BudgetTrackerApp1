# Budget Tracker App

A comprehensive Android budget tracking application designed to help users manage their finances effectively. Built with Kotlin and Java using Android Studio.

## Features

- Track income and expenses
- Categorize transactions
- View financial reports and insights
- Set and monitor budgets
- Generate expense summaries

## Demo

Watch the Budget Tracker App in action:

[![Watch on YouTube](https://img.youtube.com/vi/6JOKromkC5c/0.jpg)](https://youtu.be/6JOKromkC5c?si=5dLxIieRcR-rM-CM)

[Full Demo Video](https://youtu.be/6JOKromkC5c?si=5dLxIieRcR-rM-CM)

## Getting Started

### Prerequisites

- Android Studio (Latest version recommended)
- Android SDK 21+ (API level 21 and above)
- JDK 11 or higher
- Kotlin 1.5+
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/ST10450908/BudgetTrackerApp1.git
```

2. Open the project in Android Studio:
   - Launch Android Studio
   - Click "File" → "Open"
   - Navigate to the cloned repository folder
   - Click "OK"

3. Build the project:
   - Click "Build" → "Make Project" or press Ctrl+F9 (Windows/Linux) / Cmd+F9 (Mac)

4. Run the application:
   - Select a device or emulator
   - Click "Run" or press Shift+F10 (Windows/Linux) / Ctrl+R (Mac)

## Project Structure

```
BudgetTrackerApp1/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/              # Java source code
│   │   │   ├── kotlin/            # Kotlin source code
│   │   │   ├── res/               # Resources (layouts, drawables, values)
│   │   │   └── AndroidManifest.xml
│   │   ├── test/                  # Unit tests
│   │   └── androidTest/           # Android instrumented tests
│   └── build.gradle
├── gradle/                        # Gradle wrapper
├── build.gradle                   # Project-level build configuration
├── settings.gradle                # Gradle settings
├── .gitignore                     # Git ignore rules
└── README.md                      # This file
```

## Technologies Used

- **Language**: Kotlin & Java
- **IDE**: Android Studio
- **Build System**: Gradle
- **Minimum SDK**: Android 5.0 (API 21)
- **Target SDK**: Android 14+

## Building from Source

The project uses Gradle for dependency management and building. Key Gradle tasks:

```bash
# Build debug APK
./gradlew assembleDebug

# Build release APK
./gradlew assembleRelease

# Run unit tests
./gradlew test

# Run instrumented tests
./gradlew connectedAndroidTest
```

## Contributing

Feel free to submit issues and enhancement requests! Here's how to contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Author

ST10450908
