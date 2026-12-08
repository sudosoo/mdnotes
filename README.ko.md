<p align="center">
  <a href="https://mdnotes.veryveryhotdog.com/ko"><img src="assets/icon.png" width="128" alt="mdNotes 아이콘"></a>
</p>

<h1 align="center">mdNotes</h1>

<p align="center">
  <b>Notes 앱에 날개를 달아보세요.</b><br>
  쓰던 메모 앱 그대로, 마크다운 단축키·<code>/</code> 명령·제대로 된 검색·백링크를 더합니다.
</p>

<p align="center">
  <a href="https://mdnotes.veryveryhotdog.com/ko"><b>🌐 mdnotes.veryveryhotdog.com</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sudosoo/mdnotes/releases/latest"><b>⬇︎ 다운로드</b></a>
  &nbsp;·&nbsp;
  <a href="README.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/sudosoo/mdnotes/releases/latest"><img alt="최신 버전" src="https://img.shields.io/github/v/release/sudosoo/mdnotes?label=release&color=1d1d1f"></a>
  <img alt="macOS 14 이상" src="https://img.shields.io/badge/macOS-14%2B-1d1d1f?logo=apple">
  <img alt="무료" src="https://img.shields.io/badge/price-free-ffd60a">
  <a href="https://github.com/sudosoo/mdnotes/stargazers"><img alt="GitHub 별" src="https://img.shields.io/github/stars/sudosoo/mdnotes?style=flat&color=ffd60a"></a>
</p>

---

mdNotes는 Mac 메뉴 막대에 사는 작은 앱입니다. 메모 앱에 없던 쓰기 도구를 더하고, 나머지는 건드리지 않습니다.
메모는 메모 앱과 iCloud에 그대로 있고, mdNotes는 메모를 다른 곳에 옮기거나 서버로 보내지 않습니다.

모든 기능이 실제로 동작하는 모습은 [웹사이트(mdnotes.veryveryhotdog.com)](https://mdnotes.veryveryhotdog.com/ko)에서 볼 수 있습니다.

## ✨ 기능

### 마크다운 단축키
줄 맨 앞에 기호를 치고 <kbd>스페이스</kbd>. 메모 앱의 진짜 서식으로 바뀝니다.

| 입력 | 결과 | | 입력 | 결과 |
|---|---|---|---|---|
| `# ` | 제목 | | `**굵게**` | **굵게** |
| `## ` | 머리말 | | `*기울임*` | *기울임* |
| `### ` | 부머리말 | | `~~취소선~~` | ~~취소선~~ |
| `[] ` | 체크리스트 | | `==강조==` | 하이라이트 |
| `[x] ` | 체크된 항목 | | `[이름](url)` | 링크 |
| ```` ``` ```` | 고정폭 블록 | | | |
| `> ` | 인용 | | | |
| `--- ` | 구분선 | | | |

한글 입력 상태에서도 그대로 됩니다. `₩₩₩`는 ```` ``` ````로 알아듣습니다.
고정폭 블록의 빈 줄에서 <kbd>엔터</kbd>를 한 번 더 치면 블록에서 빠져나옵니다(<kbd>Delete</kbd>는 그 줄의 서식만 지웁니다). 목록·체크리스트의 빈 항목에서 <kbd>엔터</kbd>를 누르면 목록에서 빠져나오고, 하위 목록이면 한 단계 바깥으로 나옵니다. <kbd>Shift</kbd>+<kbd>스페이스</kbd>는 줄 서식을 적용하지 않습니다.

### `/` 명령
줄 맨 앞에서 <kbd>/</kbd>를 누르면 서식을 고를 수 있습니다. 제목, 머리말, 본문, 체크리스트, 글머리·대시·번호 목록, 고정폭 블록, 인용, 표, 구분선, 그리고 직접 만든 템플릿까지. 글자를 쳐서 목록을 좁히고(`/h2`, `/체크`처럼 영어·한국어 이름 모두 됨) <kbd>엔터</kbd>나 <kbd>탭</kbd>.

### 🔍 찾는 메모가 정말 나오는 검색
메모 앱 안에서 <kbd>⌘S</kbd>, 어디서든 <kbd>⌥⌘M</kbd>. 친 단어가 **모두** 들어간 메모만, 찾은 줄과 함께 보여줍니다. 제목에서 찾은 메모가 먼저 나오고, 초성 검색(ㅎㄱ → 한글)도 됩니다. 아무것도 안 치면 최근 메모를 보여줍니다. 메모가 수천 개여도 바로 나옵니다.

### 🔗 백링크
<kbd>⌘R</kbd>을 누르면 지금 메모를 링크한 메모를 링크 글자와 함께 모두 보여줍니다. 글자를 치면 그 백링크 안에서 찾습니다.

### 🎨 서식 바
글을 선택하면 서식 바가 뜹니다. 굵게, 기울임, 밑줄, 취소선, 하이라이트(보라·분홍·주황·민트·파랑 중 선택), 크게·작게, 링크, 체크리스트, 고정폭.

### 📋 템플릿
메모(또는 선택한 부분)를 템플릿으로 저장하고, 메뉴 막대나 `/` 메뉴에서 넣습니다. 메뉴 막대의 **템플릿 관리…** 메뉴에서 마크다운으로 고치고, 추가하고, 지울 수 있습니다. `{{date}}` `{{time}}` `{{weekday}}` `{{datetime}}`은 넣는 순간의 날짜·시간으로 바뀝니다. 메모 앱에서 복사해 템플릿 편집기에 붙여넣으면 목록·체크리스트·제목이 마크다운으로 들어옵니다.

### ⬆︎ 업데이트 알림
허락하면 새 버전을 확인해 알려 주고, 한 번 눌러 설치할 수 있습니다.

### 🧭 메뉴 막대
mdNotes를 켜고 끄고, **단축키 설명서**에서 모든 단축키를 한 창에서 보고, 앱 언어를 English·한국어 중에서 고를 수 있습니다.

## ⬇︎ 설치

**다운로드** — [웹사이트](https://mdnotes.veryveryhotdog.com/ko)나 [Releases](https://github.com/sudosoo/mdnotes/releases/latest)에서 최신 `.dmg`를 받아 열고, **mdNotes**를 응용 프로그램 폴더로 끌어다 놓으세요.

**Homebrew**

```sh
brew install --cask sudosoo/tap/mdnotes
```

**macOS 14 Sonoma** 이상이 필요합니다. Developer ID로 서명하고 Apple 공증을 받은 앱입니다.

### 권한

| 권한 | 이유 | |
|---|---|---|
| 손쉬운 사용 | 친 기호를 읽고 메모 앱 서식 메뉴를 대신 누릅니다 | 필수 |
| 자동화 → 메모 | 검색용으로 메모 제목·본문을 읽고, 고른 메모를 엽니다 | 처음 검색할 때 물어봄 |
| 전체 디스크 접근 | 백링크용으로 메모 사이 링크를 읽습니다(읽기 전용) | 백링크를 쓸 때만 |

메모 앱이 앞에 있을 때만 동작하고(검색 단축키 ⌥⌘M만 어느 앱에서나 열립니다), 다른 앱의 입력은 건드리지 않습니다.

## 🔒 개인정보

- 메모는 메모 앱에 그대로 있습니다. mdNotes를 지워도 아무것도 바뀌지 않습니다.
- 계정도, 사용 통계도, 추적도 없습니다. 인터넷 연결은 업데이트 확인뿐입니다.
- 키 입력을 흉내 내지 않고 메모 앱 메뉴를 직접 눌러서, 키보드 배열이나 메모 앱 버전이 달라도 동작합니다. 안 되는 기능이 생기면 메뉴 막대에서 알려줍니다.

## 💬 의견

버그를 찾았거나 아이디어가 있으면 [이슈](https://github.com/sudosoo/mdnotes/issues)를 남겨 주세요.
mdNotes가 마음에 드셨다면 ⭐️ 하나가 다른 사람이 찾는 데 큰 도움이 됩니다.
