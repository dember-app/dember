<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="pictures/logoDark.svg">
    <img src="pictures/logoLight.svg" width="280" alt="Dember">
  </picture>
</p>

<p align="center">코딩 에이전트가 내 답을 기다리면 밝아지는, Mac 화면 위의 작은 불씨<br><a href="https://omp.sh">omp</a>, <a href="https://code.claude.com">Claude Code</a>, <a href="https://openai.com/codex">Codex</a>, <a href="https://opencode.ai">OpenCode</a>, Copilot CLI, Antigravity CLI, Grok Build를 지켜봅니다. 설정에서 켜면 브라우저 <a href="https://aside.com">Aside</a>의 채팅도 봅니다<br><a href="#내-환경에서-되나요">내 환경에서 되는지 보기</a></p>

<p align="center">
  <a href="https://github.com/dember-app/dember/releases/latest/download/Dember.dmg"><img src="pictures/downloadKorean.svg" height="52" alt="Mac용 내려받기"></a>
</p>

<p align="center">
  <a href="https://github.com/dember-app/dember/releases/latest"><img src="https://img.shields.io/github/v/release/dember-app/dember?label=version&color=FF8F1F&labelColor=241812" alt="최신 버전"></a>
  <img src="https://img.shields.io/badge/macOS-26_or_later-FF8F1F?labelColor=241812" alt="macOS 26 이상">
  <img src="https://img.shields.io/badge/Apple_silicon-M1_or_later-FF8F1F?labelColor=241812" alt="Apple 칩, M1 이상">
</p>

<p align="center"><a href="README.md">English</a> · 한국어 · <a href="https://dember.app/ko/">dember.app</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="pictures/demoKorean.png">
    <img src="pictures/demoKorean.webp" width="800" alt="데모: 에이전트 여럿이 일하는데 하나가 내 답을 기다립니다. 뎀버가 밝아지며 질문을 보여 주고, 두 번 눌러 답합니다. 뎀버를 누르면 모든 세션의 목록이 열립니다. 서버가 끊기면 작은 불씨가 떨어져 나갑니다. 단축키로 부르면 마우스 옆으로 날아옵니다.">
  </picture>
</p>

## 기능

- **한눈에 보기**: 불씨 하나가 모든 세션의 상태를 표정으로 보여 줍니다.
- **바로 답하기**: 명령을 실행하거나 파일을 바꿔도 되는지 물으면 허락하거나 거절합니다. 그러면 에이전트가 일을 이어 갑니다. 답변이 질문으로 끝나면 준비된 답 가운데 하나를 누릅니다([omp](https://omp.sh)가 있어야 합니다).
- **작업 목록**: 내 답이 필요한 세션이 맨 위에 나옵니다. 단추를 한 번 누르면 그 세션이 있는 탭이나 앱이 앞으로 나옵니다.
- **서버까지**: SSH로 접속한 서버의 세션도 Mac의 세션과 나란히 보여 줍니다.
- **부르면 날아오기**: <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd>를 누르면 마우스 옆으로 옵니다. 올 때마다 길이 다르고, 쓰다듬으면 좋아합니다.
- **토큰 사용량**: 날짜, 모델, 컴퓨터별로 보여 줍니다.

## 내 환경에서 되나요?

뎀버 0.1.14 기준입니다. 뎀버는 Apple 칩(M1 이상)이 든 Mac에서 실행되고, macOS 26 이상이 필요합니다. Intel Mac, Windows, Linux에서는 켤 수 없습니다. Linux 서버의 세션은 Mac에서 [SSH로 지켜봅니다](#ssh로-접속한-서버).

| 표시 | 뜻 |
|---|---|
| ✅ | 바로 됩니다 |
| 🔌 | 그 도구를 한 번 연결하면(Aside는 켜면) 됩니다. 처음 켰을 때의 화면이나 **설정 › 연결 › 에이전트 도구**에서 합니다. 편집기는 설정에서만 합니다. 연결한 도구는 그 뒤에 새로 여는 세션부터 됩니다 |
| ➕ omp | 터미널에서 쓰는 코딩 에이전트인 [omp](https://omp.sh)도 Claude로 로그인해 이 Mac에 있어야 합니다. 답변의 끝을 omp를 거쳐 Claude에 보내 답을 준비하기 때문입니다. 그 도구의 **답변 읽기**도 켜야 합니다 |
| ➖ | 뎀버에서는 안 됩니다. 그 도구의 창에서 합니다 |
| 🧪 | 만들었지만 실제 앱에서는 아직 확인하지 못했습니다 |

### 에이전트

| 쓰는 도구 | 보기, 알림 | 허락, 고르기 | 준비된 답 | 종료하기 | 확인한 버전 |
|---|---|---|---|---|---|
| **omp** | ✅ | 🔌 허락과 거절만 | 🔌➕ omp | ✅ | 19.9.1 |
| **Claude Code** | ✅ | 🔌 | 🔌➕ omp | ✅ | 2.1.358 |
| **Codex CLI** | ✅ | ✅ | ➕ omp | ➖ | 0.180.0 |
| **OpenCode 2** | ✅ | ✅ | ➕ omp | ➖ | 2.7.0 |
| **OpenCode 1** | ✅ | ➖ | ➖ | ➖ | 1.19.6 |
| **Copilot CLI** | ✅ | ➖ | ➖ | ✅ | 1.0.129 |
| **Antigravity CLI** | ✅ | ➖ | ➖ | ✅ | 1.6.5 |
| **Grok Build CLI** | ✅ (허락 알림은 🔌) | ➖ | ➖ | ✅ | 2.0.31 |
| Claude 앱의 Code 탭 | ✅ | 🔌 | 🔌➕ omp | ➖ | 20.10192.1 |
| VS Code 안의 Claude 채팅 | ✅ | 🔌 | 🔌➕ omp | ➖ | 2.1.358 |
| Codex 앱(ChatGPT 앱 안) | ✅ (허락 알림은 보통 35초쯤 뒤, MCP 도구에 대한 것은 안 올 때도 있음) | ➖ | ➖ | ➖ | 26.1218.102019 |
| VS Code 안의 Codex 채팅 🧪 | ✅ (허락 알림은 보통 35초쯤 뒤, MCP 도구에 대한 것은 안 올 때도 있음) | ➖ | ➖ | ➖ | |
| **Aside** 브라우저의 채팅 | 🔌 켜면 (허락 알림은 아직 시험하지 않음) | ➖ | ➖ | ➖ (대신 보관하기) | 2.26.1229.110 |

- **허락, 고르기**는 에이전트가 명령을 실행하거나 파일을 바꿔도 되는지 묻거나 선택지를 줄 때 뎀버에서 누르는 것입니다. **준비된 답**은 답변 끝의 질문에 보낼 답 두 개를 뎀버가 미리 적어 주는 것입니다. 답을 직접 써서 보내는 것은 그 도구의 창에서 합니다.
- **omp 없이 쓰면** 준비된 답이 없고, 답변이 왔다는 것은 알려 주지만 질문인지 보고인지는 가려 주지 않습니다. 그 밖의 것은 위의 표대로 됩니다.
- **omp가 있어도** 준비된 답은 **답변 읽기**를 켠 도구에서만 나옵니다. 답변이 어떻게 끝나는지 Claude에게 읽히는 설정입니다. omp는 처음 켰을 때 묻고, 다른 도구는 설정에서 켭니다. omp를 터미널 앱인 [Orca](https://orca.dev)에서 열었으면 연결하지 않아도 준비된 답을 보낼 수 있습니다.
- **Claude Code**는 2.1.212 이상이면 보기, 알림, 종료하기가 되고, 연결하려면 2.1.333 이상이어야 합니다. Claude 앱과 VS Code의 Claude 채팅에서 허락하고 답하려면 **Claude Code**를 연결합니다.
- **Codex CLI**를 `--no-daemon`, `--profile`, `--strict-config`나 `-c`로 설정을 바꿔 켜면, 뎀버에 단추가 나오지 않고 알림이 늦을 수 있습니다. MCP 도구를 써도 되는지 묻는 것에도 단추가 없습니다. 이때는 Codex의 창에서 허락합니다.
- **OpenCode**가 1인지 2인지는 `opencode --version`으로 봅니다. 1.x면 OpenCode 1입니다. 2.x는 2.3 이상이어야 합니다.
- **Grok Build CLI**는 2.0 이상이어야 합니다. `grok --version`으로 봅니다. 1.x의 세션은 나오지 않습니다.
- **Copilot CLI, Antigravity CLI, Grok Build CLI**의 종료하기는 그 창에 세션이 하나일 때만 나옵니다.
- **Aside**는 위의 에이전트에 더해 볼 수 있고, 처음에는 꺼져 있습니다. **설정 › 연결 › 에이전트 도구**에서 켜고, Aside CLI가 있어야 합니다. 일하거나 답을 기다리는 채팅과, 아직 보지 않은 답변과 오류만 나옵니다. 답은 Aside에서 합니다.
- **확인한 버전**은 진짜 계정과 모델로 직접 해 본 버전입니다. 다른 버전에서는 다를 수 있습니다. 뎀버가 읽지 못하는 버전이면 설정에 그렇게 나옵니다.
- **아직 안 되는 것**: Claude 앱과 ChatGPT 앱의 일반 채팅, Aside가 아닌 브라우저의 AI, VS Code의 Copilot 채팅, Cursor의 자체 에이전트(Cursor CLI), Gemini CLI, Gemini Code Assist, JetBrains의 AI, Pi.

### 터미널과 편집기

무엇을 할 수 있는지는 위의 표대로이고, 이 Mac에서는 어느 터미널을 쓰든 같습니다. 터미널에 따라 다른 것은 **세션 열기**를 눌렀을 때 앞으로 나오는 곳입니다.

| 쓰는 앱 | 앞으로 나오는 것 |
|---|---|
| **Orca**, **tmux** | ✅ 그 탭 |
| **iTerm**, macOS **터미널** | ✅ 그 탭 |
| **Ghostty** | ✅ 그 탭. 1.4.0보다 낮으면 앱의 창 |
| **Warp** | ✅ 그 탭 |
| **VS Code** | 🔌 그 터미널 탭이나 Claude 채팅. 연결하지 않으면 창 |
| **Cursor**(지금의 Grok Build 편집기), **Windsurf**(지금의 Devin), VSCodium, Kiro 🧪 | 🔌 VS Code와 같음. 설정의 연결 목록에서는 **VS Code**를 누릅니다 |
| 그 밖의 앱: JetBrains, Zed, kitty, WezTerm 등 | 앱의 창 |
| **screen**이나 **zellij** 안 | ➖ 앞으로 나오지 않습니다 |

### SSH로 접속한 서버

Linux 서버에 Python 3.9 이상이 있고, 암호 없이 SSH 키로 접속되어야 합니다. 서버에 뎀버를 설치하지는 않습니다. 세션을 읽는 프로그램을 접속할 때마다 보내고, 서버의 디스크에는 아무것도 남기지 않습니다.

| 서버에서 쓰는 도구 | 보기, 알림 | 허락, 고르기 | 준비된 답 | 종료하기 |
|---|---|---|---|---|
| **omp** | ✅ | ➖ | ➕ omp, Orca에서 연 세션만 | ✅ |
| **Claude Code** | ✅ | ➖ | ➖ | ✅ |
| **Codex CLI**, **OpenCode 2** 🧪 | ✅ | ✅ | ➕ omp | ➖ |
| OpenCode 1 🧪 | ✅ | ➖ | ➖ | ➖ |
| Copilot CLI, Antigravity CLI, Grok Build CLI 🧪 | ✅ (Grok Build는 허락 알림 없음) | ➖ | ➖ | ✅ |

서버에서 켜 둔 세션 가운데 **세션 열기**로 띄울 수 있는 것은 Orca에서 연 것과, 이 Mac의 탭에서 `ssh`로 바로 접속해 켠 것입니다. 끝난 세션은 Mac의 새 탭에서 SSH로 이어집니다.

## 설치

[Dember.dmg](https://github.com/dember-app/dember/releases/latest/download/Dember.dmg)를 열어 뎀버를 응용 프로그램 폴더로 끌어다 놓습니다.

**처음 열 때는 macOS가 막습니다.** 아직 Apple의 서명이 없기 때문입니다. 이렇게 허용합니다.

1. 뎀버를 열고, **휴지통으로 이동**이 아니라 **완료**를 누릅니다.
2. **시스템 설정 › 개인정보 보호 및 보안**을 아래로 내려 **그래도 열기**를 누릅니다.
3. 한 번 더 묻는 창에서 확인합니다.

| | 필요한 것 | 용도 |
|---|---|---|
| **필수** | macOS 26 이상, Apple 칩 | |
| | [omp](https://omp.sh), [Claude Code](https://code.claude.com), [Codex](https://openai.com/codex), [OpenCode](https://opencode.ai), Copilot CLI, Antigravity CLI, Grok Build 중 하나 이상. 이 Mac이나 서버에 | 뎀버가 지켜보는 에이전트 |
| | Apple의 Command Line Tools | 세션을 읽을 때. 설치: `xcode-select --install` |
| **선택** | Claude로 로그인한 omp | 질문과 보고를 가려내고 답을 준비할 때 |
| | [Orca](https://orca.dev) | 서버의 omp에 뎀버에서 답할 때 |

뎀버를 처음 열면 빠진 것을 알려 주는 화면이 나오고, 켜 둔 세션은 저절로 목록에 들어옵니다. omp와 Claude Code의 명령을 여기서 허락하려면 그 화면에서 **연결**을 누르고 세션을 새로 엽니다.

## 사용법

| | |
|---|---|
| 클릭 | 모든 작업 보기 |
| 끌기 | 자리 옮기기 |
| 스크롤 | 크기 바꾸기 |
| 오른쪽 클릭 | 숨기기(메뉴 막대의 아이콘으로 다시 부릅니다), 잠시 조용히, 모양 바꾸기, 설정, 종료 |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> | 마우스 옆으로 부르기, 돌려보내기 |

표정의 뜻, 서버 추가, 문제 해결은 [안내서](docs/guide.ko.md)에 있습니다.

## 자주 묻는 질문

**Claude Code나 Codex에서도 되나요?**<br>
됩니다. 무엇을 하는지 보여 주고, 내가 필요하면 알려 줍니다. 허락하고 고르는 것은 Codex CLI는 바로, Claude Code는 설정에서 한 번 연결하면 됩니다. 서버의 Claude Code는 지켜보고 종료할 수만 있습니다. Codex 앱은 지켜보기만 합니다. 다른 도구와 터미널은 [호환 표](#내-환경에서-되나요)에 있습니다.

**작업 내용이 밖으로 나가나요?**<br>
내가 허락하기 전에는 에이전트의 답변을 어느 모델에도 보내지 않습니다. **답변 읽기**를 켜면 omp의 끝난 답변에서 마지막 부분을 내 omp 로그인으로 Anthropic의 Claude에 보냅니다. 질문인지 보고인지 가려내고 답을 준비하기 위해서입니다. 답변마다 내 한도나 API 요금이 조금 쓰입니다. omp가 있으면 처음 켰을 때 묻고, 설정에서 언제든 바꿀 수 있습니다. 다른 도구, 새로 더한 서버, 다른 회사의 모델이 쓴 답변에는 처음에 꺼져 있습니다. 이것이 전부는 아닙니다. 한도, 가격, 새 버전을 묻는 요청은 따로 묻지 않고 나가지만, 작업 내용은 들어 있지 않습니다. 내가 고른 서버에는 지켜보는 프로그램, 작업을 숨기려고 넣은 단어, 내가 한 답을 보냅니다. 뎀버 자체는 서버가 없고 아무것도 수집하지 않습니다. 빠짐없는 목록과 하나씩 멈추는 방법은 [개인정보](docs/privacy.ko.md)에 있습니다.

**업데이트와 삭제는 어떻게 하나요?**<br>
새 버전이 나오면 뎀버가 말풍선으로 한 번 알리고, 설정 창 위쪽에도 적어 둡니다. 뎀버를 종료하고 다시 내려받아 덮어쓰면 업데이트됩니다. 설정은 그대로 남습니다. 새 버전도 macOS가 한 번 막으니 처음처럼 [허용합니다](#설치). 터미널을 제어해도 되는지 다시 물을 수도 있습니다. 지우려면 앱을 휴지통에 넣기 **전에** **설정 › 연결 › 에이전트 도구**에서 연결한 도구마다 **빼기**를 누릅니다. 나머지 순서는 [안내서](docs/guide.ko.md#뎀버-지우기)에 있습니다.

## 의견 보내기

버그, 의견, 질문은 [이슈](https://github.com/dember-app/dember/issues/new/choose)로 남겨 주세요. 한국어와 영어 모두 됩니다. 보안 문제는 [security@dember.app](mailto:security@dember.app)으로 보내 주세요.

<sub>소스 코드는 공개하지 않습니다.</sub>
