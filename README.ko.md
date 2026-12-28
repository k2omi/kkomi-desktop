<div align="center">

# kkomi (꼬미)

**바탕화면에 살면서 귀찮은 일을 진짜로 해 주는 작은 AI 친구**

[English](README.md) · 한국어

[![최신 버전](https://img.shields.io/github/v/release/k2omi/kkomi-releases?label=version&color=c8602f)](https://github.com/k2omi/kkomi-releases/releases/latest)
[![다운로드](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fkkomi.co.kr%2Fshop%2Fapi%2Fdownloads&query=%24.count&label=downloads&color=c8602f)](https://github.com/k2omi/kkomi-releases/releases)
![Windows 10, 11](https://img.shields.io/badge/Windows-10%20%7C%2011-555)

<img src="images/kkomi-ko.gif" width="800" alt="영수증을 정리해 달라고 하면 꼬미가 폴더로 뛰어가 사다리를 타고 정리한 뒤 표를 가져오는 모습">

### [Windows용 내려받기](https://kkomi.co.kr/download/kkomi-Setup.exe) · [홈페이지](https://kkomi.co.kr/)

무료 · Windows 10, 11 (64비트) · 약 400MB

</div>

*캐릭터의 실제 움직임으로 만든 예시 화면이에요.*

## 이런 일을 해요

**평소 말투로 부탁하세요.** "영수증을 표로 정리하고 겹치는 건 지워 줘." 꼬미가 폴더로 뛰어가 사다리를 놓고 일을 시작해요.

**파일을 끌어다 놓으세요.** 꼬미가 받아서 읽어요.

**조언만이 아니라 결과를 받으세요.** 표는 CSV로 저장하고, 완성된 파일은 말풍선에서 바로 열 수 있어요.

<p align="center"><img src="images/app-chat.png" width="420" alt="질문과 꼬미의 답이 담긴 말풍선"></p>

인터넷을 찾아보고 출처를 알려 주고, 숫자를 차트로 만들어요. OpenAI를 연결하면 그림도 그려요. 여러 명을 두고 이름, 역할, 말투, 폴더를 저마다 다르게 정할 수도 있어요.

## 내 파일은 내 뜻대로

<p align="center"><img src="images/app-ask.png" width="420" alt="파일을 지우기 전에 꼬미가 허락을 구하는 창"></p>

- **직접 고른 폴더에서 일해요.** 폴더 밖의 파일을 바꿔야 하면 먼저 물어봐요.
- **얼마나 자주 물어볼지 골라요.** 매번 묻기, 지우기와 명령 실행만 묻기, 폴더 안에서는 묻지 않기가 있어요. OpenAI로 연결한 캐릭터는 시작하기 전에 한 번 확인해요.
- **되돌릴 수 있어요.** 작업 전에 폴더를 백업해요. 프로그램 설치나 인터넷으로 보낸 것은 되돌릴 수 없어요.
- **입력한 내용, 파일, API 키는 kkomi 서버로 보내지 않아요.** 작업에 필요한 내용은 직접 고른 AI로 바로 가고, [내 컴퓨터]를 고르면 대화와 파일이 PC 밖으로 나가지 않아요.

## 마음대로 꾸며요

<p align="center">
<img src="images/fox.png" width="150" alt="여우"> <img src="images/unicorn.png" width="150" alt="유니콘"> <img src="images/sheep.png" width="150" alt="양"> <img src="images/wizard.png" width="150" alt="마법사"> <img src="images/mint.png" width="150" alt="민트">
</p>

오늘은 여우, 내일은 마법사. [상점](https://kkomi.co.kr/shop/)의 아이템은 지금 모두 무료예요. 몇 가지는 무료 회원가입이 필요해요.

## 시작하기

1. [내려받아](https://kkomi.co.kr/download/kkomi-Setup.exe) 설치해요.
2. AI를 골라요.
   - **무료로 쓰기:** [내 컴퓨터]를 고르면 그래픽 카드에 맞는 AI를 내려받아요(2.8~7GB). API 키는 필요 없어요.
   - **더 어려운 일 맡기기:** [Claude](https://platform.claude.com/settings/keys)나 [OpenAI](https://platform.openai.com/api-keys)의 API 키를 붙여 넣어요. 쓴 만큼의 요금은 그 회사에 직접 내요.
3. 말을 걸어 보거나, 연습용 영수증으로 첫 일을 시켜 보세요.

아직 코드 서명이 없어서 "Windows의 PC 보호" 창이 나올 수 있어요. 위 링크에서 받은 파일이라면 **추가 정보**를 누르고 **실행**을 눌러 주세요.

## 자주 묻는 질문

**오픈소스인가요?** 아니에요. 회사나 학교에서도 무료로 쓸 수 있지만, 소스 코드는 공개하지 않아요. 이 저장소는 소식과 질문, 의견을 나누는 곳이에요.

**API 키가 없어도 되나요?** 네. 내 컴퓨터에서 [llama.cpp](https://github.com/ggml-org/llama.cpp)로 Gemma 4를 돌려요. 그래픽 메모리가 8GB 이상이면 파일을 읽고, 정리하고, 고치는 일도 맡길 수 있어요. 그보다 작거나 그래픽 카드가 없으면 대화용 AI를 추천해요. 파일을 지우거나 프로그램을 실행하지는 못해요. 작은 AI라 틀릴 수 있으니 중요한 내용은 확인해 주세요.

**Ollama나 LM Studio도 연결할 수 있나요?** 네. 설정의 [직접 연결]에 주소를 넣으세요. OpenRouter처럼 OpenAI 방식을 지원하는 서버도 돼요. 도구 사용(tool calling)을 지원하는 모델이면 파일 일도 맡길 수 있어요.

**Mac이나 Linux에서도 되나요?** 아직은 Windows만 돼요.

**Anthropic이나 OpenAI에서 만들었나요?** 아니에요. 한 사람이 만드는 독립적인 앱이에요. 부족한 점이 있을 수 있고 AI도 실수하니, 중요한 파일은 따로 백업해 주세요.

**문제나 아이디어가 있나요?** [이슈로 남겨 주세요](https://github.com/k2omi/kkomi-desktop/issues). API 키나 개인 파일은 올리지 마세요.

---

꼬미가 마음에 들었다면 ⭐를 눌러 주세요. 다른 사람들이 꼬미를 찾는 데 도움이 돼요.

[이용 조건](https://kkomi.co.kr/shop/use) · [바뀐 점](https://github.com/k2omi/kkomi-releases/releases) · © 2026 kkomi
