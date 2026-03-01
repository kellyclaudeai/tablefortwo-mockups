# Mervi iOS Mockups

Production-quality interactive prototypes for the Mervi (Table for Two) iOS app.

## 📱 What's Included

### Interactive HTML Mockups (4 Key Screens)

1. **01-couple-pairing.html** - Complete onboarding flow
   - Splash screen with animated logo
   - Welcome screen with hero illustration
   - Name entry with validation
   - Partner type selection (Romantic Partner, Roommate, Friend)
   - Waiting screen with loading animation

2. **02-wishlist.html** - Main app screen
   - Restaurant card list with photos
   - Filter chips (All, Mine, Partner, Mutual Saves)
   - Swipe-to-delete functionality
   - Add restaurant button
   - "Decide Now" CTA
   - Tab bar navigation

3. **03-decision-session.html** - Core swipe interface
   - Tinder-style card stack (3 cards deep)
   - Draggable cards with gesture recognition
   - Real-time vote overlays (✓ Yes / ✗ No)
   - Progress indicator (5/12)
   - Yes/No action buttons
   - Smooth animations and transitions

4. **04-match-reveal.html** - Celebration & results
   - Animated confetti celebration
   - Ranked match list (mutual saves first)
   - Individual match cards with details
   - "Pick One" randomizer
   - Zero-match fallback screen
   - Premium feature gates

### Gallery Page

- **index.html** - Mockup gallery with descriptions
  - Overview of all mockups
  - Design specifications
  - Developer implementation notes
  - Tech stack details

## 🚀 How to Use

### View Mockups

1. **Open in Browser:**
   ```bash
   # Open the gallery
   open index.html
   
   # Or open individual mockups
   open 01-couple-pairing.html
   open 02-wishlist.html
   open 03-decision-session.html
   open 04-match-reveal.html
   ```

2. **Or use a local server:**
   ```bash
   # Python 3
   python3 -m http.server 8000
   
   # Then visit: http://localhost:8000
   ```

### Interact with Mockups

**Desktop:**
- Click buttons, drag cards (mouse events supported)
- All interactions work with mouse/trackpad

**Mobile:**
- Open on your iPhone/iPad for native touch experience
- Swipe gestures work exactly as designed
- Add to Home Screen for full-screen app-like experience

## 🎨 Design Specifications

### Color Palette
```css
Primary (Action):    #FF6B6B (Coral)
Secondary (Success): #4ECDC4 (Mint)
Neutral:             #95A5A6 (Warm Gray)
Background:          #FAFAFA (Off-white)
Cards:               #FFFFFF (White)
Premium:             #6C5CE7 (Purple)
```

### Typography
- **Font Family:** SF Pro (iOS system font)
- **Headers:** SF Pro Display, 700 weight
- **Body:** SF Pro Text, 400/600 weight
- **Sizes:** 10-56px (responsive scale)

### Spacing & Layout
- **Grid:** 8px base unit
- **Common spacing:** 8, 16, 24, 32, 48, 64px
- **iPhone frame:** 390×844px (iPhone 14/15 size)
- **Safe areas:** 20px padding top/sides, 34px bottom (home indicator)

### Corner Radius
- **Cards:** 16px
- **Modals:** 24px
- **Buttons:** 12-16px
- **iPhone frame:** 55px

### Shadows
```css
Card shadows:   0 2px 8px rgba(0,0,0,0.06)
Elevated:       0 10px 40px rgba(0,0,0,0.15)
Deep:           0 20px 60px rgba(0,0,0,0.3)
```

## 🎯 Key Interactions

### Swipe Gestures (Decision Session)
- **Threshold:** 30% of screen width (~100px)
- **Visual feedback:** Card follows finger, rotates ±15°
- **Vote overlays:** Fade in proportional to drag distance
- **Haptic:** Light impact on commit

### Button Taps
- **Scale effect:** 0.95 on press (5% reduction)
- **Timing:** 0.1s ease-out
- **Haptic:** Selection feedback

### Animations
- **Standard transitions:** 0.3s ease-out
- **Micro-interactions:** 0.1s
- **Celebration effects:** 0.5s with stagger
- **Card exits:** 0.25s with rotation

## 📋 Feature Demonstrations

### Couple Pairing Flow
- Auto-advance from splash (1.5s delay)
- Name validation (min 2 characters)
- Radio button selection
- Loading state with animated dots

### Wishlist Management
- Swipe-to-delete with visual feedback
- Filter chip selection
- Card tap navigation
- Toast notifications (3s auto-dismiss)

### Decision Session
- Draggable card stack
- Progress tracking
- Vote persistence simulation
- Exit confirmation

### Match Reveal
- Confetti animation (CSS keyframes)
- Staggered card fade-in (0.1s delay)
- Mutual save badges
- Toggle to zero-match view (double-click "Done")

## 🛠️ For Developers

### Implementation Mapping

**HTML/CSS → SwiftUI:**
```swift
// HTML button class → SwiftUI
<button class="primary-button">
  
Button("Continue") {
    // action
}
.buttonStyle(PrimaryButtonStyle())

// CSS animation → SwiftUI
.transition(.scale)
.animation(.easeOut(duration: 0.3))

// Swipe gesture → SwiftUI
.gesture(DragGesture()
    .onChanged { ... }
    .onEnded { ... }
)
```

### Color Constants (Swift)
```swift
extension Color {
    static let merviCoral = Color(hex: "FF6B6B")
    static let merviMint = Color(hex: "4ECDC4")
    static let merviGray = Color(hex: "95A5A6")
}
```

### Spacing Constants
```swift
struct Spacing {
    static let xs: CGFloat = 8
    static let sm: CGFloat = 16
    static let md: CGFloat = 24
    static let lg: CGFloat = 32
    static let xl: CGFloat = 48
    static let xxl: CGFloat = 64
}
```

## ✅ Testing Checklist

- [ ] View all 4 mockups in desktop browser
- [ ] Test swipe gestures on mobile device
- [ ] Verify animations play smoothly (60fps)
- [ ] Check button interactions (scale effect)
- [ ] Test swipe-to-delete on wishlist
- [ ] Drag cards in decision session
- [ ] Verify confetti animation on match reveal
- [ ] Test zero-match fallback view

## 📦 Deliverables

These mockups serve as:

1. **Visual reference** for pixel-perfect implementation
2. **Interaction specs** with actual code examples
3. **Animation timing** and easing documentation
4. **Edge case handling** (validation, empty states, loading)
5. **iOS HIG compliance** verification

## 🔗 Related Files

- **UX Specification:** `../ux-spec.md` (complete design documentation)
- **Product Requirements:** `../prd.md` (product context)
- **Technical Stack:** `../../docs/core/platform/ios/tech-stack.md`

## 📝 Notes

### Browser Compatibility
- **Tested:** Chrome, Safari, Firefox (latest)
- **Mobile:** iOS Safari, Chrome Mobile
- **Required:** CSS Grid, Flexbox, CSS Animations

### Known Limitations
- Haptic feedback is simulated (requires native iOS)
- Deep links open in browser (not actual app)
- No backend integration (static mockups)
- Supabase sync is simulated with localStorage

### Future Enhancements
- Add restaurant detail view mockup
- Settings screen mockup
- History tab mockup
- Premium paywall detailed mockup
- Share extension UI mockup

## 🎓 Design Rationale

**Why HTML/CSS instead of Figma/Sketch?**

1. **Interactive by default:** Real gestures, not click-through
2. **Developer-friendly:** Code is documentation
3. **Pixel-perfect:** Actual CSS = actual implementation
4. **Fast iteration:** Edit code, refresh browser
5. **Version control:** Git-trackable, diffable
6. **Cross-platform:** Works on any device with a browser

**Trade-offs:**
- Not as polished as professional design tools
- Requires HTML/CSS knowledge
- Limited asset management

**Best for:**
- Early-stage prototyping
- Developer handoff
- Stakeholder demos
- User testing (on real devices)

---

**Created by:** Sally (UX Designer)  
**Date:** 2026-02-28  
**Version:** 1.0  
**License:** Internal use only (bmad-factory project)
