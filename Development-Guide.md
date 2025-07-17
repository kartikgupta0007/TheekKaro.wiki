# Development Guide

Build, test, and deployment instructions for TheekKaro iOS application.

## 🛠️ Build Configuration

### Requirements
- **Xcode**: 15.0+ (latest recommended)
- **macOS**: Ventura 13.0+ for iOS 17 development
- **iOS Target**: 17.0+ minimum
- **Architecture**: arm64 (Apple Silicon native)

### Project Settings
```
Bundle Identifier: Carrick.TheekKaro
Development Team: MQ3K8ZFKDV
Code Sign Style: Automatic
Supported Devices: iPhone, iPad (Universal)
Swift Version: 5.0
```

### Dependencies
**No external packages** - Uses only iOS native frameworks:
- SwiftUI, MapKit, CoreLocation, UIKit, Foundation, Combine

## 📱 Installation

### Xcode Development
```bash
# 1. Open TheekKaro.xcodeproj in Xcode
# 2. Connect iOS device via USB
# 3. Select device in Xcode
# 4. Build and Run (⌘+R)
# 5. Grant camera/location permissions when prompted
```

### IPA Generation
```bash
# Archive the project
xcodebuild -scheme TheekKaro -configuration Release -sdk iphoneos archive -archivePath ./TheekKaro.xcarchive

# Export IPA
xcodebuild -exportArchive -archivePath ./TheekKaro.xcarchive -exportPath ./export -exportOptionsPlist ExportOptions.plist
```

## 🧪 Testing Strategy

### Unit Tests (`TheekKaroTests/`)
**Priority test areas:**
- Issue model serialization/deserialization
- LocalStorageService CRUD operations  
- IssueViewModel business logic validation
- LocationManager permission handling

### UI Tests (`TheekKaroUITests/`)
**Critical user flows:**
- App launch and permission requests
- Issue creation end-to-end (photo → category → save)
- Map interaction and pin selection
- Category filtering functionality

### Manual Testing Checklist
```
[ ] Location permission flow
[ ] Camera permission flow  
[ ] Photo capture and save
[ ] Issue creation complete flow
[ ] Map navigation and pin interactions
[ ] Category filtering
[ ] Issue detail view and deletion
[ ] Data persistence across app launches
```

## 🚀 Build Commands

### Development Workflow
```bash
# Clean build folder
⇧⌘K (Shift+Cmd+K)

# Build for device
⌘B (Cmd+B)

# Run on device/simulator
⌘R (Cmd+R)

# Run tests
⌘U (Cmd+U)

# Archive for distribution
Product > Archive
```

## ⚠️ Known Issues & Limitations

### Current Limitations
1. **Heatmap**: UI elements present but visualization not implemented
2. **Simulator**: Requires photo library as camera fallback
3. **Data Export**: No sharing functionality yet
4. **iPad**: Universal app but not specifically optimized

### Performance Notes
- **Large Datasets**: Tested up to 100 issues with good performance
- **Photo Storage**: JPEG compression at 0.8 quality
- **Memory Usage**: Efficient with proper image cleanup

### Device Compatibility
- **iPhone Mini**: All interfaces tested and optimized
- **iPad**: Universal app works but needs layout enhancement
- **iOS 17+**: Requirement limits older device support

## 📝 Code Quality Standards

### Swift Best Practices
- **Naming**: Clear, descriptive variable and function names
- **Documentation**: Inline comments for complex logic
- **Error Handling**: Graceful failure with user feedback
- **Memory Management**: Proper retain cycle prevention

### SwiftUI Patterns
- **State Management**: Proper @State, @Published, @ObservedObject usage
- **Performance**: Efficient view updates with explicit dependencies
- **Accessibility**: VoiceOver labels and Dynamic Type support
- **Animations**: Native SwiftUI animations with proper timing

## 🛡️ Security & Privacy

### Data Protection
- **Local Storage Only**: No external data transmission
- **App Sandbox**: iOS protection for all user data
- **Minimal Permissions**: Camera and location only when needed
- **Automatic Cleanup**: Data removed on app uninstallation

### Permission Configuration
```swift
// Info.plist settings
NSCameraUsageDescription: "Take photos of civic issues"
NSLocationWhenInUseUsageDescription: "Tag issue locations accurately"
```

## 🔮 Development Roadmap

### Phase 2 (Next 2-4 weeks)
- [ ] Implement actual heatmap visualization
- [ ] Add data export/sharing capabilities
- [ ] Enhance iPad-specific layouts
- [ ] Comprehensive unit test suite
- [ ] Issue status tracking (in-progress, resolved)

### Phase 3 (Next 1-2 months)
- [ ] Backend API integration architecture
- [ ] Push notification infrastructure
- [ ] User authentication system
- [ ] Government authority notification system

### Phase 4 (Next 3-6 months)
- [ ] watchOS companion app
- [ ] macOS Catalyst version
- [ ] Widget extensions for iOS
- [ ] Siri Shortcuts integration

## 🚀 Deployment Considerations

### App Store Readiness (Future)
- **Privacy Policy**: Required for location/camera usage
- **Age Rating**: 4+ (suitable for all ages)
- **Category**: Navigation or Productivity
- **Keywords**: civic, reporting, community, municipal

### Enterprise Distribution
- **MDM Compatible**: Works with Mobile Device Management
- **VPP Support**: Volume Purchase Program ready
- **Government Ready**: Local storage meets privacy compliance

---
**[← Design System](Design-System) | [Next: Version 1.0.2 →](Version-1.0.2)** 