# 뽁짝

**여러 AI에게 물었다면, 이제 결론을 내세요.**

[English](README.en.md) · [소개 페이지](https://shincad.github.io/doran-releases/) · [사용법](https://shincad.github.io/doran-releases/manual/ko.html) · [바뀐 점](CHANGELOG.md)

뽁짝은 같은 질문을 ChatGPT, Claude, Gemini, DeepSeek, Muse에게 한 번에 묻고, **의견이 갈린 곳만** 골라 보여 주는 Windows 앱입니다. 갈린 곳을 정하면 문서 하나로 완성합니다.

### [뽁짝 설치 파일 내려받기](https://github.com/shincad/doran-releases/releases/latest/download/Pokjak-Setup.exe)

Windows 10·11(64비트) · 무료 · 관리자 권한 필요 없음 · [설치하지 않는 압축 파일](https://github.com/shincad/doran-releases/releases/latest/download/Doran-win-x64.zip)

![질문하고, 갈린 곳을 정하고, 문서를 받는 모습](img/demo-ko.gif)

화면의 글은 이해를 돕는 예시입니다. 실제 AI의 답이 아닙니다.

## 이렇게 씁니다

**1. 한 번에 묻습니다.** 질문을 쓰고 함께 묻기를 누릅니다.

![질문을 쓰는 첫 화면](img/ask-ko.png)

**2. 갈린 곳만 정합니다.** 긴 답을 모두 읽고 견줄 필요가 없습니다. 누가 왜 그렇게 말했는지 보고 고릅니다.

![의견이 갈린 쟁점](manual/img/6-issues-ko.png)

**3. 문서로 가져갑니다.** 정한 내용이 담긴 문서를 복사하거나 Word, Markdown, PDF로 저장합니다.

![완성된 문서](manual/img/7-final-ko.png)

## 시작하기

1. [Pokjak-Setup.exe](https://github.com/shincad/doran-releases/releases/latest/download/Pokjak-Setup.exe)를 받아 설치합니다.
2. 첫 화면의 **DeepSeek와 Muse 연결하기**를 누릅니다. 가입과 로그인이 필요 없습니다.
3. **예시 질문 넣기**를 눌러 바로 해 봅니다.

아직 서명하지 않은 프로그램이라 Windows가 "PC 보호" 창을 띄울 수 있습니다. 이 저장소에서 받은 파일이 맞을 때만 "추가 정보"와 "실행"을 누르세요. 파일 값(SHA-256)은 [배포 페이지](https://github.com/shincad/doran-releases/releases/latest)에 있습니다. 시험은 Windows 11에서 했습니다.

## AI별 연결

아무것도 연결하지 않아도 복사해서 붙여넣기로 모든 AI를 쓸 수 있습니다. **자동으로 바꾸기**를 누르면 이 일이 없어집니다.

| AI | 자동 연결 | 준비 |
|---|---|---|
| DeepSeek, Muse | OpenCode의 무료 모델 | 단추만 누름 |
| DeepSeek, Muse | OpenCode Go 구독 | 유료 구독자만. Go 키를 넣음 |
| ChatGPT | OpenAI의 공식 명령줄 Codex | 무료 계정으로 로그인 |
| Gemini | 로그인한 크롬 | 크롬 확장을 한 번 설치 |
| Claude | 공식 Claude Code | 유료 구독만. 무료는 붙여넣기 |

![AI 연결 화면](manual/img/3-go-ko.png)

## 업데이트

- **뽁짝:** 새 버전이 있으면 왼쪽 아래에 **새 버전 설치** 단추가 나옵니다. 누르기 전에는 바꾸지 않고, 실패하면 쓰던 버전으로 되돌립니다.
- **연결 프로그램:** 뽁짝이 받아 준 Codex와 OpenCode는 시험을 마친 새 버전이 있으면 뽁짝을 켤 때 저절로 받습니다(한 번에 100~200MB쯤). 공식 배포처에서 받고, 적어 둔 파일 값과 다르면 쓰지 않습니다.
- 지난 주제와 연결은 그대로 남습니다.

## 어떤 내용이 어디로 가나요

- 질문은 고른 AI로 보냅니다. 정리와 최종본을 만들 때는 모은 답도 그 일을 맡은 AI에게 보냅니다.
- 기록은 이 PC의 `%LOCALAPPDATA%\Doran`에만 남습니다. 뽁짝의 서버는 없고 사용 통계도 보내지 않습니다. 켤 때 새 버전이 있는지 GitHub에 묻습니다.
- 뽁짝은 비밀번호와 쿠키를 읽지 않습니다. 각 AI의 보관과 학습 방침은 그 회사를 따릅니다. 고객 자료나 개인정보를 쓰지 마세요.

## 알아 둘 점

- AI의 답과 최종본은 틀릴 수 있습니다. 건강, 돈, 법, 전기처럼 위험한 일은 전문가에게 확인하세요.
- 자동 연결을 각 회사의 약관이 어디까지 허용하는지 분명하지 않은 부분이 있습니다. 특히 OpenCode 무료 모델과 Claude 구독이 그렇습니다. 걱정되면 붙여넣기로 쓰세요.
- OpenAI, Anthropic, Google, Meta, DeepSeek, OpenCode와 관계없는 프로젝트입니다.

## 사용 조건

무료로 내려받아 쓸 수 있습니다. 소스는 공개하지 않으며, 다시 배포하는 조건은 아직 정하지 않았습니다. 함께 넣은 것의 사용 조건은 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)에 있습니다. 문제나 바라는 점은 [이슈](https://github.com/shincad/doran-releases/issues)에 적어 주세요.

## 만든 사람

written by jwshin · [github.com/shincad](https://github.com/shincad)
