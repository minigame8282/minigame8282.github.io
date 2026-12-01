# 생각을 없애는 도트 오락실 · MIND-OFF DOT ARCADE

파스텔 도트 미니게임 6종을 한 페이지에 모은 GitHub Pages 사이트입니다.

- 배포 주소: <https://minigame8282.github.io/>
- 게임
  - `games/taekwondo-break.html` — 🥋 태권도 격파 (맨 위 NEW 카드)
  - `games/scarf-uncle.html` — 🧣 남대문 스카프 아저씨
  - `games/fortune-cookie.html` — 🥠 촌철살인 포춘 쿠키
  - `games/ear-cleaning.html` — 👂 이비인후과 귀청소
  - `games/shoe-warehouse.html` — 👟 창고 신발 100개 짝 맞추기
  - `games/thought-pop.html` — ☁️ 고민 구름 뿅뿅 터트리기
- 썸네일: `assets/taekwondo.png`, `assets/scarf.png`, `assets/fortune.png`, `assets/ear.png`, `assets/shoes.png`, `assets/thought.png` (게임 캡처, 9:19.5 → 카드에서 3:4 상단 크롭), `assets/cover.png` (공유용 1200×630)
- 폰트는 `assets/fonts.css`에 Galmuri 픽셀 폰트를 base64로 넣어 두어 오프라인에서도 동일하게 보입니다.
  - 제목(h1)만 Galmuri11 픽셀 폰트를 쓰고, 본문·설명·버튼·안내 문구는 시스템 산세리프 굵은 글씨로 표시해 모바일에서도 또렷하게 읽히도록 했습니다.

## 로컬에서 보기

정적 사이트라서 그냥 `index.html`을 열어도 되고, 로컬 서버로 열려면:

```sh
python3 -m http.server 8000
# http://localhost:8000
```

## 배포

`main` 브랜치 루트(`/`)를 GitHub Pages 소스로 사용합니다. `.nojekyll`이 있어 Jekyll 빌드 없이 파일이 그대로 서빙됩니다.
