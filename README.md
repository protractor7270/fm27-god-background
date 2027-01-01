<p align="center"><img src="GodBackground-Icon.png" width="140" alt="갓배경 아이콘"></p>

<h1 align="center">갓배경</h1>

<p align="center">FM27의 메뉴와 게임 화면 배경을 내 사진으로 바꾸는 팬 제작 앱 (맥, 윈도우)</p>

<p align="center"><b><a href="https://github.com/protractor7270/fm27-god-background/releases/latest/download/GodBackground-Mac.zip">맥용 다운로드</a></b> &nbsp;|&nbsp; <b><a href="https://github.com/protractor7270/fm27-god-background/releases/latest/download/GodBackground-Windows.zip">윈도우용 다운로드 (시험판)</a></b></p>

> **1.1.1을 쓰고 있다면 1.2.1로 업데이트해주세요.** "어둡게"를 켜면 선수 화면 등에 작은 아이콘들이 비쳐 보이던 문제를 고쳤습니다.

<p align="center"><img src="screenshot.png" width="760" alt="갓배경 앱 화면"></p>

## 이런 게 됩니다

* 사진을 끌어다 놓으면 게임 배경이 됩니다
* JPG, PNG, HEIC(아이폰 사진), WebP를 넣을 수 있습니다. 맥은 TIFF도 됩니다
* 여러 장을 넣고 한 장만, 랜덤, 차례대로 중에 고릅니다
* 글자가 잘 보이게 배경을 어둡게 하거나 흐리게 할 수 있습니다
* 앱 안에서 사진을 자르고, 돌리고, 뒤집을 수 있습니다
* 게임을 켜둔 채 바꿔도 바로 반영됩니다
* 앱을 꺼도 배경은 그대로 나옵니다

## 바뀌는 화면

| 화면 | 배경 |
|---|---|
| 메인 메뉴, 게임 화면 | 내 사진 |
| 로딩, 저장 화면 | 내 사진 |
| 하이라이트 사이의 경기 개요 화면 | 내 사진 (끌 수 있음) |
| 경기장, 라커룸 | 원래대로 |
| 경기 중에 여는 전술 화면 | 원래대로 |

## 필요한 것

| | 맥 | 윈도우 (시험판) |
|---|---|---|
| 컴퓨터 | 애플 실리콘 맥 (M1 이상) | 윈도우 10, 11 (64비트) |
| 게임 | Football Manager 27 | Football Manager 27 |
| 모드 로더 | [FM27 BepInEx 맥용](https://sortitoutsi.net/content/78080/fm27-bepinex-6-il2cpp-for-macos-apple-silicon-latest-macos-no-game-files-modified) (codexx01 제작) | BepInEx 6 (Unity IL2CPP, win x64, 791 이상 권장). [설치 방법](https://www.fmkorea.com/10535795599) |

모드 로더를 먼저 설치하고 게임을 한 번 실행해주세요. 이미 다른 BepInEx 모드를 쓰고 있다면 그대로 쓰면 됩니다.

macOS 27.0.1, 스팀판 FM 27.2.1에서 만들었습니다. **윈도우용은 실제 윈도우 컴퓨터의 게임에서 아직 확인하지 못한 시험판입니다.** 잘 되는지, 안 되는지 [Issues](https://github.com/protractor7270/fm27-god-background/issues)에 알려주시면 큰 도움이 됩니다.

## 맥 설치

1. 압축을 풀고 GodBackground.app을 응용 프로그램 폴더로 옮깁니다. 한국어 맥에서는 "갓배경"으로 보입니다
2. 앱을 엽니다. "확인되지 않은 개발자" 경고가 뜨면 닫습니다
3. 맥의 시스템 설정 → 개인정보 보호 및 보안에서 "그래도 열기"를 누릅니다
4. 앱에서 "게임에 설치"를 누릅니다
5. 게임이 켜져 있었다면 완전히 껐다 켭니다
6. 배경으로 쓸 사진을 앱에 끌어다 놓습니다

## 윈도우 설치

1. 압축을 먼저 풉니다. 압축을 풀지 않고 열면 실행되지 않습니다
2. GodBackground.exe를 엽니다. "Windows의 PC 보호" 창이 뜨면 추가 정보 → 실행을 누릅니다
3. 앱에서 "게임에 설치"를 누릅니다
4. 게임이 켜져 있었다면 완전히 껐다 켭니다
5. 배경으로 쓸 사진을 앱에 끌어다 놓습니다

## 업데이트

앱을 종료하고 새 버전으로 바꾼 뒤 한 번 엽니다. 게임 안의 모드도 함께 새 버전이 됩니다. 사진과 설정은 그대로 남습니다. 앱 오른쪽 위에 "게임을 껐다 켜면 새 버전이 적용돼요"가 뜨면 게임을 다시 켜주세요.

## 제거

앱에서 "게임에서 갓배경 제거"를 누른 뒤 앱을 지웁니다. 사진과 설정까지 지우려면 아래 폴더도 지웁니다.

* 맥: `~/Library/Application Support/GodBackground`
* 윈도우: `%APPDATA%\GodBackground`

## 안심하세요

* 게임 파일은 고치지 않습니다. 모드 폴더에 플러그인 파일 하나만 넣습니다
* 사진은 내 컴퓨터 밖으로 나가지 않고, 앱은 인터넷에 연결하지 않습니다
* 원본 사진은 건드리지 않고 복사본을 만들어 씁니다

## 문제가 생기면

* **배경이 안 바뀌어요**: 게임을 완전히 껐다 켜고, 앱 오른쪽 위에 "게임에 적용 중"이 뜨는지 확인해주세요
* **FM27을 찾지 못했다고 나와요**: "게임 폴더 직접 고르기"로 Football Manager 27 폴더를 골라주세요
* **배경에 작은 아이콘들이 비쳐요**: 1.1.1의 버그입니다. 1.2.1로 업데이트해주세요
* 그래도 안 되면 앱 오른쪽 아래 "문제 기록 시작"을 누르고, 게임에서 문제가 보이는 화면을 연 다음 "문제 기록 끝내고 폴더 열기"를 누릅니다. 열린 폴더의 log.txt와 report 폴더를 압축해서 [Issues](https://github.com/protractor7270/fm27-god-background/issues)에 올려주세요. 화면 칸의 이름과 크기만 적히고, 글자 내용은 들어가지 않습니다

## 알림

버그가 있을 수 있고, FM27이 업데이트되면 배경이 안 나올 수 있습니다. Sports Interactive, SEGA와 관련이 없는 개인 제작 앱입니다.

## 사용한 오픈소스

[Electron](https://www.electronjs.org) (MIT), [heic-decode](https://github.com/catdad-experiments/heic-decode) (ISC), [libheif](https://github.com/strukturag/libheif)와 [libheif-js](https://github.com/catdad-experiments/libheif-js) (LGPL 3.0, 고치지 않고 그대로 사용). 라이선스 전문은 앱과 함께 받는 licenses 폴더에 있습니다. 게임 안에서는 [BepInEx](https://github.com/BepInEx/BepInEx)를 통해 동작합니다.
