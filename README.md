# Yeopjeon Hub · 엽전 허브

**Reconnecting Jeongneung Market with NFC Coins, Live Data, and AI**
Team Galaxy Store · Korea University — Kim Siwan, Kim Sungmo, Seo Musung, Yoon Dohyeon

An interactive project site for a proposal that turns a vacant cafe beside Jeongneung Market (Seoul) into a market hub:
live shop data, an NFC payment card shaped like a Joseon coin (₩10,000 → ₩11,500, +15%), and AI translation earphones.

정릉시장 앞 빈 카페를 시장 허브로 바꾸는 프로젝트의 소개 사이트입니다. 실시간 가게 정보, 상평통보 모양의 NFC 결제 카드(₩10,000 → ₩11,500, +15%), AI 통역 이어폰을 다룹니다.

## Features · 기능
- Live 3D model with walking people and passing cars (three.js) · 사람과 차가 움직이는 3D 모델
- Street, overview, inside, top and follow views; day / dusk · 거리·전경·내부·위에서·따라 걷기 시점, 낮/저녁
- 12 numbered features with explanations · 12개 장치 설명
- Exploded 3D view of the coin card · 엽전 카드 분해 3D
- English by default, Korean on a switch · 기본 영어, 한국어 전환

## Files · 파일 구성
```
index.html        page (HTML, CSS and JavaScript in one file)
models/hub_m.glb  3D hub model (meshopt-compressed)
models/hub_q.glb  fallback hub model without meshopt
models/coin.glb   coin card layers (meshopt-compressed)
models/coin_q.glb fallback coin model
```

## Run locally · 내 컴퓨터에서 보기
The 3D models load over HTTP, so open the page through a small local server, not by double-clicking the file.
3D 모델은 HTTP로 불러오므로 파일을 더블클릭하지 말고 간단한 로컬 서버로 여세요.
```
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy with GitHub Pages · 배포
Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save.
The site appears at `https://<username>.github.io/<repository>/` within a few minutes.

## Notes · 참고
- The conference and sponsors are a fictional setting for a course project. 학술대회와 후원사는 수업 과제를 위한 가상 설정입니다.
- The original floor plan is an AI-generated image provided for the assignment; the proposed plan, diagrams and 3D model were made by the team with AI assistance and Blender. 기존 평면도는 과제로 제공된 AI 생성 이미지이며, 제안 평면도·도식·3D 모델은 팀이 AI의 도움과 Blender로 만들었습니다.
- Shop details and amounts on the screens are sample data. 화면 속 가게 정보와 금액은 예시 데이터입니다.
- three.js is loaded from the jsDelivr CDN. three.js는 jsDelivr CDN에서 불러옵니다.
