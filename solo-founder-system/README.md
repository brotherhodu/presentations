# 1인 창업자의 AI-Native 빌드 시스템

> 작성: 2026-05-05 · 발표자: brotherhodu
> Slug: `solo-founder-system`

## 발표 컨텍스트

1인 창업자가 만들고 있는 **두 자아 · 네 역할** 인프라를 외부에 설명할 때 쓰는 슬라이드. 발표 시간 약 10-15분 추정.

### 핵심 메시지
1. AI-Native 시대의 압축비가 모든 결정을 다시 쓴다.
2. 사용자는 **Founder 자아**(회사·전략)와 **PM 자아**(한 product)를 분리해 작업한다.
3. workspace 구조가 그 분리를 지지한다 — `ideas/`·`projects/`·`second-brain/`·`.claude/`.
4. 회사는 4직무 — Product Builder × 2 + Ops Engineer × 1 + Sales Hacker × 1 — 으로 lean하게.
5. 직무 head들을 **subagent**로 점진적으로 채용. 첫 agent는 `cofounder-pb`.

## 구조

- `index.html` — **단일 파일**. 슬라이드 콘텐츠 인라인 (markdown은 `<textarea data-template>` 안). 편집도 여기서.
- `README.md` — 이 파일.

## Preview

### 🌐 Live (GitHub Pages)
https://brotherhodu.github.io/presentations/solo-founder-system/

별도 public repo [`brotherhodu/presentations`](https://github.com/brotherhodu/presentations)에 publish됨. workspace 본체는 private 유지. 슬라이드 수정 후 publish 갱신은:

```bash
git subtree push --prefix second-brain/presentation presentations main
```

(workspace 루트에서 실행. 1-2분 후 GitHub Pages가 자동 rebuild.)

### 💻 로컬 (오프라인)
```bash
open /Users/namdong-ug/Desktop/projects/workspace/second-brain/presentation/solo-founder-system/index.html
```

또는 Finder에서 `index.html` 더블클릭. 외부 server 필요 없음 (CDN만 인터넷 필요).

reveal.js 단축키:
- `→` `←` 다음/이전 슬라이드
- `↓` `↑` 같은 섹션 안의 sub-slide
- `S` 스피커 노트 창
- `F` 풀스크린
- `Esc` 슬라이드 overview

## 슬라이드 편집

`index.html` 안의 `<textarea data-template>` ~ `</textarea>` 사이가 슬라이드 콘텐츠.
- 슬라이드 구분: 빈 줄 사이에 `---` 한 줄 (수평 — 다음 섹션)
- 같은 섹션 안 sub-slide: `----` 네 개 (수직)
- 스피커 노트: `Note:` 다음 줄에 작성 (`S` 키로 노트 창)

저장 후 브라우저 새로고침하면 즉시 반영.

## 변경 이력

| 날짜 | 변경 |
|---|---|
| 2026-05-05 | 초안 작성. 9개 섹션 (Premise → 두 자아 → Product 파트 → Company 파트 → ETHOS → gstack → 현황 → 마무리) |
| 2026-05-05 | 단일 파일 양식으로 단순화 — slides.md를 index.html에 인라인. 더블클릭으로 작동 (HTTP server 불필요). |

## TODO

- [ ] 실제 product 스크린샷 1-2개 추가 (apptech-hub, todo)
- [ ] 발표 시간에 맞춰 슬라이드 분량 조정
- [ ] 발표자 introduction 슬라이드 보강 (필요 시)
- [ ] 배포 방식 결정 (GitHub Pages `/docs` source vs gh-pages 브랜치 vs 로컬만)
