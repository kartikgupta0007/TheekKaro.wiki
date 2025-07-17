# Technical Architecture

TheekKaro follows **Model-View-ViewModel (MVVM)** architecture using SwiftUI and Combine for reactive programming.

## System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   SwiftUI Views │────│   ViewModels    │────│   Services      │
│   (UI Layer)    │    │  (Logic Layer)  │    │ (Data Layer)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │                        │
                    ┌─────────────────┐    ┌─────────────────┐
                    │     Models      │    │ Core Location   │
                    │  (Data Models)  │    │   & Camera      │
                    └─────────────────┘    └─────────────────┘
```

## Project Structure

### 📁 Core Components

| Directory | Purpose | Key Files |
|-----------|---------|-----------|
| **Models/** | Data structures | `Issue.swift`, `IssueCategory.swift` |
| **Views/** | SwiftUI interfaces | `MapHomeView.swift`, `ReportSheetView.swift` |
| **ViewModels/** | Business logic | `IssueViewModel.swift` |
| **Services/** | Data & device services | `LocalStorageService.swift`, `LocationManager.swift` |
| **Utilities/** | Helper functions | `Extensions.swift` |

### 🎯 Key Files Breakdown

**MapHomeView.swift** (202 lines)
- Full-screen MapKit integration
- Issue pins with category-specific styling
- Category filter chips and FAB

**ReportSheetView.swift** (314 lines)  
- Camera/photo library integration
- Category selection and description input
- Form validation and save logic

**IssueViewModel.swift** (92 lines)
- ObservableObject with @Published properties
- CRUD operations and category filtering
- UI state management

**LocalStorageService.swift** (82 lines)
- JSON encoding/decoding for issues
- Photo storage management
- Error handling and cleanup

## Data Flow

### Issue Creation Flow
```
User Tap FAB → Camera Capture → Category Selection → 
Description Input → IssueViewModel.addIssue() → 
LocalStorageService.save() → JSON Persistence → UI Update
```

### Map Display Flow
```
LocationManager → GPS Coordinates → IssueViewModel.filteredIssues → 
Map Annotations → Category-Colored Pin Rendering
```

## Key Technical Decisions

### Local Storage Strategy
- **Choice**: JSON + FileManager over Core Data
- **Rationale**: Simpler implementation, easy data export, no migration complexity
- **Trade-offs**: Less query optimization, manual relationship management

### Photo Storage
- **Implementation**: Local file system with JPEG compression (0.8 quality)
- **Benefits**: Privacy-first, no cloud dependencies, faster access
- **Structure**: UUID-based filenames, automatic cleanup on deletion

### Location Services
- **Permission**: "When In Use" only for minimal privacy impact
- **Implementation**: Request on first use, graceful degradation if denied
- **Precision**: High-accuracy coordinates (6 decimal places)

## Platform Requirements

### Build Configuration
```
iOS Target: 17.0+
Xcode: 15.0+
Swift: 5.0
Bundle ID: Carrick.TheekKaro
Architecture: arm64 (Apple Silicon native)
```

### Frameworks Used
- **SwiftUI**: Declarative UI framework
- **MapKit**: Interactive map integration  
- **CoreLocation**: GPS services
- **UIKit**: Camera integration bridge
- **Combine**: Reactive programming
- **Foundation**: Data handling

### Performance Optimizations
- Efficient annotation clustering for large datasets
- JPEG compression balancing quality vs storage
- Lazy loading of thumbnails and images
- Background queue processing for photo saves
- Combine publishers with proper cancellation

## Security & Privacy

### Data Protection
- All data stored in app sandbox (iOS protection)
- No network requests or external data transmission
- Camera/location permissions with user-friendly descriptions
- Automatic data cleanup on app uninstallation

### Permission Handling
```swift
// Info.plist configurations
NSCameraUsageDescription: "Take photos of civic issues"
NSLocationWhenInUseUsageDescription: "Tag issue locations accurately"
```

## Testing Strategy

### Unit Tests
- Model serialization/deserialization
- Business logic validation in ViewModels
- Storage service CRUD operations

### UI Tests  
- Critical user flows (photo → category → save)
- Permission request handling
- Cross-device compatibility

## Future Enhancements

### Phase 2 Architecture
- Backend API integration layer
- Real-time sync capabilities
- Offline queue management
- Push notification infrastructure

### Performance Improvements
- Core Data migration for complex queries
- Image caching and optimization systems
- Background processing for large datasets

---
**[← Features](Features) | [Next: Design System →](Design-System)** 