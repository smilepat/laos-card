# laos-card

라오스 어린이에게 보내는 성탄 카드 (HTML 한 장).

- `index.html` 을 브라우저로 열면 된다. 웹 주소: https://smilepat.github.io/laos-card/ 따로 설치할 것이 없다.
- 1장: 라오어 인사 + 한국어 메시지 / 2장: 쉬운 영어 메시지
- 산타 썰매 그림, 눈 내리는 효과
- 카드를 누르면: 썰매 방울 → 인사말 읽기(브라우저 음성) → 징글벨
- 밑줄 칸에 이름을 적을 수 있고, **인쇄하기** 로 A5 가로 두 장을 뽑는다 (인쇄 설정에서 배경 그래픽 켜기)

## 알아 둘 점
- 글꼴은 Google Fonts 에서 불러오므로 인터넷이 필요하다.
- 라오어 인사는 기기 음성 대신 `audio/*.mp3` 를 튼다. Microsoft 라오어 음성(lo-LA-KeomanyNeural, 속도 -15%)으로 `edge-tts` 를 써서 만들었고, 원문은 `audio/src/*.txt` 에 있다.
  다시 만들기: `python -m edge_tts --voice lo-LA-KeomanyNeural --rate=-15% --file audio/src/lo-merry.txt --write-media audio/lo-merry.mp3`
- 한국어·영어 인사는 기기에 있는 브라우저 음성으로 읽으므로 기기마다 목소리가 다르다.
- 라오어 철자는 인쇄 전에 현지 분께 확인받는다.
