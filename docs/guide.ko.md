# 안내서

[English](guide.md) · 한국어 · [뎀버](../README.ko.md)

## 표정의 뜻

<table>
  <tr>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodWorking.png"><img src="../pictures/moodWorking.webp" width="250" alt=""></picture><br><b>일하는 중</b><br>에이전트가 일하고 있습니다</td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodAsking.png"><img src="../pictures/moodAsking.webp" width="250" alt=""></picture><br><b>응답 필요</b><br>내 답을 기다립니다</td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodHappy.png"><img src="../pictures/moodHappy.webp" width="250" alt=""></picture><br><b>답변 도착</b><br>답변이 막 왔습니다</td>
  </tr>
  <tr>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodAsleep.png"><img src="../pictures/moodAsleep.webp" width="250" alt=""></picture><br><b>자는 중</b><br>열린 세션이 없습니다</td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodHurt.png"><img src="../pictures/moodHurt.webp" width="250" alt=""></picture><br><b>오류로 멈춤</b><br>멈춘 세션이 있습니다</td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodLost.png"><img src="../pictures/moodLost.webp" width="250" alt=""></picture><br><b>연결 끊김</b><br>연결된 컴퓨터가 없습니다</td>
  </tr>
</table>

## 질문에 답하기

| 에이전트가 묻는 것 | 말풍선에 나오는 것 |
|---|---|
| 답변 끝의 질문 | 준비된 답 두 개. Claude로 로그인한 omp가 있고 [답변 읽기](#답변-읽기)를 켠 도구에서만 나옵니다 |
| 이 명령을 실행해도 되는지 | 그 명령과 **허락**, **거절** |
| 여럿 가운데 고르기 | 그 선택지 |

하나를 누르고, 한 번 더 눌러 확인합니다. 다르게 답하려면 **세션 열기**를 누릅니다. 명령이 길어 다 보이지 않거나, 질문이 여럿이거나, 여러 개를 고르는 질문이면 단추가 나오지 않으니 세션을 열어 거기서 답합니다.

omp와 Claude Code는 말풍선에서 답하려면 먼저 [연결](#여기서-답하기)합니다. Orca에서 연 omp의 준비된 답만은 연결하지 않아도 됩니다. Codex CLI와 OpenCode 2는 연결할 것이 없습니다. 다른 도구는 그 창에서 답합니다.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/questionKorean.png"><img src="../pictures/questionKorean.webp" width="700" alt="질문이 오면 두 번 눌러 답합니다"></picture></p>

## 모든 작업 보기

뎀버를 누릅니다.

| 상태 | 뜻 |
|---|---|
| 응답 필요 | 내 답을 기다립니다 |
| 대기 중 | 답변을 마치고 다음 지시를 기다립니다. 켜져 있는 동안은 며칠이 지나도 여기에 있습니다 |
| 진행 중 | 에이전트가 일하고 있습니다. 작은 불씨는 하위 에이전트입니다 |
| 완료 | 종료한 세션입니다. 위의 숫자를 누르면 나옵니다 |

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/listKorean.png"><img src="../pictures/listKorean.webp" width="560" alt="모든 세션의 목록"></picture></p>

## 세션 열기

**세션 열기**를 누르면 그 세션의 탭이 앞으로 나옵니다. 어느 앱에서 탭까지 나오는지는 [호환 표](../README.ko.md#터미널과-편집기)에 있습니다. 서버에서 켜 둔 세션은 Orca에서 연 것만 띄울 수 있습니다. 처음에는 macOS가 뎀버의 iTerm, 터미널, Ghostty 제어를 허용할지 묻습니다. 종료한 세션은 새 탭에서 이어집니다. 어느 앱에서 열지는 **설정 › 연결 › 세션을 여는 앱**에서 고릅니다.

## 세션 종료하기

작업을 오른쪽 클릭하고 **종료하기**를 고릅니다. 어느 터미널에서 켰든 됩니다. Codex, OpenCode, 앱과 편집기 안의 채팅은 그 창에서 끝냅니다. 대화는 남아 있어 **세션 재개**로 이어 갈 수 있습니다. 터미널의 탭은 닫히지 않습니다. 일하는 중이면 한 번 더 묻습니다.

종료하지 않고 탭이나 창만 닫은 세션도 완료로 갑니다. 대기 중에 남겨 두려면 **설정 › 일반 › 터미널만 닫은 세션**을 바꿉니다. 다 본 것은 오른쪽 클릭하고 **완료로 보내기**를 고릅니다.

## 지켜보는 도구

지켜보는 데는 따로 설정할 것이 없습니다. 직접 시작한 세션이 나옵니다.

도구, 터미널, 서버마다 무엇이 되는지는 [호환 표](../README.ko.md#내-환경에서-되나요)에 있습니다. 여기에는 알아 둘 것만 적습니다.

Claude Code는 2.1.212 이상이어야 하고, 연결하려면 2.1.333 이상이어야 합니다. “Claude Code가 지금 상태를 알려 주지 않습니다”라고 나오면 버전이 낮거나, 관리자가 agent view를 꺼 둔 것입니다. 컨테이너 안에서 실행한 세션은 켜져 있는지 알 수 없습니다.

Codex CLI와 OpenCode 2는 연결할 것이 없습니다. 도구가 스스로 열어 둔 길로 묻고 답합니다. 알아 둘 것이 몇 가지 있습니다.

- Codex는 탭을 닫은 뒤에도 약 1분 동안 “대기 중”에 남습니다. Codex가 그동안 세션을 가지고 있습니다.
- Codex 앱과 `--no-daemon`으로 켠 Codex가 허락을 기다리는 것은 35초 뒤에 알립니다. 밖에서는 바로 알 길이 없습니다.
- Codex에서 한 주 넘게 쓰지 않은 세션은 목록에 나오지 않습니다.
- OpenCode 1에서 한 폴더에 창을 여럿 열면, 어느 세션이 켜져 있는지 확실하지 않을 때가 있습니다. 그런 세션은 여기서 다시 열지 않습니다.
- 서버에서 켠 Codex와 OpenCode 2에도 답할 수 있게 만들었지만, 진짜 서버에서는 아직 시험하지 않았습니다.
- Copilot CLI, Antigravity CLI, Grok Build에서는 한 창에 세션을 여럿 열 수 있습니다. 그런 창은 뎀버에서 종료하지 않습니다. 다른 세션까지 끝나기 때문입니다.

## 여기서 답하기

omp와 Claude Code는 한 번 연결해야 합니다. Orca에서 연 omp에 준비된 답을 보내는 것만은 연결하지 않아도 됩니다. **설정 › 연결 › 여기서 답하기**를 열고 도구마다 **연결**을 누릅니다. 도구의 폴더에 작은 파일을 넣고, **빼기**를 누르면 지웁니다. 도구의 설정은 바꾸지 않습니다. 연결한 뒤 새로 여는 세션부터 됩니다.

| 연결할 수 있는 것 | 되는 일 |
|---|---|
| omp | 허락하고 준비된 답 보내기 |
| Claude Code | 허락하고 고르기. Claude로 로그인한 omp가 있으면 준비된 답도 |
| Grok Build | 허락을 기다릴 때 알림. 연결하면 Grok이 새 폴더마다 그 폴더를 믿을지 한 번 묻습니다 |
| VS Code | 편집기 안의 맞는 터미널 탭과 Claude 채팅 띄우기. 편집기에 작은 확장을 넣습니다. Cursor(지금의 Grok Build 편집기), Windsurf(지금의 Devin), VSCodium, Kiro에도 넣지만 이 넷에서는 시험하지 않았습니다. 편집기의 기본 프로필을 쓰는 창에서만 됩니다 |


- 도구의 창에도 전과 똑같이 질문이 나옵니다. 어느 쪽에서 답해도 되고, 먼저 답한 쪽이 이깁니다.
- 뎀버가 꺼져 있으면 도구는 연결하지 않은 것처럼 움직입니다.
- “항상 허락”은 뎀버에서 고를 수 없습니다. 그 창에서 고릅니다.
- 연결은 이 Mac의 세션에만 적용됩니다. 서버에는 아무것도 넣지 않습니다. 서버의 세션에서 무엇이 되는지는 [호환 표](../README.ko.md#ssh로-접속한-서버)에 있습니다.

## 답변 읽기

**설정 › 연결 › 답변 읽기**에서 도구마다 켜고 끕니다. 켜면 답변 끝의 질문을 보고와 가려내고, 답 두 개를 준비합니다. omp는 처음부터 켜져 있습니다. 답변의 끝부분이 omp에 로그인한 계정의 Claude로 가므로, 다른 도구를 켜기 전에 회사 계정인지 개인 계정인지 확인하세요.

## 서버 지켜보기

**설정 › 연결 › 서버 추가**를 엽니다. SSH 설정, Orca, NetBird, Tailscale에 있는 이름을 찾아 주고, 주소를 직접 넣을 수도 있습니다.

서버에는 지켜볼 도구가 하나 이상, 그리고 Python 3.9 이상이 있어야 하고, 암호 없이 SSH 키로 접속되어야 합니다.

| 안내 문구 | 할 일 |
|---|---|
| “로그인 키가 필요합니다” | 터미널에서 `ssh-copy-id 이름`으로 키를 등록합니다 |
| “처음 접속하는 서버입니다” | 터미널에서 `ssh 이름`으로 한 번 로그인합니다 |
| “전에 접속한 서버가 아닙니다” | 새로 설치한 서버가 맞을 때만 `ssh-keygen -R 이름`을 한 뒤 `ssh 이름`으로 로그인합니다. 아니라면 누가 그 서버인 척하는 것일 수 있으니 접속하지 않습니다 |
| “연결되지 않습니다” | 주소와 네트워크를 확인합니다 |
| “Python 3가 없습니다” | 서버에 Python 3.9 이상을 설치합니다 |
| “연결됨, 작업 기록 없음” | 그대로 두면 됩니다 |

<p align="center"><img src="../pictures/serversKorean.png" width="400" alt="지켜볼 서버 고르기"></p>

연결이 끊기면 작은 불씨가 떨어져 나가 재가 됩니다. 뎀버에 마우스를 올리면 어느 서버가 언제부터 끊겼는지 나옵니다.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lostKorean.png"><img src="../pictures/lostKorean.webp" width="560" alt="서버가 끊겼다가 다시 이어집니다"></picture></p>

## 부르기

<kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd>를 누릅니다. 설정에서 다른 키로 바꿀 수 있습니다.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/call.png"><img src="../pictures/call.webp" width="560" alt="마우스 옆으로 날아왔다가 돌아갑니다"></picture></p>

올 때마다 다른 길로 옵니다. 내 답이 필요할 때는 빠른 길로만 옵니다.

## 뎀버의 몸짓

- 위에서 마우스를 좌우로 문지르면 눈을 감고 좋아합니다. 끌면서 세게 흔들면 어지러워합니다.
- 답변이 오거나 할 일 하나가 끝나면 짧은 몸짓으로 알려 줍니다.
- 겨울, 봄, 아침, 늦은 밤처럼 때에 맞는 몸짓도 가끔 나옵니다.

배터리로 쓸 때와 저전력 모드에서는 저절로 나오는 몸짓을 쉽니다. **시스템 설정 › 손쉬운 사용 › 동작**에서 **동작 줄이기**를 켜면 몸짓이 나오지 않고, 부르면 날지 않고 바로 옮겨 옵니다.

## 모양 바꾸기

뎀버를 오른쪽 클릭하고 **모양**을 고릅니다.

<table>
  <tr>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lookDember.png"><img src="../pictures/lookDember.webp" width="250" alt=""></picture><br><b>뎀버</b></td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lookBar.png"><img src="../pictures/lookBar.webp" width="250" alt=""></picture><br><b>막대</b></td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lookGrains.png"><img src="../pictures/lookGrains.webp" width="250" alt=""></picture><br><b>금빛 입자</b></td>
  </tr>
</table>

같은 메뉴의 **잠시 조용히**는 말풍선을 멈춥니다. **뎀버 숨기기**를 고르면 메뉴 막대의 아이콘만 남고, 거기서 **뎀버 보이기**로 다시 부릅니다.

## 토큰 사용량

뎀버를 누르고 **토큰 사용량**을 고릅니다. 지난 12주를 보여 줍니다. omp, Claude Code, Codex, OpenCode, Copilot CLI, Antigravity CLI, Grok Build의 기록에서 셉니다. 처음 셀 때만 시간이 걸리고 그다음부터는 금방입니다. Claude Code는 30일이 지난 기록을 지우므로, 처음에는 그만큼만 나옵니다. 이 화면에서 한 번 센 것은 남으니, 가끔 열어 두면 계속 쌓입니다. 금액은 API 가격으로 환산한 것이고 실제 청구액이 아닙니다.

<p align="center"><img src="../pictures/tokensKorean.png" width="400" alt="날짜와 모델별 토큰 사용량"></p>

가격을 모르는 모델은 토큰만 셉니다. Codex는 오래된 기록을 압축하기도 하는데, 그것까지 세려면 [zstd](https://formulae.brew.sh/formula/zstd)가 있어야 합니다.

tokscale은 없어도 됩니다. tokscale.ai에 사용량을 올리고 있다면 프로필을 한 번 넣어 두세요. 뎀버가 볼 수 없는 기기와 도구의 몫이 **기타**로 더해집니다.

```sh
defaults write app.dember.mac configuration -dict-add tokenUsage '{ profileURL = "https://tokscale.ai/api/users/NAME"; }'
```

## 로그인할 때 자동으로 켜기

**시스템 설정 › 일반 › 로그인 항목**에 뎀버를 추가합니다.

## 문제가 있을 때

| 증상 | 할 일 |
|---|---|
| 세션이 하나도 없습니다 | **설정 › 연결 › 프로그램**에서 무엇이 빠졌는지 봅니다 |
| 에이전트가 물어도 말풍선이 없습니다 | 오른쪽 클릭 메뉴에서 **말풍선 알림**이 켜져 있는지, 조용히 하는 중은 아닌지 봅니다 |
| 답변이 왔다고만 하고 질문인지는 말해 주지 않습니다 | 뎀버는 omp를 거쳐 답변을 읽습니다. Claude로 로그인한 omp가 있어야 하고, **설정 › 연결 › 답변 읽기**가 켜져 있어야 합니다 |
| “이 터미널에는 여기서 보낼 수 없습니다” | 이 Mac의 omp와 Claude Code는 [연결](#여기서-답하기)하고 세션을 새로 엽니다. 그 밖에는 그 세션을 시작한 창에서 답합니다 |
| “전했습니다. 아직 시작하지 않았습니다” | 하던 일이 끝나면 시작합니다. 그 창에서 멈춘 세션이면 그 창에 아무 말이나 한 번 해야 이어집니다 |
| “그 창에서 이미 답했습니다” | 할 일이 없습니다. 도구의 창에서 먼저 답한 것입니다 |
| “다른 곳에서 켜져 있어 여기서는 띄울 수 없습니다” | 켜져 있는 세션은 두 번 열지 않습니다. omp만 사본으로 열립니다. 시작한 터미널에서 찾습니다 |
| “macOS가 … 제어를 막고 있습니다” | **시스템 설정 › 개인정보 보호 및 보안 › 자동화**에서 뎀버를 켭니다 |
| “그 창에 입력 중인 글이 있어 그대로 두었습니다” | 그 글을 먼저 보내거나 지웁니다 |
| 어떤 세션이 보이지 않습니다 | 숨긴 세션이면 목록 아래의 **숨긴 작업 복원**을 누릅니다. 14일(Codex는 7일)이 지났거나, 폴더 이름이나 제목에 **설정 › 연결 › 숨길 단어**가 들어 있을 수도 있습니다 |
| 뎀버가 보이지 않습니다 | 메뉴 막대에서 **뎀버 보이기**를 고르거나 <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd>를 누릅니다 |

해결되지 않으면 [이슈](https://github.com/dember-app/dember/issues/new/choose)를 남겨 주세요.
