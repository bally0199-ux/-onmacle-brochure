# 대표 키워드 5칸 인터랙티브 가이드

릴스 댓글 **‘키워드’** → DM·오픈채팅방 배포용 초보자 가이드 페이지입니다. 정적 HTML 파일 하나(`index.html`)로 동작하며, GitHub Pages에 그대로 올려 씁니다.

- **공개 URL**: https://bally0199-ux.github.io/-onmacle-brochure/dm-keyword-guide/
- **저장 위치**: `bally0199-ux/-onmacle-brochure` 저장소의 `dm-keyword-guide/` 폴더 (기존 GitHub Pages `main` / 루트에서 바로 배포됨)

## 파일

| 파일 | 용도 |
|---|---|
| `index.html` | 가이드 페이지 전체 (CSS·JS 포함, 외부 리소스 없음) |
| `README.md` | 배포·추적 설정·노션 임베드 안내 (이 문서) |

## 페이지 구성

1. **히어로** — “경쟁사 10곳 키워드, 그대로 베끼지 마세요” + 청화백 기존 5칸 → 추천 5칸 전/후 비교 배지(중복 제거 · 상황·목적 · 시즌성 배치) + 바로 시작하기 버튼
2. **3단계 가이드** — 스크롤 연동 등장 애니메이션 (IntersectionObserver, `prefers-reduced-motion` 존중)
3. **5칸 황금 공식** — `업체명 + 업종 + 대표 키워드` 원칙, 업종 카테고리 중복어 제외, 채울 5칸 재료 5가지, 업종별 예시 표(음식점·카페·미용실), 병·의원 예외(건강보험심사평가원 ‘우리병원 검색 키워드’ 최대 30개), 주의 표현(공식 검수), 수정 경로
4. **7칸 만능 프롬프트 빌더** — 바로 위에 **네이버 검색광고 API 연동 필수 안내 박스**. 업종 프리셋 4개, 빈칸 직접 수정 → 완성 프롬프트 실시간 반영, 원클릭 전체 복사 + 토스트
5. **실측 비교** — 청화백 기존 5칸 vs 추천 5칸 전/후 비교(중복 제거 · 상황·목적 · 시즌성 배치), 개별 키워드 월간 검색량(참고 지표), 칸별 교체 사유, 해돋이 시즌 분리 토글. 5칸 합산 검색량 비교는 사용하지 않습니다.
6. **5칸 황금 공식 4원칙** — 아코디언 카드
7. **하단 CTA** — 오픈채팅방 입장 버튼(`https://open.kakao.com/o/gg2b9Pei`, 참여코드 1234), 스위치 클럽 1기 상세페이지 버튼(`https://onmacle.liveklass.com/classes/329036`), 실측 데이터 기반

## Microsoft Clarity 프로젝트 ID 붙이는 방법 (3줄)

1. https://clarity.microsoft.com 에서 **New project** → 사이트 이름·URL(`https://bally0199-ux.github.io/-onmacle-brochure/dm-keyword-guide/`) 입력 → **프로젝트 ID** 복사
2. `index.html` 맨 위 `<head>` 안의 아래 줄, 따옴표 안에 복사한 ID를 붙여넣기
   ```js
   const CLARITY_PROJECT_ID = "";   // ← 예: "abc123def4"
   ```
3. 커밋·푸시 → 1~2분 뒤 Clarity 대시보드에서 확인 (ID가 비어 있으면 스크립트를 불러오지 않고 조용히 건너뜁니다. ID만 넣으면 즉시 작동)

> (선택) GA4도 함께 쓰려면 바로 아래 `const GA4_MEASUREMENT_ID = "";` 에 `"G-XXXXXXXXXX"` 를 넣으면 됩니다.

## 노션 `/embed` 에 넣기

노션 페이지에서 `/embed` 를 입력하고 아래 URL을 그대로 붙여 넣으면 페이지 높이에 맞춰 표시됩니다(노션 임베드 블록은 보통 가로 100%·세로 조절 가능).

```
https://bally0199-ux.github.io/-onmacle-brochure/dm-keyword-guide/
```

- 노션 임베드 안에서 스크롤이 잘리면 블록 아래쪽 핸들을 끌어 높이를 늘리거나, 노션 대신 **링크를 텍스트로** 보내는 편이 모바일에서 더 안정적입니다.
- 모바일 우선(390px) 레이아웃이라 노션 모바일 앱의 임베드에서도 가로 스크롤 없이 표시됩니다.

## 이벤트 추적 (`data-track`)

모든 주요 버튼·프리셋·탭·복사 버튼에 `data-track="..."` 속성이 붙어 있습니다.

- **기록 위치**: `clarity('event', 이름)` (Clarity 연결 시) + `window.__analyticsQueue` (로컬 큐, 브라우저 콘솔에서 확인 가능)
- **이벤트 이름**
  - `hero_start`, `step1_formula`, `step1_builder`, `step2_builder`, `step3_proof`
  - `preset_food`, `preset_cafe`, `preset_salon`, `preset_clinic`
  - `copy_prompt` (클릭), `copy_prompt_done` (복사 성공 시 · preset·length 포함)
  - `proof_view` (실측 비교 섹션 도달)
  - `season_toggle`, `principle_1` ~ `principle_4`
  - `cta_openchat` (사장님 AI 레시피방 오픈채팅방), `cta_switchclub` (스위치 클럽 1기 상세)
  - `cta_builder`, `cta_top`
  - `scroll_25`, `scroll_50`, `scroll_75`, `scroll_100` (스크롤 깊이 도달 시 1회)
- Clarity에서 직접 보는 것: 히트맵, 스크롤맵, 세션 리플레이(모바일 포함)

## 로컬에서 확인

```bash
cd exports/dm-keyword-guide
python3 -m http.server 8080
# http://localhost:8080
```

## 금지어 점검

배포 전 `index.html`·`README.md` 전체에서 내부 금지어 7종(과장·보장 표현, 운영 매장 수, 내부 코드·링크)이 0건인지 정규식으로 확인합니다. 2026-12-30 배포 시점 0건을 확인했습니다.

## 수치 출처

월간 검색량은 네이버 검색광고 API 최근 한 달 기준(PC+모바일 합계)이며, 2026-12-30 실측값입니다. 대표 키워드는 순위를 보장하지 않습니다.
