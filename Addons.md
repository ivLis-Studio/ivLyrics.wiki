# 🧩 Addon 시스템

ivLyrics는 기본 기능 외에도 애드온으로 AI 제공자, 가사 제공자, 스타일 확장을 추가할 수 있습니다. 기본 제공 애드온은 `manifest.json`의 `subfiles_extension`에 포함되어 로드됩니다.

---

## 사용자 가이드: 애드온 설치

### 앱 안에서 설치

1. ivLyrics 설정 또는 메뉴에서 **애드온 마켓플레이스**를 엽니다.
2. 가사, AI, 스타일 필터나 검색으로 원하는 애드온을 찾습니다.
3. 상세 화면에서 설치합니다.
4. 설치 후 필요한 경우 Spotify를 새로고침하거나 `spicetify apply`를 실행합니다.

마켓플레이스는 GitHub의 `ivlyrics-addon` 토픽으로 등록된 저장소를 표시합니다. 표시되는 서드파티 애드온은 ivLyrics 개발팀이 직접 개발하거나 검증한 항목이 아닐 수 있으므로, 문제는 각 애드온 개발자에게 문의해야 합니다.

### 수동 설치

1. 애드온 파일을 로컬 ivLyrics 폴더에 복사합니다.
2. `manifest.json`의 `subfiles_extension` 배열에 파일명을 추가합니다.
3. `spicetify apply`를 실행하고 Spotify를 재시작합니다.
4. 설정의 **AI 제공자** 또는 **가사 제공자** 탭에 새 제공자가 나타나는지 확인합니다.

---

## 기본 제공 AI 애드온

최신 버전에는 다음 AI 제공자 애드온이 포함됩니다.

- `Addon_AI_Gemini.js`
- `Addon_AI_ChatGPT.js`
- `Addon_AI_Claude.js`
- `Addon_AI_Groq.js`
- `Addon_AI_OpenRouter.js`
- `Addon_AI_Perplexity.js`
- `Addon_AI_Pollinations.js`

각 애드온은 지원하는 기능 배지를 가질 수 있습니다.

- `translate`: 가사 번역/발음 처리
- `metadata`: 곡 제목/아티스트 메타데이터 번역
- `tmi`: 곡 정보 생성
- `lyricsStudy`: 학습 모드 콘텐츠 생성
- `characterPronunciation`: Sync Creator 글자별 발음 생성

---

## 기본 제공 가사 애드온

- `Addon_Lyrics_Spotify.js`
- `Addon_Lyrics_Lrclib.js`

가사 제공자는 `karaoke`, `synced`, `unsynced`, `ivLyrics Sync` 지원 여부를 표시합니다. 설정에서 제공자 우선순위와 허용 가사 유형을 조정할 수 있습니다.

---

## 개발자 가이드: AI Addon

AI 애드온은 `window.AIAddonManager.register()`로 등록합니다.

```javascript
const MyAIAddon = {
  id: "my-custom-ai",
  name: "My Custom AI",
  author: "Developer Name",
  description: "새로운 번역 AI 모델입니다.",
  version: "1.0.0",

  supports: {
    translate: true,
    metadata: true,
    tmi: false,
    lyricsStudy: false,
    characterPronunciation: false
  },

  getSettingsUI: () => {
    return Spicetify.React.createElement("div", null, "설정 UI");
  },

  translateLyrics: async ({ text, lang, trackId }) => {
    return {
      translatedText: "번역 결과",
      provider: "my-custom-ai"
    };
  },

  translateMetadata: async ({ title, artist, lang }) => {
    return {
      translatedTitle: "번역된 제목",
      translatedArtist: "번역된 아티스트"
    };
  }
};

if (window.AIAddonManager) {
  window.AIAddonManager.register(MyAIAddon);
}
```

---

## 개발자 가이드: Lyrics Addon

가사 애드온은 `window.LyricsAddonManager.register()`로 등록합니다.

```javascript
const MyLyricsAddon = {
  id: "my-lyrics-provider",
  name: "My Lyrics Source",
  author: "Developer Name",
  description: "서드파티 가사 제공자입니다.",
  version: "1.0.0",

  supports: {
    karaoke: false,
    synced: true,
    unsynced: true
  },

  getLyrics: async (info) => {
    return {
      provider: "my-lyrics-provider",
      synced: [
        { startTime: 0, endTime: 5000, text: "첫 번째 가사 라인" }
      ],
      unsynced: [
        "첫 번째 가사 라인",
        "두 번째 가사 라인"
      ]
    };
  }
};

if (window.LyricsAddonManager) {
  window.LyricsAddonManager.register(MyLyricsAddon);
}
```

애드온을 배포하려면 GitHub 저장소에 `ivlyrics-addon` 토픽을 추가하고, 루트에 정상적인 `manifest.json`을 두는 것이 좋습니다. 그러면 마켓플레이스 검색 대상에 포함될 수 있습니다.
