# API 레퍼런스

> [English](API-Reference)

ivLyrics 내부 및 외부 API에 대한 레퍼런스입니다.

---

## 전역 객체

### window.AIAddonManager

AI 제공자 관리.

```javascript
// 초기화
await AIAddonManager.init();

// 제공자 관리
AIAddonManager.register(addon);
AIAddonManager.unregister(addonId);
AIAddonManager.getAddon(addonId);
AIAddonManager.getAddons();

// 제공자 설정
AIAddonManager.isProviderEnabled(addonId);
AIAddonManager.setProviderEnabled(addonId, enabled);
AIAddonManager.getEnabledProviders();
AIAddonManager.getEnabledProvidersFor(capability);

// 애드온 설정
AIAddonManager.setAddonSetting(addonId, key, value);
AIAddonManager.getAddonSetting(addonId, key, defaultValue);

// 번역
await AIAddonManager.translate({ lyrics, sourceLang, targetLang, mode });
await AIAddonManager.translateMetadata({ title, artist, lang });
await AIAddonManager.generateTMI({ title, artist, album, lyrics });

// 이벤트
AIAddonManager.on(event, callback);
AIAddonManager.off(event, callback);
AIAddonManager.emit(event, ...args);
```

---

### window.LyricsAddonManager

가사 제공자 관리.

```javascript
// 초기화
await LyricsAddonManager.init();

// 제공자 관리
LyricsAddonManager.register(addon);
LyricsAddonManager.unregister(addonId);
LyricsAddonManager.getAddon(addonId);
LyricsAddonManager.getAddons();

// 제공자 설정
LyricsAddonManager.isProviderEnabled(addonId);
LyricsAddonManager.setProviderEnabled(addonId, enabled);
LyricsAddonManager.getEnabledProviders();

// 우선순위
LyricsAddonManager.getProviderOrder();
LyricsAddonManager.setProviderOrder(orderArray);

// 가사 가져오기
await LyricsAddonManager.getLyrics(trackInfo);
await LyricsAddonManager.getLyricsFrom(providerId, trackInfo);

// 가사 유형
LyricsAddonManager.TYPES.KARAOKE    // 'karaoke'
LyricsAddonManager.TYPES.SYNCED     // 'synced'
LyricsAddonManager.TYPES.UNSYNCED   // 'unsynced'
```

---

### window.LocalCache

IndexedDB 기반 캐싱.

```javascript
// 가사
await LocalCache.getLyrics(trackId, provider);
await LocalCache.setLyrics(trackId, provider, data);

// 번역
await LocalCache.getTranslation(trackId, lang, isPhonetic, provider);
await LocalCache.setTranslation(trackId, lang, isPhonetic, data, provider);

// 메타데이터
await LocalCache.getMetadata(trackId, lang);
await LocalCache.setMetadata(trackId, lang, data);

// TMI
await LocalCache.getTMI(trackId);
await LocalCache.setTMI(trackId, data);

// 싱크 데이터
await LocalCache.getSyncData(trackId);
await LocalCache.setSyncData(trackId, data);

// YouTube
await LocalCache.getYouTube(trackId);
await LocalCache.setYouTube(trackId, data);

// 삭제
await LocalCache.clearType('lyrics' | 'translation' | 'metadata' | 'tmi');
await LocalCache.clearAll();
```

---

### window.Utils

유틸리티 함수.

```javascript
// 트랙 정보
Utils.getCurrentTrackInfo();
// 반환: { uri, title, artist, album, duration, artUrl }

Utils.getTrackId(uri);
// 반환: Spotify URI에서 추출한 트랙 ID 문자열

// 언어 감지
Utils.detectLanguage(lyricsArray);
// 반환: 'en', 'ja', 'ko', 'zh' 등

// 시간 포맷팅
Utils.formatTime(milliseconds);
// 반환: "3:42" 형식 문자열

Utils.parseTime(timeString);
// 반환: 밀리초 숫자

// Debounce/Throttle
const debounced = Utils.debounce(fn, delayMs);
const throttled = Utils.throttle(fn, limitMs);

// 문자열 유틸리티
Utils.sanitizeHtml(text);
Utils.escapeRegex(text);
```

---

### window.ApiTracker

API 요청 디버깅.

```javascript
// 현재 트랙 설정
ApiTracker.setCurrentTrack(trackId);

// 요청 로그
const logId = ApiTracker.logRequest(category, endpoint, requestData);

// 응답 로그
ApiTracker.logResponse(logId, responseData, status, error, cached);

// 캐시 히트 로그
ApiTracker.logCacheHit(category, cacheKey, data);

// 로그 가져오기
ApiTracker.getLogs();
ApiTracker.getLogsByCategory(category);
ApiTracker.getSummary();

// 로그 삭제
ApiTracker.clear();

// 변경 리스너
ApiTracker.addListener(callback);
```

---

### window.ivLyricsNotice

알림 시스템.

```javascript
// 알림 표시
ivLyricsNotice.show({
    type: 'success' | 'error' | 'info' | 'warning',
    message: '알림 텍스트',
    duration: 3000
});

// 모두 닫기
ivLyricsNotice.dismissAll();
```

---

## I18n 함수

### _t(key, fallback)

번역된 문자열 가져오기.

```javascript
_t('settings.title');              // 키로
_t('missing.key', '기본값');        // 폴백과 함께
```

### ivLyricsI18n

I18n 시스템 객체.

```javascript
ivLyricsI18n.getCurrentLanguage();     // 현재 언어 코드 반환
ivLyricsI18n.setLanguage(langCode);    // 언어 설정
ivLyricsI18n.getAvailableLanguages();  // { code: name } 객체 반환
```

---

## 이벤트

### 윈도우 이벤트

```javascript
// 전체 화면 토글
window.addEventListener('ivLyrics:toggleFullscreen', handler);

// 전체 화면 종료
window.addEventListener('ivLyrics:fullscreen-closed', handler);

// 가사 로드됨
window.addEventListener('ivLyrics:lyrics-loaded', (e) => {
    const { lyrics, trackId } = e.detail;
});

// 번역 완료
window.addEventListener('ivLyrics:translation-complete', (e) => {
    const { translation, trackId, lang } = e.detail;
});

// 설정 변경됨
window.addEventListener('ivLyrics:settings-changed', (e) => {
    const { key, value } = e.detail;
});
```

---

## Spicetify API 사용

### React

```javascript
const React = Spicetify.React;
const { useState, useEffect, useRef, useMemo } = React;
const ReactDOM = Spicetify.ReactDOM;
```

### Platform

```javascript
// 플레이어 상태
Spicetify.Player.data;
Spicetify.Player.isPlaying();
Spicetify.Player.getProgress();
Spicetify.Player.addEventListener('songchange', handler);

// 네비게이션
Spicetify.Platform.History.push('/ivLyrics');

// 스토리지
Spicetify.LocalStorage.get(key);
Spicetify.LocalStorage.set(key, value);
```

### UI

```javascript
// 알림 표시
Spicetify.showNotification('메시지');

// 컨텍스트 메뉴
new Spicetify.ContextMenu.Item(label, onClick, shouldAdd, icon);
```

---

## 데이터 형식

### 트랙 정보

```javascript
{
    uri: 'spotify:track:xxxxx',
    title: '곡 제목',
    artist: '아티스트 이름',
    album: '앨범 이름',
    duration: 180000,  // 밀리초
    artUrl: 'https://...'
}
```

### 가사 결과

```javascript
{
    type: 'karaoke' | 'synced' | 'unsynced',
    provider: 'provider-id',
    lines: [
        {
            startTime: 0,
            endTime: 5000,
            text: '가사 텍스트',
            words: [  // 노래방에서만
                { startTime: 0, endTime: 500, text: '단어' }
            ]
        }
    ]
}
```

### 번역 결과

```javascript
{
    lines: [
        { text: '번역된 줄 1' },
        { text: '번역된 줄 2' }
    ],
    provider: 'gemini',
    lang: 'ko',
    isPhonetic: false,
    error: null
}
```

---

## 관련 문서

- [핵심 모듈](Core-Modules-ko) - 모듈 문서
- [AI 애드온 개발](Creating-AI-Addons-ko) - AI 애드온 개발
- [가사 애드온 개발](Creating-Lyrics-Addons-ko) - 가사 애드온 개발
