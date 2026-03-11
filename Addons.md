# 🧩 Addon 시스템 (사용자 및 개발자 가이드)

ivLyrics는 모듈화된 서드파티 애드온 확장을 적극 지원합니다! 누구나 새로운 AI 연동 서비스나 가사 크롤러를 만들어 추가할 수 있습니다.

---

## 사용자 가이드: 애드온 설치하기
1. 설정(⚙️) 메뉴의 마켓플레이스 탭 또는 [Github ivLyrics Topics](https://github.com/topics/ivlyrics-addon)를 활용하여 추가 애드온을 검색합니다.
2. 발견한 애드온 파일(`Addon_XXX_YYY.js`)을 로컬의 ivLyrics 폴더 內에 복사합니다.
3. `manifest.json` 내 `"subfiles_extension"` 배열에 추가한 애드온 파일명을 기입합니다.
4. `spicetify apply` 적용 후 Spotify를 재시작하면 **설정 메뉴 > 제공자 탭**에 새로운 모듈이 뜹니다! 

---

## 🛠 제 3자 개발자 가이드: 나만의 Addon 개발하기

직접 가사 제공자나 AI 번역 파이프라인을 구축하고 배포하고 싶으신가요? ivLyrics의 Manager API를 이용하면 간단하게 작성할 수 있습니다.

### Addon 배포 조건 (Marketplace)
자신의 Github 레포지토리에 내가 만든 애드온을 올리고 다른 사람들이 검색하게 만들려면 다음 조건을 충족해야 합니다.
1. Repository Topic에 **`ivlyrics-addon`**을 추가해야 합니다.
2. Repository 루트 디렉토리에 **정상적인 `manifest.json`**을 구성하여 위치시켜야 마켓플레이스 검색 엔진에 감지됩니다.

### 1. AI 제공자 구조 (`AIAddonManager.js`)

AI Addon은 `window.AIAddonManager.register()`를 호출하여 등록해야 합니다.

```javascript
// Addon_AI_Example.js
const MyAIAddon = {
    id: "my-custom-ai",
    name: "My Custom AI",
    author: "Developer Name",
    description: "새로운 번역 AI 모델입니다.",
    version: "1.0.0",

    supports: {
        translate: true, // translateLyrics() 구현 여부
        metadata: true,  // translateMetadata() 구현 여부
        tmi: false       // generateTMI() 구현 여부
    },

    // 필수: Spicetify React 컴포넌트로 설정 UI 반환
    getSettingsUI: () => {
        return Spicetify.React.createElement('div', null, '설정 화면 UI');
    },

    // 선택: 초기화 함수
    init: async () => { console.log("AI Addon Initialized"); },

    // 기능 1: 가사 번역
    translateLyrics: async ({ trackId, text, lang }) => {
        // ... 번역 로직 수행 ...
        return { translatedText: "번역 결과", provider: "My Custom AI" };
    },

    // 기능 2: 메타데이터 번역
    translateMetadata: async ({ title, artist, lang }) => {
        return { translatedTitle: "Korean Title", translatedArtist: "Korean Artist" };
    }
};

// 매니저에 등록
if (window.AIAddonManager) {
    window.AIAddonManager.register(MyAIAddon);
}
```

### 2. 가사 제공자 구조 (`LyricsAddonManager.js`)

가사 스크래퍼 Addon은 `window.LyricsAddonManager.register()`를 호출합니다.

```javascript
// Addon_Lyrics_Example.js
const MyLyricsAddon = {
    id: "my-lyrics-provider",
    name: "My Lyrics Source",
    author: "Developer Name",
    description: "제 3의 사이트에서 가사를 가져옵니다.",
    version: "1.0.0",

    supports: {
        karaoke: false,   // 노래방 타이밍 가사 제공 여부
        synced: true,     // 줄 별 타이밍 가사 제공 여부
        unsynced: true    // 타이밍 없는 가사 제공 여부
    },

    // 필수: 가사 가져오기 함수
    getLyrics: async (info) => {
        // info: { uri, title, artist, album, duration }
        // ... 크롤링 또는 API Fetch ...

        return {
            provider: "my-lyrics-provider",
            synced: [
                { startTime: 0, endTime: 5000, text: "첫 번째 가사 라인" },
                // ...
            ],
            unsynced: [ "첫 번째 가사 라인", "두 번째 라인..." ]
        };
    }
};

// 매니저에 등록
if (window.LyricsAddonManager) {
    window.LyricsAddonManager.register(MyLyricsAddon);
}
```

제공된 API 규격에 맞춰 JSON 객체를 반환하기만 하면 인터페이스부터 타이밍 동기화, UI 표기까지 완전히 ivLyrics 본체가 담당해줍니다.
