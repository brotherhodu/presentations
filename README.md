# 📊 Presentation — 발표·설명 자료 아카이브

`second-brain`에서 발전된 생각·전략을 외부에 보여줄 때 쓰는 정적 사이트(reveal.js)들.

## 📌 구조 원칙

- **slug별 디렉토리**: `solo-founder-system/` 처럼 한 발표자료 = 한 폴더.
- **3개 파일 양식**:
  - `index.html` — reveal.js boilerplate (거의 안 바뀜)
  - `slides.md` — 실제 콘텐츠 (편집 대상)
  - `README.md` — 발표 정보 (제목, 작성일, 발표 컨텍스트, 변경 이력)
- **발표 톤은 1인칭 / 회사 톤** — 사용자 본인이 발표자.
- ETHOS의 "Voice 보호" 룰 — 한국어 GPT-tic 어휘 금지.

## 🛠️ 작성·갱신

`/presentation` 스킬로:
- 신규: `/presentation` → 인자 없이 호출 → 신규 옵션
- 갱신: `/presentation <slug>` → 해당 슬라이드 갱신

자세한 워크플로는 `workspace/.claude/skills/presentation/SKILL.md`.

## 👀 로컬 Preview

```bash
cd second-brain/presentation/<slug>
python3 -m http.server 8000
# 브라우저: http://localhost:8000
```

reveal.js의 외부 markdown 로딩은 `file://`에서 CORS로 막히니 HTTP 서버 필수.

## 🚀 배포 (옵션)

GitHub Pages 3가지 방식 — `/presentation` 스킬의 5단계 참고. workspace repo가 private이면 GitHub Pro 이상 필요.

## 📑 인덱스

| 발표 | 작성일 | 🌐 Live | 💻 로컬 |
|---|---|---|---|
| [1인 창업자의 AI-Native 빌드 시스템](./solo-founder-system/) | 2026-05-05 | [브라우저에서 열기](https://brotherhodu.github.io/presentations/solo-founder-system/) | `open second-brain/presentation/solo-founder-system/index.html` |

- **Live**: 별도 public repo [`brotherhodu/presentations`](https://github.com/brotherhodu/presentations)로 publish됨.
- **로컬**: workspace 루트에서 명령 실행, 또는 Finder에서 해당 `index.html` 더블클릭.

## 🔄 Publish 갱신 (슬라이드 수정 후)

```bash
git subtree push --prefix second-brain/presentation presentations main
```

workspace 루트에서 실행. `second-brain/presentation/` 디렉토리만 분리해서 별도 repo의 main 브랜치로 push. GitHub Pages가 1-2분 후 자동 rebuild.
