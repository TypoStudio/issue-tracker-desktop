# Simple Issue Tracker

[한국어](#korean)

A desktop app for Simple Issue Tracker, for macOS and Windows.

Intro page: [sitk.app](https://sitk.app) · Live demo: [demo.sitk.app/_/GUIDE](https://demo.sitk.app/_/GUIDE) (read-only, no sign-in)

- Enter a server address to connect. You can register several servers and switch between them, and the app brings back what you had open when you start it again.
- To use it on your own with no server, install the [Standalone](https://github.com/TypoStudio/issue-tracker-standalone) add-on from the app (Apple Silicon on macOS, x64 on Windows).

## What you can do

**Servers and windows**

- Register several servers and open each in its own tab (macOS) or window (Windows). Open a new tab, duplicate a tab, or merge windows (macOS). Zoom in and out.
- Your sign-ins are kept in the operating system's secure storage, so you stay signed in after a restart.
- Sign in with Google or Slack through your regular browser.
- The app is available in Korean, English and Japanese.

**AI agents on your computer**

- On first launch, if no agent is ready, a setup window finds the agents already installed and registers one with a single press. You can reopen it from the menu.
- Coding-agent CLIs: Claude Code, OpenAI Codex CLI, Gemini CLI, Antigravity, Cursor Agent, GitHub Copilot CLI, Aider, Goose, OpenCode, Qwen Code, Cline, Amazon Q Developer, and others.
- Local model servers: Ollama, LM Studio, llama.cpp, Jan, LocalAI, vLLM, and others.
- The Anthropic API with your key, or any OpenAI-compatible server by address and key.
- If Claude Code is not installed, the setup window can install it and open its sign-in.

**Built-in local model**

- Download a Gemma 4 model and run it on your computer, with no outside AI service. Downloads can be paused and resumed.
- You can also use a GGUF model file you already have.
- Search all of Hugging Face for a model, and run LoRA adapters on top of one.
- In a chat with a work folder, the built-in model reads, searches and edits that folder's files too, within the chat's permission mode.

**Working with agents**

- Chat with an agent from the tracker's screens. Choose the model, thinking level and permission mode, attach files, and resume a past conversation.
- An agent works in a folder on your computer that you map to a project.
- File changes and other risky actions ask for your approval in a window of the app, and file edits are shown as a diff.
- From the tracker's screens, see the mapped folder's git status, changes and history graph, and create a branch. The app does not commit or push.

**Triggers**

- A trigger you set up on the server can start an agent job on your computer when an issue or release event happens. Jobs run in the mapped folder, a limited number at a time, and you can pause them.

**Usage**

- See each agent's token use and cost over the last 30 days, and the remaining subscription limits for Claude Code and Codex.

**Use from a regular browser**

- Pair a browser with the app once, and the web app in that browser works with the agents on this computer. The content is end-to-end encrypted, so the server only passes it along.

**Other tools**

- The app can offer its tools to Claude Code, Codex, Gemini CLI and Claude Desktop over MCP. This is off by default.

**Tray and background**

- The app keeps running in the tray after you close its window. The tray shows how many jobs are running and lets you stop all work.
- Start at login is an option in Settings. You get a system notification when something needs your attention.

**Updates**

- The app checks for updates shortly after it starts and every six hours, and you can check from the menu.

**Standalone add-on**

- Set the performance level, and set how long the server waits before it sleeps once its windows are closed.
- Remove the add-on and keep your data, or reset the data separately.
- **Install so features can be changed** runs Standalone from the Issue Tracker source instead of the package, so you can change how the tracker works with no development setup: write the change as an issue in its IST project, move it to **Agent working**, and a coding agent on your computer makes it. Data is backed up first, source updates can be undone, and you can go back to the package at any time.

## Download

The latest version is on the [Releases](https://github.com/TypoStudio/issue-tracker-desktop/releases/latest) page. Direct links for 0.3.18:

- macOS (Apple Silicon and Intel, 10.15 or later): [issue-tracker_0.3.18_macOS_universal.dmg](https://github.com/TypoStudio/issue-tracker-desktop/releases/download/v0.3.18/issue-tracker_0.3.18_macOS_universal.dmg)
- Windows (x64): [issue-tracker_0.3.18_Windows_x64-setup.exe](https://github.com/TypoStudio/issue-tracker-desktop/releases/download/v0.3.18/issue-tracker_0.3.18_Windows_x64-setup.exe)

Windows ships as the setup .exe only (no MSI since 0.3.9). If you installed from the MSI before, first remove Simple Issue Tracker in **Settings > Apps**, then run the .exe; installing both puts two copies of the app on the computer. Your data and settings stay.

Windows install guide, step by step with screenshots (Korean): [guides/install-windows.ko.md](guides/install-windows.ko.md)

Once installed, the app checks this repository for updates and verifies each download's signature before installing it.

### Updating from 0.3.8 or earlier

The update signing key changed in 0.3.9, so 0.3.8 and earlier cannot update by themselves. Download and run the installer above once; your data and settings stay, and automatic updates resume afterwards.

### Updating from 0.3.2

0.3.7 is a new version of the app rebuilt on a new foundation, and installed copies of 0.3.2 update to it. After the update:

- You'll need to sign in to your servers again.
- Runners and AI agents need to be added again.
- Conversation history and browser pairings start fresh.

### First launch

The installers are not notarized by Apple or code-signed for Windows, so you'll see a warning.

- **macOS**: the app is blocked the first time you open it. Go to **System Settings > Privacy & Security**, scroll down, and click **Open Anyway**.
- **Windows**: when "Windows protected your PC" appears, click **More info**, then **Run anyway**.

## Sponsor

If Simple Issue Tracker helps you, you can support its development.

- [Sponsor on GitHub](https://github.com/sponsors/TypoStudio)

<a href="https://buymeacoffee.com/typ0s2d10"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="44"></a>

## License

This repository holds only installers and update files, not source code; the source is at [TypoStudio/issue-tracker](https://github.com/TypoStudio/issue-tracker). Simple Issue Tracker is licensed under `LICENSE` (AGPL-3.0-only). Releases up to app 0.3.17, Standalone 0.1.18 and API 1.14.3 came out under the Functional Source License (FSL-1.1-ALv2) and keep those terms. Open-source components included in the app follow their own licenses.

<a id="korean"></a>

# 한국어

이슈트래커를 쓰는 데스크톱 앱입니다. macOS 와 Windows 에서 실행됩니다.

소개 페이지: [sitk.app](https://sitk.app/ko/) · 라이브 데모: [demo.sitk.app/_/GUIDE](https://demo.sitk.app/_/GUIDE) (읽기 전용, 로그인 없이)

- 서버 주소를 입력해 이슈트래커에 연결합니다. 여러 서버를 등록해 전환하며 쓸 수 있고, 다시 실행하면 열려 있던 화면을 복원합니다.
- 서버 없이 혼자 쓰고 싶다면 [단독버전](https://github.com/TypoStudio/issue-tracker-standalone) 추가기능을 앱에서 설치할 수 있습니다(macOS 는 Apple Silicon 만, Windows 는 x64).

## 할 수 있는 일

**서버와 창**

- 여러 서버를 등록해 서버마다 탭(macOS) 또는 창(Windows)으로 엽니다. 새 탭, 탭 복제, 창 통합(macOS)과 화면 확대·축소를 쓸 수 있습니다.
- 로그인 정보는 운영체제의 보안 저장소에 보관되어, 다시 실행해도 로그인이 유지됩니다.
- Google 과 Slack 로그인은 평소 쓰는 브라우저에서 합니다.
- 한국어·영어·일본어로 쓸 수 있습니다.

**내 컴퓨터의 AI 에이전트**

- 처음 실행할 때 준비된 에이전트가 없으면 설정 창이 열려, 이미 설치된 에이전트를 찾아 한 번에 등록합니다. 메뉴에서 다시 열 수 있습니다.
- 코딩 에이전트 CLI: Claude Code, OpenAI Codex CLI, Gemini CLI, Antigravity, Cursor Agent, GitHub Copilot CLI, Aider, Goose, OpenCode, Qwen Code, Cline, Amazon Q Developer 등.
- 로컬 모델 서버: Ollama, LM Studio, llama.cpp, Jan, LocalAI, vLLM 등.
- API 키를 넣어 쓰는 Anthropic API, 그리고 주소와 키로 연결하는 OpenAI 호환 서버.
- Claude Code 가 없으면 설정 창에서 설치하고 로그인 창을 열 수 있습니다.

**내장 로컬 모델**

- Gemma 4 모델을 내려받아 외부 AI 서비스 없이 이 컴퓨터에서 실행합니다. 내려받기는 일시 중지했다가 이어서 받을 수 있습니다.
- 이미 가지고 있는 GGUF 모델 파일도 쓸 수 있습니다.
- Hugging Face 전체에서 모델을 검색하고, 모델 위에 LoRA 어댑터를 얹어 쓸 수 있습니다.
- 작업 폴더를 고른 대화에서는 내장 모델도 대화의 권한 모드 안에서 그 폴더의 파일을 읽고 찾고 고칩니다.

**에이전트와 일하기**

- 이슈트래커 화면에서 에이전트와 대화합니다. 모델, 사고모드, 권한 모드를 고르고, 파일을 첨부하며, 지난 대화를 이어서 할 수 있습니다.
- 에이전트는 프로젝트에 연결해 둔 내 컴퓨터의 폴더에서 일합니다.
- 파일 변경 같은 위험한 작업은 앱의 창에서 승인을 받으며, 파일 편집은 변경 내용(diff)으로 보여 줍니다.
- 이슈트래커 화면에서 연결한 폴더의 git 상태, 변경 내용, 기록 그래프를 보고 브랜치를 만들 수 있습니다. 커밋과 푸시는 하지 않습니다.

**트리거**

- 서버에서 설정한 트리거가 이슈나 릴리스 이벤트가 생길 때 내 컴퓨터에서 에이전트 작업을 시작합니다. 작업은 연결한 폴더에서 정해진 개수까지만 동시에 실행되며, 일시 중지할 수 있습니다.

**사용량**

- 에이전트별 최근 30일 토큰 사용량과 비용, 그리고 Claude Code 와 Codex 의 구독 한도 잔량을 볼 수 있습니다.

**일반 브라우저에서 쓰기**

- 브라우저를 앱과 한 번 연결하면, 그 브라우저의 웹 앱이 이 컴퓨터의 에이전트를 씁니다. 내용은 종단 간 암호화되어 서버는 전달만 합니다.

**다른 도구와 연결**

- 앱의 도구를 MCP 로 Claude Code, Codex, Gemini CLI, Claude Desktop 에 제공할 수 있습니다. 기본값은 꺼짐입니다.

**트레이와 백그라운드**

- 창을 닫아도 앱은 트레이에서 계속 실행됩니다. 트레이에서 실행 중인 작업 수를 확인하고 전체 작업을 중단할 수 있습니다.
- 설정에서 로그인 시 자동 시작을 켤 수 있으며, 확인이 필요한 일이 생기면 시스템 알림으로 알려 줍니다.

**업데이트**

- 앱은 시작한 직후와 그 뒤 6시간마다 업데이트를 확인하며, 메뉴에서 직접 확인할 수도 있습니다.

**단독버전 추가기능**

- 성능 수준을 정하고, 창을 모두 닫은 뒤 서버가 절전하기까지의 시간을 정할 수 있습니다.
- 단독버전을 제거해도 데이터는 남기며, 데이터 초기화는 따로 할 수 있습니다.
- **기능 수정 가능하게 설치**는 패키지 대신 이슈트래커 소스로 단독버전을 실행해, 개발 환경 없이도 이슈트래커가 동작하는 방식을 고칠 수 있게 합니다. 바꿀 내용을 IST 프로젝트에 이슈로 적어 **에이전트 작업** 상태로 옮기면 이 컴퓨터의 코딩 에이전트가 고칩니다. 데이터는 먼저 백업하고, 소스 업데이트는 되돌릴 수 있으며, 언제든 패키지로 돌아갈 수 있습니다.

## 내려받기

최신 버전은 [Releases](https://github.com/TypoStudio/issue-tracker-desktop/releases/latest) 에 있습니다. 0.3.18 바로 받기:

- macOS (Apple Silicon·Intel, 10.15 이상): [issue-tracker_0.3.18_macOS_universal.dmg](https://github.com/TypoStudio/issue-tracker-desktop/releases/download/v0.3.18/issue-tracker_0.3.18_macOS_universal.dmg)
- Windows (x64): [issue-tracker_0.3.18_Windows_x64-setup.exe](https://github.com/TypoStudio/issue-tracker-desktop/releases/download/v0.3.18/issue-tracker_0.3.18_Windows_x64-setup.exe)

Windows 는 설치 파일(exe)만 제공합니다(0.3.9 부터 MSI 없음). 예전에 MSI 로 설치했다면 **설정 > 앱** 에서 Simple Issue Tracker 를 먼저 제거한 뒤 exe 로 설치하십시오. 둘 다 설치하면 앱이 두 곳에 따로 설치됩니다. 데이터와 설정은 그대로 남습니다.

**Windows 설치 안내(처음 쓰는 분용, 화면 포함)**: [guides/install-windows.ko.md](guides/install-windows.ko.md)

설치한 뒤에는 앱이 이 저장소에서 업데이트를 확인하고, 내려받은 파일의 서명을 확인한 뒤 설치합니다.

### 0.3.8 이하에서 업데이트할 때

0.3.9 에서 업데이트 서명 키가 바뀌어 0.3.8 이하는 스스로 업데이트하지 못합니다. 위 설치 파일을 한 번 직접 받아 설치해 주세요. 데이터와 설정은 그대로 남고, 이후로는 다시 자동 업데이트됩니다.

### 0.3.2 에서 업데이트할 때

0.3.7 은 새 기반 위에 다시 만든 새 버전의 앱이며, 설치된 0.3.2 는 이 버전으로 업데이트됩니다. 업데이트한 뒤에는:

- 서버에 다시 로그인해야 합니다.
- 러너와 AI 에이전트를 다시 추가해야 합니다.
- 대화 기록과 브라우저 연결(페어링)은 처음부터 시작합니다.

### 처음 실행할 때

설치 파일이 Apple 공증과 Windows 코드 서명을 받지 않아 경고가 나옵니다.

- **macOS**: 앱을 처음 열면 차단됩니다. **시스템 설정 > 개인정보 보호 및 보안** 맨 아래에서 **그래도 열기**를 누릅니다.
- **Windows**: "Windows의 PC 보호" 창이 나오면 **추가 정보**를 누른 뒤 **실행**을 누릅니다.

## 후원

Simple Issue Tracker 가 도움이 되었다면 후원으로 개발을 응원해 주세요.

- [fairy.hada.io 에서 후원하기](https://fairy.hada.io/@simple-issue-tracker)
- [GitHub Sponsors 에서 후원하기](https://github.com/sponsors/TypoStudio)

<a href="https://buymeacoffee.com/typ0s2d10"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="44"></a>

## 라이선스

이 저장소에는 설치 파일과 업데이트 파일만 있으며 소스 코드는 [TypoStudio/issue-tracker](https://github.com/TypoStudio/issue-tracker)에 있습니다. Simple Issue Tracker 의 라이선스는 `LICENSE`(AGPL-3.0-only)입니다. 앱 0.3.17, 단독버전 0.1.18, API 1.14.3 까지의 릴리스는 Functional Source License(FSL-1.1-ALv2)로 나왔으며 그 조건이 그대로 유지됩니다. 앱에 포함된 오픈소스 구성 요소는 각각의 라이선스를 따릅니다.
