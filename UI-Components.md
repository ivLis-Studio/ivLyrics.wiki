# UI Components

> [한국어](UI-Components-ko)

Documentation for ivLyrics UI components.

---

## Overview

ivLyrics uses Spicetify's React for all UI components. Components are modular and can be reused throughout the application.

---

## Main Components

### FullscreenOverlay.js

Provides the fullscreen lyrics experience.

**Features:**
- Lyrics display with animations
- Album art / video background
- TV mode (ambient display)
- Controls overlay

**Usage:**
```javascript
// Toggle fullscreen
window.dispatchEvent(new CustomEvent('ivLyrics:toggleFullscreen'));

// Check if in fullscreen
const isFullscreen = document.querySelector('.ivlyrics-fullscreen-container');
```

**Key Classes:**
- `.ivlyrics-fullscreen-container` - Main container
- `.ivlyrics-fullscreen-lyrics` - Lyrics area
- `.ivlyrics-fullscreen-controls` - Control buttons
- `.ivlyrics-tv-mode` - TV mode state

---

### Settings.js

Comprehensive settings interface.

**Sections:**
- General settings
- Display settings
- Translation settings
- AI Providers
- Lyrics Providers
- Keyboard shortcuts
- Advanced settings

**Settings Storage:**
- Uses `localStorage` via `SettingsObject`
- Keys prefixed with `ivLyrics:`

---

### OptionsMenu.js

Context menu for lyrics interaction.

**Features:**
- Translation/phonetic toggle
- Sync offset controls
- Share functionality
- Provider selection

**Trigger:**
- Hover over lyrics area
- Right-click on lyrics

---

### SetupWizard.js

First-run configuration wizard.

**Steps:**
1. Language selection
2. AI provider setup
3. Lyrics provider setup
4. Feature introduction

**Trigger:**
```javascript
// Show setup wizard
window.ivLyricsShowSetupWizard?.();
```

---

### SyncDataCreator.js

Tool for creating word-level sync data.

**Features:**
- Play/pause controls
- Tap-to-sync interface
- Review and edit timing
- Save and share

**Access:**
- Settings > Sync Data Creator
- Options menu > Create Sync Data

---

### NowPlayingPanelLyrics.js

Integrates lyrics into Spotify's Now Playing panel.

**Features:**
- Compact lyrics view
- Auto-scroll
- Translation display

**Enable:**
- Settings > Display > Now Playing Panel

---

### SongInfoTicker.js

Scrolling song information display.

**Features:**
- Title and artist
- Translated metadata
- TMI (Track Music Info)

---

### NoticeSystem.js

Notification system for user feedback.

**Usage:**
```javascript
// Show notification
window.ivLyricsNotice?.show({
    type: 'success' | 'error' | 'info' | 'warning',
    message: 'Notification message',
    duration: 3000  // milliseconds
});

// Dismiss all
window.ivLyricsNotice?.dismissAll();
```

---

### TabBar.js

Tab navigation component.

**Usage:**
```javascript
const tabs = [
    { id: 'tab1', label: 'Tab 1' },
    { id: 'tab2', label: 'Tab 2' }
];

const TabComponent = TabBar({
    tabs,
    activeTab: 'tab1',
    onTabChange: (tabId) => console.log('Selected:', tabId)
});
```

---

### Pages.js

Page routing and container components.

**Available Pages:**
- Main lyrics page
- Settings page
- Sync data creator
- Debug page

---

## Styling

### CSS Structure

Main stylesheet: `style.css`

**Key Selectors:**
```css
/* Main container */
.ivlyrics-container { }

/* Lyrics line */
.ivlyrics-line { }
.ivlyrics-line.active { }

/* Translation */
.ivlyrics-translation { }

/* Phonetic */
.ivlyrics-phonetic { }

/* Karaoke word */
.ivlyrics-word { }
.ivlyrics-word.sung { }
```

### CSS Variables

```css
:root {
    --ivlyrics-primary: #1db954;
    --ivlyrics-text: #ffffff;
    --ivlyrics-text-dim: rgba(255, 255, 255, 0.6);
    --ivlyrics-background: rgba(0, 0, 0, 0.8);
}
```

---

## Creating Components

### Basic React Component

```javascript
function MyComponent(props) {
    const React = Spicetify.React;
    const { useState, useEffect } = React;

    const [state, setState] = useState(initialValue);

    useEffect(() => {
        // Side effects
        return () => {
            // Cleanup
        };
    }, [dependencies]);

    return React.createElement('div', 
        { className: 'my-component' },
        React.createElement('span', null, 'Content')
    );
}
```

### With Hooks

```javascript
function SettingsToggle({ settingKey, label }) {
    const React = Spicetify.React;
    const { useState, useEffect } = React;

    const [enabled, setEnabled] = useState(false);

    useEffect(() => {
        const saved = SettingsObject.get(settingKey, false);
        setEnabled(saved);
    }, [settingKey]);

    const handleToggle = () => {
        const newValue = !enabled;
        setEnabled(newValue);
        SettingsObject.set(settingKey, newValue);
    };

    return React.createElement('div', { className: 'toggle-setting' },
        React.createElement('label', null, label),
        React.createElement('button', {
            className: enabled ? 'active' : '',
            onClick: handleToggle
        }, enabled ? 'ON' : 'OFF')
    );
}
```

---

## Best Practices

1. **Use Spicetify's React**: Always use `Spicetify.React`
2. **Clean up effects**: Return cleanup functions in useEffect
3. **Localize strings**: Use `_t()` for all user-facing text
4. **CSS scoping**: Prefix classes with `ivlyrics-`
5. **Event cleanup**: Remove event listeners on unmount

---

## Related

- [Architecture Overview](Architecture-Overview) - Project structure
- [Core Modules](Core-Modules) - Core system documentation
- [API Reference](API-Reference) - API documentation
