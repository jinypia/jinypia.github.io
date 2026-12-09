# 반짝 두뇌 놀이터 — 공식 사이트

무료 두뇌 놀이 9종과 게임별 공략 가이드를 제공하는 사이트입니다.
운영자: 황진용 ([@jinypia](https://github.com/jinypia)) · 문의: jinypia@gmail.com

- 사이트: https://jinypia.github.io
- 게임 앱: https://jinypia.github.io/simple-brain-games/
- 앱 소스: https://github.com/jinypia/simple-brain-games

## 구성

- `/` — 게임 9종 소개와 최근 가이드
- `/guide/` — 게임별 규칙·공략 가이드 (9편)
- `/about/` — 사이트 소개와 운영자 정보
- `/privacy/` — 개인정보처리방침 (localStorage·Google AdSense 쿠키 고지)
- `/contact/` — 문의

## 기술 스택

Jekyll 기반 정적 사이트로 GitHub Pages에서 빌드됩니다. 자체 레이아웃과 CSS만 사용하며
외부 테마·CDN에 의존하지 않습니다. `_data/games.yml`에서 게임 카드 목록을 관리합니다.

## 로컬에서 보기

```bash
bundle exec jekyll serve
```

## 라이선스

사이트의 글과 디자인은 © 2026 황진용입니다. 원래 이 저장소는
[barryclark/jekyll-now](https://github.com/barryclark/jekyll-now) 포크에서 시작했으며,
해당 테마의 MIT 라이선스 조건에 따라 원 저작물의 권리는 유지됩니다.
