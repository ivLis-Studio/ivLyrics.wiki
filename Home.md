# ivLyrics 안팎으로 살펴보기 🚀

ivLyrics 위키에 오신 것을 환영해요! 이 가이드를 통해 ivLyrics의 모든 기능을 200% 활용하는 방법을 알아볼 수 있습니다. 

ivLyrics는 Spicetify용 가사 확장 프로그램으로, 당신이 좋아하는 전 세계의 다양한 음악을 언어의 장벽 없이 즐길 수 있도록 돕습니다. Google Gemini API를 활용하여 여러 언어의 실시간 가사 번역과 발음 표기(Romaji, 후리가나 등)를 지원합니다.

---

## 🎯 주요 특징
- **강력한 번역 및 발음 표기**: Google Gemini API를 베이스로 하며, 일본어, 중국어, 러시아어 등 다양한 언어의 발음 기호(로마자)와 한국어 번역을 실시간으로 제공해요.
- **후리가나(ふりがな) 지원**: 일본어 한자 위에 요미가나(읽는 법)를 표시해 주어 J-POP을 부를 때 매우 유용합니다. (Kuromoji 라이브러리 사용)
- **노래방 모드 (Karaoke Mode)**: 현재 재생 중인 단어를 하이라이트하여 실제 노래방에 온 듯한 몰입감을 줍니다.
- **유튜브 뮤직비디오 배경 연동**: 음악 감상 시 단순히 앨범 커버만 보는 것이 아니라, 해당 곡의 뮤직비디오를 배경으로 재생하여 더욱 생동감 있는 경험을 선사합니다.
- **커뮤니티 가사 동기화 (Sync Offset)**: 유저 간 가사 싱크 조절값을 공유하여, 한 박자 빠른 가사나 느린 가사도 완벽히 맞춰서 즐길 수 있습니다.

---

## 💻 설치 및 시작하기

ivLyrics 설치는 매우 간단합니다. Spicetify가 이미 설치되어 있어야 합니다.

### 자동 설치 (권장)
Spicetify 설치 직후라면 PowerShell(Windows) 또는 터미널(macOS/Linux)을 재시작한 후 진행해 주세요.

**Windows** (PowerShell 열기)
```powershell
iwr -useb https://ivlis.kr/ivLyrics/install.ps1 | iex
```

**macOS / Linux** (터미널 열기)
```bash
curl -fsSL https://ivlis.kr/ivLyrics/install.sh | bash
```

> [!TIP]
> 향후 업데이트를 진행할 때도 동일한 명령어를 입력하면 최신 버전으로 갱신됩니다!

---

## ⚙️ 초기 설정 (API 키 발급)

ivLyrics의 핵심 기능인 '번역 및 발음 표기'를 사용하기 위해서는 무상으로 제공되는 Google Gemini API 키가 필요합니다. 초기 설정 마법사나 설정 메뉴를 통해 손쉽게 등록할 수 있어요.

1. [Google AI Studio](https://aistudio.google.com/apikey?hl=ko)에 접속하여 Google 계정으로 로그인합니다.
2. `Create API Key` 버튼을 클릭하여 새 키를 발급받고 복사합니다. (이 과정은 완전히 무료입니다!)
3. Spotify를 실행하고 좌측 메뉴에서 `ivLyrics`를 선택합니다.
4. 우측 하단의 ⚙️(설정) 버튼을 클릭합니다.
5. `고급(Advanced)` 탭으로 이동하여 복사한 **Gemini API 키**를 입력란에 붙여넣기 합니다.
6. 이제 음악을 재생하고 가사 영역 우측 하단에서 변환 버튼을 클릭하면, 즉시 번역/발음 모드가 작동하는 것을 볼 수 있습니다.

혹시 문제가 발생한다면 터미널에서 `spicetify apply`를 다시 실행해 보시거나, 새로고침(Ctrl+Shift+R 또는 Cmd+Shift+R)을 해 보세요. 
준비가 모두 끝났다면 이제 [주요 기능(Features)](Features) 항목으로 넘어가 ivLyrics만의 특별한 기능들을 만나보세요!
