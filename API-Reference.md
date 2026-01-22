# API Reference

> [한국어](API-Reference-ko)

API reference for ivLyrics internal and external APIs.

---

## Global Objects

### window.AIAddonManager

AI provider management.

```javascript
// Initialize
await AIAddonManager.init();

// Provider management
AIAddonManager.register(addon);
AIAddonManager.unregister(addonId);
AIAddonManager.getAddon(addonId);
AIAddonManager.getAddons();

// Provider settings
AIAddonManager.isProviderEnabled(addonId);
AIAddonManager.setProviderEnabled(addonId, enabled);
AIAddonManager.getEnabledProviders();
AIAddonManager.getEnabledProvidersFor(capability);

// Addon settings
AIAddonManager.setAddonSetting(addonId, key, value);
AIAddonManager.getAddonSetting(addonId, key, defaultValue);

// Translation
await AIAddonManager.translate({ lyrics, sourceLang, targetLang, mode });
await AIAddonManager.translateMetadata({ title, artist, lang });
await AIAddonManager.generateTMI({ title, artist, album, lyrics });

// Events
AIAddonManager.on(event, callback);
AIAddonManager.off(event, callback);
AIAddonManager.emit(event, ...args);
```

---

### window.LyricsAddonManager

Lyrics provider management.

```javascript
// Initialize
await LyricsAddonManager.init();

// Provider management
LyricsAddonManager.register(addon);
LyricsAddonManager.unregister(addonId);
LyricsAddonManager.getAddon(addonId);
LyricsAddonManager.getAddons();

// Provider settings
LyricsAddonManager.isProviderEnabled(addonId);
LyricsAddonManager.setProviderEnabled(addonId, enabled);
LyricsAddonManager.getEnabledProviders();

// Priority
LyricsAddonManager.getProviderOrder();
LyricsAddonManager.setProviderOrder(orderArray);

// Get lyrics
await LyricsAddonManager.getLyrics(trackInfo);
await LyricsAddonManager.getLyricsFrom(providerId, trackInfo);

// Lyrics types
LyricsAddonManager.TYPES.KARAOKE    // 'karaoke'
LyricsAddonManager.TYPES.SYNCED     // 'synced'
LyricsAddonManager.TYPES.UNSYNCED   // 'unsynced'
```

---

### window.LocalCache

IndexedDB-based caching.

```javascript
// Lyrics
await LocalCache.getLyrics(trackId, provider);
await LocalCache.setLyrics(trackId, provider, data);

// Translation
await LocalCache.getTranslation(trackId, lang, isPhonetic, provider);
await LocalCache.setTranslation(trackId, lang, isPhonetic, data, provider);

// Metadata
await LocalCache.getMetadata(trackId, lang);
await LocalCache.setMetadata(trackId, lang, data);

// TMI
await LocalCache.getTMI(trackId);
await LocalCache.setTMI(trackId, data);

// Sync data
await LocalCache.getSyncData(trackId);
await LocalCache.setSyncData(trackId, data);

// YouTube
await LocalCache.getYouTube(trackId);
await LocalCache.setYouTube(trackId, data);

// Clear
await LocalCache.clearType('lyrics' | 'translation' | 'metadata' | 'tmi');
await LocalCache.clearAll();
```

---

### window.Utils

Utility functions.

```javascript
// Track info
Utils.getCurrentTrackInfo();
// Returns: { uri, title, artist, album, duration, artUrl }

Utils.getTrackId(uri);
// Returns: Track ID string from Spotify URI

// Language detection
Utils.detectLanguage(lyricsArray);
// Returns: 'en', 'ja', 'ko', 'zh', etc.

// Time formatting
Utils.formatTime(milliseconds);
// Returns: "3:42" format string

Utils.parseTime(timeString);
// Returns: milliseconds number

// Debounce/Throttle
const debounced = Utils.debounce(fn, delayMs);
const throttled = Utils.throttle(fn, limitMs);

// String utilities
Utils.sanitizeHtml(text);
Utils.escapeRegex(text);
```

---

### window.ApiTracker

API request debugging.

```javascript
// Set current track
ApiTracker.setCurrentTrack(trackId);

// Log request
const logId = ApiTracker.logRequest(category, endpoint, requestData);

// Log response
ApiTracker.logResponse(logId, responseData, status, error, cached);

// Log cache hit
ApiTracker.logCacheHit(category, cacheKey, data);

// Get logs
ApiTracker.getLogs();
ApiTracker.getLogsByCategory(category);
ApiTracker.getSummary();

// Clear logs
ApiTracker.clear();

// Listen for changes
ApiTracker.addListener(callback);
```

---

### window.ivLyricsNotice

Notification system.

```javascript
// Show notification
ivLyricsNotice.show({
    type: 'success' | 'error' | 'info' | 'warning',
    message: 'Notification text',
    duration: 3000
});

// Dismiss all
ivLyricsNotice.dismissAll();
```

---

## I18n Functions

### _t(key, fallback)

Get translated string.

```javascript
_t('settings.title');              // With key
_t('missing.key', 'Default');      // With fallback
```

### ivLyricsI18n

I18n system object.

```javascript
ivLyricsI18n.getCurrentLanguage();     // Returns current language code
ivLyricsI18n.setLanguage(langCode);    // Set language
ivLyricsI18n.getAvailableLanguages();  // Returns { code: name } object
```

---

## Events

### Window Events

```javascript
// Fullscreen toggle
window.addEventListener('ivLyrics:toggleFullscreen', handler);

// Fullscreen closed
window.addEventListener('ivLyrics:fullscreen-closed', handler);

// Lyrics loaded
window.addEventListener('ivLyrics:lyrics-loaded', (e) => {
    const { lyrics, trackId } = e.detail;
});

// Translation complete
window.addEventListener('ivLyrics:translation-complete', (e) => {
    const { translation, trackId, lang } = e.detail;
});

// Settings changed
window.addEventListener('ivLyrics:settings-changed', (e) => {
    const { key, value } = e.detail;
});
```

---

## Spicetify API Usage

### React

```javascript
const React = Spicetify.React;
const { useState, useEffect, useRef, useMemo } = React;
const ReactDOM = Spicetify.ReactDOM;
```

### Platform

```javascript
// Player state
Spicetify.Player.data;
Spicetify.Player.isPlaying();
Spicetify.Player.getProgress();
Spicetify.Player.addEventListener('songchange', handler);

// Navigation
Spicetify.Platform.History.push('/ivLyrics');

// Storage
Spicetify.LocalStorage.get(key);
Spicetify.LocalStorage.set(key, value);
```

### UI

```javascript
// Show notification
Spicetify.showNotification('Message');

// Context menu
new Spicetify.ContextMenu.Item(label, onClick, shouldAdd, icon);
```

---

## Data Formats

### Track Info

```javascript
{
    uri: 'spotify:track:xxxxx',
    title: 'Song Title',
    artist: 'Artist Name',
    album: 'Album Name',
    duration: 180000,  // milliseconds
    artUrl: 'https://...'
}
```

### Lyrics Result

```javascript
{
    type: 'karaoke' | 'synced' | 'unsynced',
    provider: 'provider-id',
    lines: [
        {
            startTime: 0,
            endTime: 5000,
            text: 'Line text',
            words: [  // karaoke only
                { startTime: 0, endTime: 500, text: 'Word' }
            ]
        }
    ]
}
```

### Translation Result

```javascript
{
    lines: [
        { text: 'Translated line 1' },
        { text: 'Translated line 2' }
    ],
    provider: 'gemini',
    lang: 'ko',
    isPhonetic: false,
    error: null
}
```

---

## Related

- [Core Modules](Core-Modules) - Module documentation
- [Creating AI Addons](Creating-AI-Addons) - AI addon development
- [Creating Lyrics Addons](Creating-Lyrics-Addons) - Lyrics addon development
