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

두 답 중 하나를 누르고, 한 번 더 눌러 확인합니다. 다르게 답하려면 **세션 열기**를 누릅니다.

둘 다 [Orca](https://orca.dev)에서 실행한 세션만 됩니다. 나머지는 그 터미널에서 답합니다.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/questionKorean.png"><img src="../pictures/questionKorean.webp" width="700" alt="질문이 오면 두 번 눌러 답합니다"></picture></p>

## 모든 작업 보기

뎀버를 누릅니다.

| 상태 | 뜻 |
|---|---|
| 응답 필요 | 내 답을 기다립니다 |
| 대기 중 | 답변을 마치고 다음 지시를 기다립니다 |
| 진행 중 | 에이전트가 일하고 있습니다. 작은 불씨는 하위 에이전트입니다 |
| 완료 | 닫은 세션입니다 |

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/listKorean.png"><img src="../pictures/listKorean.webp" width="560" alt="모든 세션의 목록"></picture></p>

## 서버 지켜보기

**설정 › 연결 › 서버 추가**를 엽니다. SSH 설정, Orca, NetBird, Tailscale에 있는 이름을 찾아 주고, 주소를 직접 넣을 수도 있습니다.

서버에는 omp와 Python 3.9 이상이 있어야 하고, 암호 없이 SSH 키로 접속되어야 합니다.

| 안내 문구 | 할 일 |
|---|---|
| “로그인 키가 필요합니다” | 터미널에서 `ssh-copy-id 이름`으로 키를 등록합니다 |
| “처음 접속하는 서버입니다” | 터미널에서 `ssh 이름`으로 한 번 로그인합니다 |
| “전에 접속한 서버가 아닙니다” | 새로 설치한 서버가 맞을 때만 `ssh-keygen -R 이름`을 한 뒤 `ssh 이름`으로 로그인합니다. 아니라면 누가 그 서버인 척하는 것일 수 있으니 접속하지 않습니다 |
| “연결되지 않습니다” | 주소와 네트워크를 확인합니다 |
| “Python 3가 없습니다” | 서버에 Python 3.9 이상을 설치합니다 |
| “연결됨, omp 기록 없음” | 그대로 두면 됩니다 |

<p align="center"><img src="../pictures/serversKorean.png" width="400" alt="지켜볼 서버 고르기"></p>

연결이 끊기면 작은 불씨가 떨어져 나가 재가 됩니다. 뎀버에 마우스를 올리면 어느 서버가 언제부터 끊겼는지 나옵니다.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lostKorean.png"><img src="../pictures/lostKorean.webp" width="560" alt="서버가 끊겼다가 다시 이어집니다"></picture></p>

## 부르기

<kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd>를 누릅니다. 설정에서 다른 키로 바꿀 수 있습니다.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/call.png"><img src="../pictures/call.webp" width="560" alt="마우스 옆으로 날아왔다가 돌아갑니다"></picture></p>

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

뎀버를 누르고 **토큰 사용량**을 고릅니다. [Bun](https://bun.sh)이 있어야 합니다. 금액은 API 가격으로 환산한 것이고 실제 청구액이 아닙니다.

<p align="center"><img src="../pictures/tokensKorean.png" width="400" alt="날짜와 모델별 토큰 사용량"></p>

tokscale.ai에 사용량을 올리고 있다면 프로필을 한 번 넣어 두세요. 다른 기기에서 쓴 양까지 합쳐집니다.

```sh
defaults write app.dember.mac configuration -dict-add tokenUsage '{ profileURL = "https://tokscale.ai/api/users/NAME"; }'
```

## 로그인할 때 자동으로 켜기

**시스템 설정 › 일반 › 로그인 항목**에 뎀버를 추가합니다.

## 문제가 있을 때

| 증상 | 할 일 |
|---|---|
| 세션이 하나도 없습니다 | **설정 › 연결 › 프로그램**에서 무엇이 빠졌는지 봅니다 |
| 에이전트가 물어도 말풍선이 없습니다 | 오른쪽 클릭 메뉴에서 **말풍선 알림**이 켜져 있는지, 조용히 하는 중은 아닌지 봅니다. omp에 Claude도 연결되어 있어야 합니다 |
| “다른 터미널에서 켜져 있어 여기서는 할 수 없습니다” | Orca의 세션만 뎀버에서 답할 수 있습니다. 그 터미널에서 답합니다 |
| “그 창에 입력 중인 글이 있어 그대로 두었습니다” | 그 글을 먼저 보내거나 지웁니다 |
| 어떤 세션이 보이지 않습니다 | 숨긴 세션이면 목록 아래의 **숨긴 작업 복원**을 누릅니다. 14일이 지났거나, 폴더 이름이나 제목에 **설정 › 연결 › 숨길 단어**가 들어 있을 수도 있습니다 |
| 뎀버가 보이지 않습니다 | 메뉴 막대에서 **뎀버 보이기**를 고르거나 <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd>를 누릅니다 |

해결되지 않으면 [이슈](https://github.com/dember-app/dember/issues/new/choose)를 남겨 주세요.
