# Core Modules

> [한국어](Core-Modules-ko)

Detailed documentation of ivLyrics core modules.

---

## LyricsService.js

The central service for all lyrics-related operations.

### Key Components

#### LRUCache
Efficient in-memory cache with Least Recently Used eviction:

```javascript
const cache = new LRUCache(100);
cache.set('key', value);
cache.get('key');
```

#### LocalCache
IndexedDB-based persistent storage:

```javascript
// Get cached lyrics
const lyrics = await LocalCache.getLyrics(trackId, provider);

// Save lyrics
await LocalCache.setLyrics(trackId, provider, lyricsData);

// Get/set translations
await LocalCache.getTranslation(trackId, lang, isPhonetic);
await LocalCache.setTranslation(trackId, lang, isPhonetic, data);
```

#### Utils
Language detection and utility functions:

```javascript
// Detect lyrics language
const lang = Utils.detectLanguage(lyricsArray);
// Returns: 'ja', 'ko', 'zh', 'en', etc.
```

#### ApiTracker
Debug tool for tracking API requests:

```javascript
// Log a request
const logId = ApiTracker.logRequest('lyrics', 'Spotify API');

// Log response
ApiTracker.logResponse(logId, responseData, 'success');

// Get logs
const logs = ApiTracker.getLogs();
```

---

## AIAddonManager.js

Manages AI provider addons for translation and phonetic features.

### Class: AIAddonManager

#### Methods

```javascript
// Initialize the manager
await AIAddonManager.init();

// Register an addon
AIAddonManager.register(addon);

// Get addon by ID
const addon = AIAddonManager.getAddon('gemini');

// Get all addons
const addons = AIAddonManager.getAddons();

// Check if provider is enabled
const enabled = AIAddonManager.isProviderEnabled('gemini');

// Set provider enabled state
AIAddonManager.setProviderEnabled('gemini', true);

// Get enabled providers for a capability
const providers = AIAddonManager.getEnabledProvidersFor('translate');

// Translate lyrics
const result = await AIAddonManager.translate({
    lyrics: lyricsArray,
    sourceLang: 'ja',
    targetLang: 'ko'
});

// Translate metadata
const metadata = await AIAddonManager.translateMetadata({
    title: 'Original Title',
    artist: 'Artist Name',
    lang: 'ko'
});
```

#### Capabilities

```javascript
AIAddonManager.CAPABILITIES = {
    TRANSLATE: 'translate',      // Lyrics translation
    PHONETIC: 'metadata',        // Phonetic/romanization
    METADATA: 'metadata',        // Title/artist translation
    TMI: 'tmi'                   // Track music information
};
```

#### Events

```javascript
AIAddonManager.on('provider:registered', (addon) => { });
AIAddonManager.on('provider:unregistered', (addonId) => { });
AIAddonManager.on('settings:changed', (key, value) => { });
```

---

## LyricsAddonManager.js

Manages lyrics provider addons.

### Class: LyricsAddonManager

#### Methods

```javascript
// Initialize
await LyricsAddonManager.init();

// Register addon
LyricsAddonManager.register(addon);

// Get lyrics (auto-selects provider by priority)
const lyrics = await LyricsAddonManager.getLyrics({
    uri: 'spotify:track:xxx',
    title: 'Song Title',
    artist: 'Artist Name',
    album: 'Album Name',
    duration: 180000
});

// Get lyrics from specific provider
const lyrics = await LyricsAddonManager.getLyricsFrom('spotify', trackInfo);

// Get providers supporting a lyrics type
const providers = LyricsAddonManager.getProvidersSupporting('karaoke');
```

#### Lyrics Types

```javascript
LyricsAddonManager.TYPES = {
    KARAOKE: 'karaoke',     // Word-by-word sync
    SYNCED: 'synced',       // Line-by-line sync
    UNSYNCED: 'unsynced'    // No timing
};
```

#### Lyrics Result Format

```javascript
{
    type: 'karaoke' | 'synced' | 'unsynced',
    provider: 'spotify',
    lines: [
        {
            startTime: 0,
            endTime: 5000,
            text: 'Lyrics line',
            words: [  // Only for karaoke
                { startTime: 0, endTime: 500, text: 'Lyrics' },
                { startTime: 500, endTime: 1000, text: 'line' }
            ]
        }
    ]
}
```

---

## I18n.js

Internationalization system.

### Usage

```javascript
// Get translation
const text = _t('settings.title');

// Get with fallback
const text = _t('key.that.might.not.exist', 'Default Value');

// Get current language
const lang = ivLyricsI18n.getCurrentLanguage();

// Set language
ivLyricsI18n.setLanguage('ko');

// Get available languages
const languages = ivLyricsI18n.getAvailableLanguages();
```

### Language File Format

```javascript
window.ivLyricsLangs = window.ivLyricsLangs || {};
window.ivLyricsLangs['en'] = {
    settings: {
        title: 'Settings',
        save: 'Save'
    },
    buttons: {
        ok: 'OK',
        cancel: 'Cancel'
    }
};
```

---

## SettingsObject.js

Settings management with localStorage.

### Usage

```javascript
// Get setting
const value = SettingsObject.get('key', defaultValue);

// Set setting
SettingsObject.set('key', value);

// Remove setting
SettingsObject.remove('key');

// Check if exists
const exists = SettingsObject.has('key');
```

### Storage Keys

Settings are stored with the `ivLyrics:` prefix:
- `ivLyrics:translation:targetLang`
- `ivLyrics:visual:fontSize`
- `ivLyrics:sync:offset:{trackId}`

---

## Utils.js

Utility functions used throughout the application.

### Key Functions

```javascript
// Track utilities
Utils.getCurrentTrackInfo();
Utils.getTrackId(uri);

// Time formatting
Utils.formatTime(milliseconds);  // "3:42"
Utils.parseTime(timeString);     // 222000

// Color utilities
Utils.hexToRgb('#ff0000');
Utils.rgbToHex(255, 0, 0);

// Debounce/throttle
Utils.debounce(fn, delay);
Utils.throttle(fn, limit);

// String utilities
Utils.sanitizeHtml(text);
Utils.escapeRegex(text);
```

---

## Next Steps

- [Creating AI Addons](Creating-AI-Addons) - Build AI providers
- [Creating Lyrics Addons](Creating-Lyrics-Addons) - Build lyrics providers
- [UI Components](UI-Components) - UI module documentation
