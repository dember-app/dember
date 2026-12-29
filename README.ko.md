<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="pictures/logoDark.svg">
    <img src="pictures/logoLight.svg" width="280" alt="Dember">
  </picture>
</p>

<p align="center">코딩 에이전트가 내 답을 기다리면 밝아지는, Mac 화면 위의 작은 불씨<br><a href="https://omp.sh">omp</a>에서 쓸 수 있습니다</p>

<p align="center">
  <a href="https://github.com/dember-app/dember/releases/latest/download/Dember.dmg"><img src="pictures/downloadKorean.svg" height="52" alt="Mac용 내려받기"></a>
</p>

<p align="center">
  <a href="https://github.com/dember-app/dember/releases/latest"><img src="https://img.shields.io/github/v/release/dember-app/dember?label=version&color=FF8F1F&labelColor=241812" alt="최신 버전"></a>
  <img src="https://img.shields.io/badge/macOS-26_or_later-FF8F1F?labelColor=241812" alt="macOS 26 이상">
  <img src="https://img.shields.io/badge/Apple_silicon-M1_or_later-FF8F1F?labelColor=241812" alt="Apple 칩, M1 이상">
</p>

<p align="center"><a href="README.md">English</a> · 한국어</p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="pictures/demoKorean.png">
    <img src="pictures/demoKorean.webp" width="800" alt="데모: 에이전트 여럿이 일하는데 하나가 내 답을 기다립니다. 뎀버가 밝아지며 질문을 보여 주고, 두 번 눌러 답합니다. 뎀버를 누르면 모든 세션의 목록이 열립니다. 서버가 끊기면 작은 불씨가 떨어져 나갑니다. 단축키로 부르면 마우스 옆으로 날아옵니다.">
  </picture>
</p>

## 기능

- **한눈에 보기**: 불씨 하나가 모든 세션의 상태를 표정으로 보여 줍니다.
- **바로 답하기**: 준비된 답 두 개 중 하나를 누르면 에이전트가 일을 이어 갑니다. [Orca](https://orca.dev)에서 실행한 세션만 됩니다.
- **작업 목록**: 내 답이 필요한 세션이 맨 위에 나옵니다.
- **서버까지**: SSH로 접속한 서버의 세션도 Mac의 세션과 나란히 보여 줍니다.
- **부르면 날아오기**: <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd>를 누르면 마우스 옆으로 옵니다.
- **토큰 사용량**: 날짜, 모델, 컴퓨터별로 보여 줍니다.

## 설치

[Dember.dmg](https://github.com/dember-app/dember/releases/latest/download/Dember.dmg)를 열어 뎀버를 응용 프로그램 폴더로 끌어다 놓습니다.

| | 필요한 것 | 용도 |
|---|---|---|
| **필수** | macOS 26 이상, Apple 칩 | |
| | Claude를 연결한 [omp](https://omp.sh) | 뎀버가 지켜보는 에이전트 |
| | Apple의 Command Line Tools | 세션을 읽을 때. 설치: `xcode-select --install` |
| **선택** | [Orca](https://orca.dev) | 뎀버에서 답하고 세션을 열 때 |
| | [Bun](https://bun.sh) | 토큰 사용량을 볼 때 |

처음 실행하면 빠진 것을 알려 줍니다.

## 사용법

| | |
|---|---|
| 클릭 | 모든 작업 보기 |
| 끌기 | 자리 옮기기 |
| 스크롤 | 크기 바꾸기 |
| 오른쪽 클릭 | 숨기기, 잠시 조용히, 모양 바꾸기, 설정, 종료 |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> | 마우스 옆으로 부르기, 돌려보내기 |

표정의 뜻, 서버 추가, 문제 해결은 [안내서](docs/guide.ko.md)에 있습니다.

## 자주 묻는 질문

**Claude Code나 Codex에서도 되나요?**<br>
아직은 omp에서만 됩니다. 다른 에이전트도 차례로 지원할 예정입니다.

**작업 내용이 밖으로 나가나요?**<br>
한 가지가 나갑니다. 끝난 답변의 마지막 부분을 내 omp 로그인으로 Anthropic의 Claude에 보냅니다. 질문인지 보고인지 구별하기 위해서이고, 아직 끌 수 없습니다. 뎀버 자체는 서버가 없고 아무것도 수집하지 않습니다. 자세한 내용은 [개인정보](docs/privacy.ko.md)에 있습니다.

**업데이트와 삭제는 어떻게 하나요?**<br>
다시 내려받아 덮어쓰면 업데이트됩니다. 설정은 그대로 남습니다. 지우려면 메뉴에서 **뎀버 종료**를 고른 뒤 앱을 휴지통에 넣습니다.

## 의견 보내기

버그, 의견, 질문은 [이슈](https://github.com/dember-app/dember/issues/new/choose)로 남겨 주세요. 한국어와 영어 모두 됩니다. 보안 문제는 [security@dember.app](mailto:security@dember.app)으로 보내 주세요.

<sub>소스 코드는 공개하지 않습니다.</sub>
