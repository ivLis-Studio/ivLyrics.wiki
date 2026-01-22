# 다국어 지원

> [English](Internationalization)

ivLyrics 번역 추가 및 기여 가이드입니다.

---

## 개요

ivLyrics는 18개 언어의 사용자 인터페이스를 지원합니다:

| 언어 | 코드 | 파일 |
|------|------|------|
| 영어 | en | LangEn.js |
| 한국어 | ko | LangKo.js |
| 일본어 | ja | LangJa.js |
| 중국어 (간체) | zh-CN | LangZhCN.js |
| 중국어 (번체) | zh-TW | LangZhTW.js |
| 스페인어 | es | LangEs.js |
| 프랑스어 | fr | LangFr.js |
| 독일어 | de | LangDe.js |
| 이탈리아어 | it | LangIt.js |
| 포르투갈어 | pt | LangPt.js |
| 러시아어 | ru | LangRu.js |
| 아랍어 | ar | LangAr.js |
| 페르시아어 | fa | LangFa.js |
| 힌디어 | hi | LangHi.js |
| 벵골어 | bn | LangBn.js |
| 태국어 | th | LangTh.js |
| 베트남어 | vi | LangVi.js |
| 인도네시아어 | id | LangId.js |

---

## 언어 파일 구조

언어 파일은 `langs/` 디렉토리에 있습니다.

### 파일 형식

```javascript
window.ivLyricsLangs = window.ivLyricsLangs || {};
window.ivLyricsLangs['ko'] = {
    // 설정 섹션
    settings: {
        title: '설정',
        save: '저장',
        cancel: '취소',
        // 하위 섹션
        general: {
            title: '일반',
            language: '언어'
        },
        display: {
            title: '표시',
            fontSize: '폰트 크기'
        }
    },

    // 버튼
    buttons: {
        ok: '확인',
        cancel: '취소',
        close: '닫기',
        apply: '적용'
    },

    // 메시지 및 알림
    notifications: {
        saved: '설정이 저장되었습니다',
        error: '오류가 발생했습니다'
    },

    // AI 제공자 섹션
    aiProviders: {
        title: 'AI 제공자',
        enable: '활성화',
        apiKey: 'API 키'
    }
};
```

---

## 번역 사용하기

### _t() 함수

`_t()` 함수를 사용하여 번역된 문자열을 가져옵니다:

```javascript
// 단순 키
const text = _t('buttons.ok');  // 한국어에서 '확인' 반환

// 중첩 키
const title = _t('settings.general.title');

// 폴백과 함께
const custom = _t('custom.key.that.might.not.exist', '기본 텍스트');
```

### React 컴포넌트에서

```javascript
const MyComponent = () => {
    return React.createElement('button', null, _t('buttons.save'));
};
```

---

## 새 언어 추가하기

### 1단계: 언어 파일 생성

`langs/`에 새 파일 생성 (예: 네덜란드어의 경우 `LangNl.js`):

```javascript
window.ivLyricsLangs = window.ivLyricsLangs || {};
window.ivLyricsLangs['nl'] = {
    // LangEn.js 구조를 복사하고 번역
    settings: {
        title: 'Instellingen',
        // ...
    }
};
```

### 2단계: manifest.json 업데이트

subfiles 배열에 파일 추가:

```json
{
    "subfiles": [
        "langs/LangNl.js"
    ]
}
```

### 3단계: I18n.js에 등록

사용 가능한 언어에 추가:

```javascript
const AVAILABLE_LANGUAGES = {
    'en': 'English',
    'ko': '한국어',
    'nl': 'Nederlands',  // 새 언어 추가
    // ...
};
```

---

## 번역 가이드라인

### 일반

1. **플레이스홀더 유지**: `{variable}` 플레이스홀더 보존
2. **길이 맞추기**: 번역 길이를 비슷하게 유지
3. **일관성**: 동일한 개념에 동일한 용어 사용
4. **격식 있는 어조**: 적절한 경우 정중한/격식 있는 언어 사용

### 기술 용어

일부 용어는 영어로 유지하거나 일반적인 번역 사용:

| 영어 | 권장사항 |
|------|----------|
| Spotify | 그대로 유지 |
| API | 유지 또는 일반적인 약어 사용 |
| Karaoke | 노래방 |
| Sync | 싱크 또는 동기화 |

### RTL 언어

오른쪽에서 왼쪽 언어 (아랍어, 페르시아어):
- UI가 자동으로 RTL에 맞게 조정됨
- 필요한 경우 텍스트 방향 마커 사용

---

## 번역 테스트

1. 언어 파일 추가 또는 수정
2. `spicetify apply` 실행
3. Spotify 열고 설정으로 이동
4. 언어를 변경하여 테스트
5. 모든 UI 섹션 확인

---

## 번역 기여하기

### GitHub를 통해

1. 저장소 포크
2. 언어 파일 생성/업데이트
3. 변경 사항 테스트
4. Pull Request 제출

### 번역 체크리스트

제출 전:
- [ ] 영어 파일의 모든 키가 번역됨
- [ ] 누락되거나 추가 키 없음
- [ ] 플레이스홀더 보존됨
- [ ] 특수 문자가 적절히 이스케이프됨
- [ ] 앱에서 테스트됨

---

## 일반적인 번역 키

### 필수 키

```javascript
{
    settings: { title, save, cancel },
    buttons: { ok, cancel, close, apply },
    notifications: { saved, error },
    menu: { settings, fullscreen, close },
    lyrics: { noLyrics, loading },
    translation: { translate, phonetic, furigana },
    providers: { title, enable, disable }
}
```

### 전체 예제

모든 키가 포함된 전체 구조는 `langs/LangEn.js`를 참조하세요.

---

## 관련 문서

- [기여 가이드](Contributing-ko) - 일반 기여 가이드
- [아키텍처 개요](Architecture-Overview-ko) - 프로젝트 구조
