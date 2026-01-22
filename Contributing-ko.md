# 기여 가이드

> [English](Contributing)

ivLyrics에 기여해 주셔서 감사합니다!

---

## 기여 방법

### 버그 리포트

버그를 발견하셨나요? [GitHub Issues](https://github.com/ivLis-STUDIO/ivLyrics/issues)에 리포트해 주세요.

포함할 내용:
- ivLyrics 버전
- Spotify 버전
- 운영 체제
- 재현 단계
- 예상 동작 vs 실제 동작
- 오류 메시지 또는 스크린샷

### 기능 제안

아이디어가 있으신가요? 이슈를 열어 주세요:
- 기능에 대한 명확한 설명
- 사용 사례 / 해결하는 문제
- 가능한 구현 방법 (선택)

### 코드 기여

1. 저장소 포크
2. 기능 브랜치 생성
3. 변경 사항 작성
4. 철저히 테스트
5. Pull Request 제출

### 번역

ivLyrics를 더 많은 언어로 번역하는 데 도움을 주세요:
- [다국어 지원](Internationalization-ko) 가이드 참조
- Pull Request를 통해 번역 제출

### 문서

Wiki를 개선해 주세요:
- 오타 또는 불명확한 설명 수정
- 예제 추가
- 문서 번역

---

## 개발 환경 설정

### 전제 조건

- [Spicetify](https://spicetify.app/) 설치됨
- 호환되는 Spotify 버전
- 텍스트 에디터 / IDE

### 시작하기

1. **저장소 클론**
   ```bash
   git clone https://github.com/ivLis-STUDIO/ivLyrics.git
   ```

2. **Spicetify에 링크**
   ```bash
   # Windows
   mklink /D "%LocalAppData%\spicetify\CustomApps\ivLyrics" "C:\path\to\ivLyrics"

   # macOS/Linux
   ln -s /path/to/ivLyrics ~/.config/spicetify/CustomApps/ivLyrics
   ```

3. **변경 사항 적용**
   ```bash
   spicetify apply
   ```

4. **개발 도구 활성화**
   ```bash
   spicetify enable-devtools
   ```

### 개발 워크플로우

1. 소스 파일 수정
2. `spicetify apply` 실행 (또는 watch 모드 사용)
3. Spotify 새로고침 (Ctrl+Shift+R)
4. 변경 사항 테스트
5. 콘솔에서 오류 확인

---

## 코드 스타일

### JavaScript

- `'use strict'` 사용
- `const`와 `let` 사용, `var` 피하기
- 최신 ES6+ 기능 사용
- JSDoc 주석으로 함수 문서화

```javascript
/**
 * 함수 설명
 * @param {string} param - 매개변수 설명
 * @returns {Object} 반환값 설명
 */
function myFunction(param) {
    // 구현
}
```

### React 컴포넌트

- 훅과 함께 함수형 컴포넌트 사용
- import된 React가 아닌 `Spicetify.React` 사용
- 효과를 적절히 정리

### CSS

- 모든 클래스에 `ivlyrics-` 접두사
- 테마를 위해 CSS 변수 사용
- 라이트와 다크 테마 모두 지원

---

## 커밋 가이드라인

### 형식

```
type: 짧은 설명

필요시 긴 설명.

Fixes #123
```

### 유형

- `feat`: 새 기능
- `fix`: 버그 수정
- `docs`: 문서
- `style`: 포맷팅, 코드 변경 없음
- `refactor`: 코드 재구조화
- `test`: 테스트 추가
- `chore`: 유지보수 작업

### 예시

```
feat: 새 AI 제공자 지원 추가

fix: 가사 싱크 오프셋 계산 수정

docs: macOS 설치 가이드 업데이트
```

---

## Pull Request 프로세스

1. **제출 전:**
   - 변경 사항을 철저히 테스트
   - 필요시 문서 업데이트
   - 코드 스타일 가이드라인 준수

2. **PR 설명:**
   - PR이 무엇을 하는지 설명
   - 관련 이슈 참조
   - UI 변경의 경우 스크린샷 포함

3. **리뷰 프로세스:**
   - 메인테이너가 PR을 리뷰합니다
   - 피드백에 대응합니다
   - 승인되면 PR이 병합됩니다

---

## 테스트

### 수동 테스트

변경 시 다음 영역을 테스트하세요:

- [ ] 가사 표시 (세 가지 유형 모두)
- [ ] 번역 기능
- [ ] 발음 표기
- [ ] 전체 화면 모드
- [ ] 설정 유지
- [ ] 키보드 단축키
- [ ] 다양한 언어

### 브라우저 콘솔

확인할 사항:
- JavaScript 오류
- 네트워크 요청 실패
- 성능 문제

---

## 커뮤니티

- **Discord**: [커뮤니티 참여](https://discord.gg/2fu36fUzdE)
- **GitHub Issues**: 버그 리포트 및 기능
- **GitHub Discussions**: 질문 및 아이디어

---

## 라이선스

기여함으로써, 귀하의 기여가 프로젝트와 동일한 라이선스 (LGPL-2.1)로 라이선스됨에 동의합니다.

---

## 인정

기여자는 다음에서 인정됩니다:
- GitHub 기여자 목록
- 중요한 기여에 대한 릴리스 노트

ivLyrics를 더 좋게 만드는 데 도움을 주셔서 감사합니다!
