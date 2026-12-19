# HANDOFF — laos-card (2026-12-19)

라오스 어린이에게 보내는 성탄 카드. HTML 한 장, 빌드 없음.

- 레포: https://github.com/smilepat/laos-card (공개)
- 카드 링크(GitHub Pages, main 루트): https://smilepat.github.io/laos-card/
- 로컬 폴더: `C:\Users\eltko\christmas-card-laos`
- main 에 푸시하면 1~2분 뒤 같은 링크에 반영된다.

## 지금 상태 (끝난 것)
1. 카드 두 장 (`index.html`)
   - 1장: 라오어 인사 + 한국어 메시지 + 라오어 새해 인사
   - 2장: 쉬운 영어 메시지
   - 밑줄 칸에 받는 사람·보내는 사람 이름 입력 (contenteditable)
2. 그림: 순록이 끄는 산타 썰매(위), 작은 트리(오른쪽 아래), 별 장식 — 모두 인라인 SVG
3. 눈 내리는 효과: 카드당 34개, 연한 하늘색(바탕이 크림색이라 흰 눈은 안 보임)
4. 누르면 소리: 썰매 방울 → 인사말 읽기 → 징글벨(Web Audio 로 직접 합성, 소리 파일 없음)
   - 한국어·영어: 브라우저 음성(speechSynthesis), 속도 0.9
   - 라오어: `audio/lo-merry.mp3`, `audio/lo-newyear.mp3` (edge-tts, lo-LA-KeomanyNeural, -15%)
   - 빈 이름 칸은 "친구" / "friend" 로 읽고, 영어 보내는 사람 칸이 비면 생략
   - 아이폰 대비: 누르는 순간 mp3 를 소리 없이 한 번 틀었다 멈춤(unlockAudio)
5. 인쇄: A5 가로 두 장. 안내 문구·눈은 인쇄에서 빠짐. 인쇄 설정에서 "배경 그래픽" 켜야 색이 나옴

## 확인한 것 / 못 한 것
- 확인: 로컬 서버 + Playwright 로 두 장의 소리 순서(라오어 파일 → 브라우저 음성 → 징글벨), mp3 두 개 200, Pages 에서 mp3 열림
- 못 함: 실제 귀로 듣기, 실제 휴대폰(특히 아이폰) 확인, 인쇄 미리보기에서 글 넘침 확인
- 콘솔 오류: favicon.ico 404 (무해). 헤드리스 브라우저의 오디오 재생 실패는 시험 환경 탓

## 남은 일 (사용자 결정·확인)
- 라오어 철자·발음을 라오어 아는 분께 확인
- 실제 휴대폰에서 소리 확인 (무음 모드면 안 남)
- 인쇄 미리보기로 A5 두 장에 글이 넘치지 않는지 확인
- 원하면: 라오어 인사를 사람 목소리 녹음으로 바꾸기 → mp3 를 같은 이름으로 `audio/` 에 덮어쓰면 됨

## 다시 만들기 / 고치기
- 라오어 mp3 다시 만들기 (edge-tts 는 `python -m pip install --user edge-tts`):
  `python -m edge_tts --voice lo-LA-KeomanyNeural --rate=-15% --file audio/src/lo-merry.txt --write-media audio/lo-merry.mp3`
  (lo-newyear 도 같은 방식. 남성 목소리는 lo-LA-ChanthavongNeural)
- 라오어 문장을 바꾸면 `index.html` 안 `laoAudio` 의 키(화면 글과 똑같아야 함)와 mp3 를 함께 바꾼다
- 로컬 시험: `python -m http.server 8765` 후 http://127.0.0.1:8765/ (file:// 로는 Playwright 접근 불가)
