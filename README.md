# 박시원

건국대학교 컴퓨터공학부 · AI·SW 마에스트로 17기

모바일과 웹에서 실제로 쓰이는 서비스를 만들고 운영합니다. AI 에이전트를 활용해 개발 과정을 설계하고, 반복되는 검토를 자동화합니다.

## 대표 프로젝트

### SHOEOUT · AI 댄스 연습 및 코칭 앱

안무 영상을 보며 연습하고, 촬영한 춤을 바탕으로 AI 코칭을 받는 앱입니다.

- 3인 팀에서 iOS·Android 앱 개발과 운영에 참여했습니다.
- 공통 기능 명세를 바탕으로 AI 에이전트가 두 플랫폼을 병렬로 개발하는 흐름을 설계했습니다.
- 명세에서 빠진 조건을 찾고, iOS와 Android의 구현 동작을 비교하는 검토 작업을 자동화했습니다.
- 팀 성과로 전 세계 누적 가입자 약 3,000명을 확보했습니다.

[공식 사이트](https://shoeout.dance/ko/) · [App Store](https://apps.apple.com/kr/app/shoeout/id6798658391) · [Google Play](https://play.google.com/store/apps/details?id=com.ozyoda.shoeout&hl=ko&gl=KR)

### Lymo · AI 가사 번역·해설 앱

곡의 가사를 번역하고 맥락을 풀어 주는 Android 앱입니다.

- 기획, 디자인, Android 앱, 백엔드를 혼자 맡아 Google Play에 출시했습니다.
- 곡 분석 요청을 받으면 Genkit과 Gemini로 가사 번역과 해설을 생성하는 이벤트 기반 워크플로를 구현했습니다.
- 모델의 출력을 코드로 검증하고, 생성된 결과를 Firebase Realtime Database를 통해 앱에 순차적으로 전달했습니다.

현재 신규 곡 분석 기능은 운영을 중단했습니다. [Google Play](https://play.google.com/store/apps/details?id=com.parkcool.lymoapp&hl=ko&gl=KR)

#### Lymo 개발일지

- [\[Lymo 개발일지 #3\] AI 환각 때려 잡기](https://parkcool.tistory.com/14)
- [\[Lymo 개발일지 #2\] Genkit + RTDB로 해석 실시간 스트리밍하기](https://parkcool.tistory.com/12)
- [\[Lymo 개발일지 #4\] React Native로 기기에서 재생 중인 미디어 세션 가로채기](https://parkcool.tistory.com/17)

## 기술 스택

- **언어** · TypeScript, JavaScript, Python
- **웹·모바일** · React, React Native, Expo
- **백엔드·AI** · Node.js, Firebase, Genkit, Gemini
- **개발 자동화** · Claude Code, Codex, GitHub Actions

[기술 블로그](https://parkcool.tistory.com/)
