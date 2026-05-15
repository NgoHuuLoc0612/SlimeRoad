# SlimeRoad

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Running the Game](#running-the-game)
- [Building the Game](#building-the-game)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Troubleshooting](#troubleshooting)
- [Screenshots](#screenshots)
- [Credits](#credits)
- [License](#license)
- [Contact](#contact)

## Overview
SlimeRoad is an exciting Unity-based mobile game where players control adorable slimes navigating through challenging road adventures. The game combines fast-paced gameplay with vibrant visuals and integrated monetization features. This repository contains the complete Unity project source code, assets, scripts, and build configurations for cross-platform deployment on iOS and Android devices.

The project is built using Unity's powerful game engine, leveraging C# scripting for game logic, and includes integrations with popular ad networks for revenue generation.

## Features
- **Engaging Gameplay**: Control slimes through dynamic road environments with obstacles and power-ups.
- **Mobile-Optimized Controls**: Touch-based controls designed for seamless mobile experience.
- **Ad Integration**: Built-in support for Audience Network and Google Mobile Ads for monetization.
- **Cross-Platform Support**: Native builds for both iOS and Android platforms.
- **Custom Assets**: Includes custom animations, materials, meshes, and audio effects.
- **Modular Architecture**: Well-organized scripts and prefabs for easy customization and expansion.
- **Performance Optimized**: Designed for smooth performance on mobile devices.

## Prerequisites
Before setting up the project, ensure you have the following installed:

- **Unity Hub**: Version 3.0 or later (download from [unity.com](https://unity.com/download))
- **Unity Editor**: Version 2021.3 LTS or later (install via Unity Hub)
- **Git**: For cloning the repository (download from [git-scm.com](https://git-scm.com/))
- **For iOS Development**:
  - macOS with Xcode 13 or later
  - iOS SDK (included with Xcode)
  - Apple Developer Account (for device testing and App Store deployment)
- **For Android Development**:
  - Android Studio (for SDK management)
  - Android SDK API Level 21 or higher
  - JDK 8 or later
- **Additional Tools**:
  - Visual Studio or Visual Studio Code (for C# scripting)
  - Git LFS (if large assets are used)

## Installation
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/NgoHuuLoc0612/SlimeRoad.git
   cd SlimeRoad/slimeroad
   ```

2. **Open in Unity Hub**:
   - Launch Unity Hub
   - Click "Add" and select the cloned project folder
   - Ensure you're using Unity 2021.3 LTS or compatible version

3. **Install Dependencies**:
   - Unity will automatically resolve packages from `Packages/manifest.json`
   - For ad networks, ensure you have configured API keys in the respective SDK settings

4. **Configure Project Settings**:
   - Open `ProjectSettings/ProjectSettings.asset` to review build settings
   - Set up player settings for iOS/Android as needed

## Project Structure
```
slimeroad/
├── Assets/
│   ├── Scripts/          # C# game logic and behaviors
│   ├── Scenes/           # Unity scene files
│   ├── Prefab/           # Reusable game objects
│   ├── Materials/        # Material assets
│   ├── Images/           # Sprite and texture assets
│   ├── Sounds/           # Audio files
│   ├── AnimationClip/    # Animation assets
│   ├── AnimatorController/ # Animation controllers
│   ├── Resources/        # Runtime-loaded assets
│   ├── Plugins/          # Third-party plugins and SDKs
│   └── Settings.StyleCop # Code style settings
├── IOS Build/            # Pre-configured iOS build files
│   ├── Unity-iPhone.xcodeproj/
│   ├── Podfile
│   └── build/
├── Library/              # Unity-generated library files (auto-generated)
├── Packages/             # Unity package dependencies
├── ProjectSettings/      # Unity project configuration
├── obj/                  # Build artifacts
└── Temp/                 # Temporary files
```

## Running the Game
### In Unity Editor
1. Open the project in Unity Editor
2. Navigate to `Assets/Scenes/` and open the main scene
3. Click the Play button in the Unity Editor toolbar
4. Test gameplay mechanics and controls

### On Device (Development Build)
1. Connect your mobile device
2. In Unity, go to `File > Build Settings`
3. Select your target platform (iOS/Android)
4. Check "Development Build" and "Script Debugging"
5. Click "Build and Run"

## Building the Game
### iOS Build
1. Ensure you're on a macOS machine with Xcode installed
2. In Unity, go to `File > Build Settings`
3. Select "iOS" as the platform
4. Configure Player Settings:
   - Set Bundle Identifier (e.g., com.yourcompany.slimeroad)
   - Set Version and Build numbers
   - Configure icons and splash screens
5. Click "Build" to generate Xcode project
6. Open the generated `.xcodeproj` in Xcode
7. Configure signing and capabilities
8. Build and archive for distribution

### Android Build
1. Ensure Android SDK is properly configured in Unity
2. In Unity, go to `File > Build Settings`
3. Select "Android" as the platform
4. Configure Player Settings:
   - Set Package Name (e.g., com.yourcompany.slimeroad)
   - Set Version Code and Version Name
   - Configure icons and splash screens
   - Set Minimum API Level to 21
5. Go to `Edit > Preferences > External Tools` and ensure Android SDK paths are set
6. Click "Build" to generate APK
7. For Google Play Store, use "Build App Bundle (Google Play)" option

## Testing
- **Unit Tests**: Run tests in Unity Editor via `Window > General > Test Runner`
- **Integration Tests**: Test on actual devices using development builds
- **Performance Testing**: Use Unity Profiler to monitor frame rates and memory usage
- **Ad Testing**: Use test ad units provided by ad networks during development

## Deployment
- **iOS App Store**: Archive the build in Xcode and submit via App Store Connect
- **Google Play Store**: Upload the generated AAB file via Google Play Console
- **Beta Testing**: Use TestFlight for iOS and Google Play Beta for Android

## Contributing
We welcome contributions to SlimeRoad! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Style
- Follow C# coding conventions
- Use StyleCop settings provided in `Assets/Settings.StyleCop`
- Write clear, commented code
- Test changes on both iOS and Android platforms

## Troubleshooting
### Common Issues
- **Build Errors**: Ensure all dependencies are installed and Unity version matches
- **Ad Network Issues**: Verify API keys and network connectivity
- **Performance Problems**: Check Unity Profiler for bottlenecks
- **iOS Signing Issues**: Ensure proper provisioning profiles and certificates

### Getting Help
- Check Unity documentation: [docs.unity3d.com](https://docs.unity3d.com/)
- Search existing issues in this repository
- Open a new issue with detailed error logs and reproduction steps

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Notes:
+Game grow up 5M+ install. Optimize performance and reskined

+Added GoogleAdmob lib and only change Id Ads

+Added Applovin lib and only change Id Ads

+Added Facebook Audience Netword lib and only change Id Ads

*Last updated: May 15, 2026*