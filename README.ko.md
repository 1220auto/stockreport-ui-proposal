# StockReport UI 디자인 제안 — 금융인공지능실무 팀 프로젝트

**한국어** | [日本語](README.md)

> **이 레포의 요점**
> - **담당**: 4인 팀 웹 서비스에서 UI 문제 분석과 디자인 제안서 작성 (HTML/CSS/JavaScript 목업 포함)
> - **문제 분석**: 첫 버전 코드(`expanded=True`, 단색 `st.bar_chart()` 등)를 근거로 문제 5가지를 정리하고, 필수 4개·권고 1개로 우선순위를 매김
> - **제안의 특징**: Streamlit에 그대로 넣을 수 있는 설정값까지 적고, LLM 병렬 처리가 전제인 기능에는 구현 조건을 붙임

금융인공지능실무(2026년 1학기, 4인 팀) 프로젝트 **StockReport**에서 프론트엔드 디자인을 맡아 작성한 **UI 디자인 제안서**를 정리한 레포다.

- 서비스 코드는 팀 레포에 있다: [Jeonghyun-Kang/StockReport](https://github.com/Jeonghyun-Kang/StockReport)
- **제안서 원본**은 태그 [`proposal-2026-06`](https://github.com/1220auto/stockreport-ui-proposal/tree/proposal-2026-06)에 수정 없이 남아 있다.
- 그 이후의 커밋(README, 이미지)은 모두 정리 작업이다. 정리는 **AI(Claude)와 함께** 진행했고, 커밋의 `Co-Authored-By: Claude` 표시가 그 기록이다. 제안서 원본 커밋에는 AI가 관여하지 않았다.

## 한눈에 보기

| 구분 | 내용 |
|---|---|
| 서비스 | 기업명·보유 비중·투자 성향·투자 기간을 입력하면, DART 사업보고서 RAG, 네이버 트렌드·뉴스, 과거 주가 반응(공시 후 5거래일), 성향별 투자 가이드 RAG를 LLM으로 묶어 **투자 참고 리포트**를 만드는 Streamlit 웹 서비스 (매수·매도 추천이 아닌 참고 정보) |
| 기간·인원 | 2026년 3~6월, 4명 |
| 내 역할 | **UI 문제 분석과 디자인 제안서 작성** (HTML/CSS/JavaScript 목업 포함) |
| 내가 하지 않은 것 | **앱 코드 작성.** 팀 레포 커밋 기록에 내 이름은 없다. 제안서를 코드로 직접 구현하지도 않았다 |
| 사용 기술 | 제안서: HTML, CSS, 바닐라 JavaScript / 서비스(팀): Python, Streamlit, OpenAI 호환 LLM, DART·네이버 API, yfinance |

## 레포 구성

```
├── design/
│   ├── design_doc.html        # 팔레트 3안 비교판
│   ├── design_doc_full.html   # 팔레트 A 확정판 (팀에 공유한 버전)
│   └── design_doc.pdf         # design_doc.html 인쇄본
└── docs/images/
    ├── proposal_screen_*.png  # design_doc_full.html의 화면 A·B·C 목업 렌더링
    ├── v1_*.png               # 6/5 첫 버전 화면 (팀 데모 영상 캡처)
    └── v2_*.png               # 6/12 UI 개편 후 화면 (팀 데모 영상 캡처)
```

HTML 파일은 내려받아 브라우저로 열면 목업의 아코디언 카드와 차트가 동작한다.

---

## 1. 문제 분석 (6/5 첫 버전 기준)

팀 레포 첫 커밋([`ed8a831`](https://github.com/Jeonghyun-Kang/StockReport/commit/ed8a8317230c886d10f8c0ffea3b0acd44256aff))의 `app.py`를 보고 다섯 가지 문제를 정리했다.

| 항목 | 당시 상태 (코드 위치) | 문제 |
|---|---|---|
| 경고 배너 | 제목 바로 아래 ([L49](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L49)) | 서비스를 써 보기 전에 면책 문구부터 보여 신뢰를 떨어뜨림 |
| 분석 결과 | 리스크·긍정 요인 expander 전부 `expanded=True` ([L179](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L179), [L193](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L193)) | 8개 섹션이 한꺼번에 펼쳐져 정보 과부하 |
| 주가 반응 차트 | `st.bar_chart()` 단색 ([L225](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L225)) | 상승·하락 구분과 평균선이 없어 핵심 차별점이 안 보임 |
| 행동 제안 | 텍스트로만 출력 | 사용자 상황(종목·비중·성향·기간)이 안 보여 맞춤형이라는 인식이 생기지 않음 |
| 사이드바 | 연동 상태 패널 항상 표시 ([L26](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L26)) | 개발자용 진단 화면이 사용자에게 노출됨 |

| 입력 화면 (경고 배너가 맨 위) | 리스크 섹션 (전부 펼침) | 주가 반응 차트 (단색) |
|---|---|---|
| <img src="docs/images/v1_input.png" width="280"> | <img src="docs/images/v1_expanded.png" width="280"> | <img src="docs/images/v1_chart.png" width="280"> |

## 2. 제안 내용

우선순위: ① 차트 교체(Plotly, 상승 #1D9E75 / 하락 #D85A30, 평균 점선) ② 경고 배너를 결과 최하단으로 ③ 분석 결과 기본 접힘 ④ 행동 제안 위에 상황 카드 4개 ⑤ (권고) 사이드바 최소화. 색은 3안 중 **A. 신뢰 블루**(#1565C0, 흰 바탕)를 권장했다.

| 화면 A — 포트폴리오 등록 | 화면 B — 분석 결과 (4단계 카드) | 화면 C — 행동 제안 |
|---|---|---|
| <img src="docs/images/proposal_screen_a.png" width="280"> | <img src="docs/images/proposal_screen_b.png" width="280"> | <img src="docs/images/proposal_screen_c.png" width="280"> |

> 목업 속 수치(표본 23건, 평균 +2.3%, 매출 79.1조 등)는 화면 구성을 보여주기 위한 **예시값**이며 실제 분석 결과가 아니다.

## 3. 팀 UI 개편과의 비교

제안서는 팀에 공유했고, 이후 팀원(GitHub ID `wm07070`)이 6/12에 [멀티페이지 UI 개편](https://github.com/Jeonghyun-Kang/StockReport/commit/467bd667326320e728a693b5efe715a1106dbc06)을 커밋했다. 제안서 PDF의 생성 시각은 2026-06-12 12:08(KST), 개편 커밋은 같은 날 21:35다. 다만 개편이 제안서를 어디까지 참고했는지는 기록이 없어서, 아래 표는 **결과만 비교**한다. 개편 후 코드는 팀 레포 최종 커밋 [`bba6fb7`](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py) 기준이다.

| 제안 | 6/5 첫 버전 | 6/12 개편 후 | 비교 |
|---|---|---|---|
| ① 차트: 상승·하락 색 구분 + 평균선 | 단색 `st.bar_chart` | HTML/CSS 막대, 상승 빨강 #F0454C / 하락 파랑 #3182F6, 0 기준 점선 ([L253](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L253)) | **같은 방향.** 색 체계(한국 증시식 빨강·파랑)와 평균선 없음은 다름 |
| ② 경고 배너를 최하단으로 | 상단 배너 + 하단 문구 | 상단 면책 박스 + 하단 문구 ([L221](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L221)) | 반영 안 됨 |
| ③ 분석 결과 기본 접힘 | expander 전부 펼침 | expander 대신 항상 펼쳐진 카드형 | **다른 방법.** 접지는 않고 카드로 정리 |
| ④ 상황 카드 (종목·비중·성향·기간) | 텍스트 한 줄 | 리포트 상단 칩 4개: 성향·기간·비중·비중 구간 ([L279](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L279)) | **같은 방향.** 위치(행동 제안 위 → 리포트 맨 위)와 형태(카드 → 칩)는 다름 |
| ⑤ 사이드바 최소화 | 연동 패널 항상 표시 | 연동 패널 코드 유지 ([L200](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L200)) | 반영 안 됨 |
| 색: 흰 바탕 + 파랑(#1565C0) | Streamlit 기본 | 흰 바탕 + #3182F6 ("토스 무드" 테마) | **같은 방향.** 색값은 다름 |
| 화면 분리 (결과 → 행동 제안) | 한 페이지 | 분석 / 리포트 2페이지 ([L455](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L455)) | **부분적으로 같은 방향.** 입력과 결과를 나눔 |
| 화면 A: 성향 카드형 선택, 진행 바, 다종목 등록 | 라디오 버튼, 기업 1개 | 라디오 버튼, 기업 1개 ([L397](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L397)) | 반영 안 됨 |
| 화면 C: 비중 3구간 비교표, 현재 구간 강조 | 없음 | 없음 (현재 구간은 칩 문구로만 표시) | 반영 안 됨 |

| 입력 화면 | 리포트 상단 (상황 칩) | 주가 반응 차트 (빨강·파랑) |
|---|---|---|
| <img src="docs/images/v2_input.png" width="280"> | <img src="docs/images/v2_report_top.png" width="280"> | <img src="docs/images/v2_chart.png" width="280"> |

## 4. 제안서의 특징과 한계

- **특징**: 문제마다 당시 코드 상태(`expanded=True`, `st.bar_chart()` 등)를 적고, 개선을 필수 4개와 권고 1개로 나눴다. Streamlit에 바로 넣을 수 있는 `config.toml` 테마 값을 함께 적었고, 다종목 동시 분석처럼 LLM 병렬 처리가 전제되는 기능에는 "순차 처리라면 로딩이 길어져 시연에 역효과"라는 구현 조건을 붙였다.
- **한계**: 결과물은 문서와 목업이고, 제안을 직접 구현하지는 않았다. 어떤 항목을 반영할지 팀과 합의한 기록이 없어서, 제안과 개편의 관계는 위처럼 결과 비교로만 보여줄 수 있다.

## 팀

| 이름 | 확인되는 기여 (팀 레포 커밋 기준) |
|---|---|
| 강동헌 | UI 문제 분석, 디자인 제안서 (이 레포) |
| 강정현 | 레포 생성, 첫 버전 코드 업로드, README·데모 영상 |
| 하민, 민규 | 팀원. 6/12 UI 개편·LLM 병렬화·캐싱 커밋의 작성자 `wm07070`은 커밋 이메일로 볼 때 둘 중 한 명으로 보인다 |

화면 캡처의 출처는 팀 레포의 데모 영상(`ai_finance_recording_video.mp4`, `ai_finance_demo.mp4`)이다.
