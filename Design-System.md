# Design System

TheekKaro's design system prioritizes **clarity, accessibility, and civic pride** with modern iOS patterns and trustworthy civic colors.

## 🎨 Color Palette

### Primary Colors
- **Primary Accent**: Indigo 500 (#6366F1) - FAB, CTAs, selected states
- **Background**: System Background (adaptive light/dark)
- **Surface**: Ultra-thin material with blur effects

### Category System Colors
| Category | Color | Hex | Usage |
|----------|-------|-----|-------|
| **Pothole** | Red 600 | #DC2626 | Pins, filters, badges |
| **Streetlight** | Orange 600 | #D97706 | Pins, filters, badges |
| **Garbage** | Green 600 | #16A34A | Pins, filters, badges |
| **Water Leak** | Blue 600 | #2563EB | Pins, filters, badges |
| **Other** | Purple 600 | #9333EA | Pins, filters, badges |

## 📝 Typography

### Font Stack & Scale
- **Primary**: SF Pro (iOS system font)
- **Rounded**: SF Pro Rounded (headlines, FAB)
- **Monospace**: SF Mono (coordinates)

| Style | Size | Weight | Usage |
|-------|------|--------|-------|
| **H1** | 28pt | Bold | Navigation titles |
| **H2** | 22pt | Bold | Section headers |
| **H3** | 18pt | Semibold | Card titles |
| **Body** | 16pt | Medium | Primary text |
| **Caption** | 12pt | Regular | Metadata, timestamps |

**Dynamic Type Support**: All text scales with iOS accessibility settings

## 🧩 Component Library

### Buttons

**Floating Action Button (FAB)**
```swift
Circle()
    .fill(Color.indigo)
    .frame(width: 60, height: 60)
    .shadow(radius: 8, y: 4)
    .overlay(
        Image(systemName: "plus")
            .font(.system(size: 24, weight: .bold))
            .foregroundColor(.white)
    )
```

**Category Filter Chips**
```swift
Capsule()
    .fill(isSelected ? category.color : Color.clear)
    .stroke(category.color, lineWidth: isSelected ? 0 : 1)
    .overlay(
        HStack {
            Image(systemName: category.systemImageName)
            Text(category.displayName)
        }
        .foregroundColor(isSelected ? .white : .primary)
    )
```

### Cards & Surfaces

**Issue Information Cards**
- **Corner Radius**: 12pt
- **Background**: Gray opacity 0.1
- **Shadow**: 2pt radius, 1pt Y offset
- **Padding**: 16pt internal

**Bottom Sheets**
- **Material**: Ultra-thin blur background
- **Corner Radius**: 16pt (top corners only)
- **Detents**: 30%, 60%, 80% height options

### Map Components

**Issue Pins**
- **Size**: 32x32pt circle
- **Color**: Category-specific background
- **Icon**: White SF Symbol (14pt, bold)
- **Shadow**: 4pt radius for depth

**User Location**
- **Size**: 20x20pt blue circle
- **Border**: 3pt white stroke
- **Behavior**: Real-time location tracking

## 🎭 Animations & Transitions

### Animation Timing
- **Fast**: 150ms (filter toggles, button states)
- **Standard**: 250ms (sheet presentations, view transitions)  
- **Slow**: 400ms (pin drops, major state changes)

### Easing Functions
- **Spring**: Response 0.3, Damping 0.7 (default iOS-feel)
- **Ease In-Out**: Linear property changes
- **Ease Out**: Exit animations

### Key Micro-interactions

**Button Press Animation**
```swift
.scaleEffect(isPressed ? 0.95 : 1.0)
.animation(.spring(response: 0.3, dampingFraction: 0.7), value: isPressed)
```

**Pin Drop Animation**
```swift
.scaleEffect(isNew ? 0 : 1)
.animation(.spring(response: 0.4, dampingFraction: 0.6).delay(0.1), value: isNew)
```

## 📐 Layout & Spacing

### Grid System
- **Base Unit**: 4pt
- **Spacing Scale**: 4, 8, 12, 16, 20, 24, 32, 48pt
- **Container Padding**: 16pt standard, 20pt FAB offset

### Component Spacing
| Component | Padding | Margin | Corner Radius |
|-----------|---------|--------|---------------|
| **Cards** | 16pt | 12pt vertical | 12pt |
| **Buttons** | 12pt horizontal, 8pt vertical | 8pt | 8pt |
| **Chips** | 12pt horizontal, 8pt vertical | 6pt | Capsule |

## ♿ Accessibility

### Color Accessibility
- **WCAG AA Compliance**: 4.5:1 contrast ratio for all text
- **Color Independence**: Never rely solely on color for information
- **High Contrast Support**: Automatic adjustments in accessibility mode

### VoiceOver Support
```swift
.accessibilityLabel("Report new civic issue")
.accessibilityHint("Opens camera to capture photo of issue")
.accessibilityRole(.button)
```

### Motor Accessibility
- **Touch Targets**: Minimum 44x44pt for all interactive elements
- **Gesture Alternatives**: Tap alternatives for all swipe actions
- **Voice Control**: Compatible with iOS voice navigation

## 🌓 Dark Mode Adaptation

### Implementation Strategy
```swift
// Use semantic colors for automatic adaptation
.foregroundColor(.primary)  // Auto light/dark text
.background(.ultraThinMaterial)  // Auto blur material
.shadow(color: .black.opacity(0.1), radius: 4)  // Adaptive shadows
```

### Color Behavior
- **Automatic adaptation** using iOS semantic colors
- **Surface elevation** through opacity adjustments
- **Blur materials** maintain consistency across themes

## 📱 Responsive Design

### Device Support
- **iPhone**: Portrait/landscape optimization
- **iPad**: Universal app compatibility (future enhancement)
- **Dynamic spacing**: Adjusts to screen size variations

### Component States
- **Default**: Base appearance
- **Pressed**: Scale + shadow reduction
- **Selected**: Category color background + white text
- **Disabled**: 40% opacity + no interaction

---
**[← Technical Architecture](Technical-Architecture) | [Next: Development Guide →](Development-Guide)** 