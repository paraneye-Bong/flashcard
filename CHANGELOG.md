# 플래시카드 버전 이력 (CHANGELOG)

버전별 실행 HTML 파일은 `versions/` 폴더에 스냅샷으로 보관하며, 최신 배포 버전은 GitHub Pages 기본 진입점인 루트 `index.html`에 동기화합니다.

---

## v3.0.3 (2026-12-02) — 갤럭시 폴드 펼친 화면·태블릿 반응형 레이아웃 개선
* **파일**: `versions/flashcard_v3.0.3.html` (루트 `index.html` 동일)
* **폴드 펼친 화면 카드 높이 최적화**: `max-height: 650px`에서 카드가 `325px`로 급격히 줄어들던 규칙을 `height: min(492px, calc(100dvh - 170px))`로 개선하고, 키보드 팝업용 컴팩트 축소는 `max-height: 520px` 이하로 조정
* **단어 상단 잘림 원천 방지**: `.word-section`의 flex 중앙 정렬 오버플로우로 첫 글자 상단이 잘리던 문제를 `::before`/`::after` 안전 중앙 정렬로 수정
* **터치 기기 단축키 안내 숨김**: 가로 폭(`600px`) 대신 터치 포인터(`hover: none, pointer: coarse`) 기준으로 `PC 단축키` 문구를 숨겨 폴드 펼친 화면에서도 깔끔하게 표시

---

## v3.0.2 (2026-12-01) — 카드 뒷면 한글 뜻 제거 및 예문 한글 해석 블러 토글 추가
* **파일**: `versions/flashcard_v3.0.2.html` (루트 `index.html` 동일)
* **뒷면 상단 한글 뜻 제거**: 단어(`🔤`) 우선 학습 시 정답이 미리 노출되지 않도록 카드 뒷면 단어 위의 작은 한글 뜻(`#back-meaning-mini`) 제거
* **예문 한글 해석 블러 토글**: 예문 아래에 블러 처리된 한글 해석(`#example-ko-box`)을 추가해 탭/클릭 시 `해석 보기 ↔ 숨기기` 전환 (카드 뒤집힘 방지, 예문 TTS는 원어만 재생)
* **시트 호환성**: 기존 GAS 재배포 없이 `example` 셀에 `원어 예문 | 한글 해석`(또는 줄바꿈)으로 입력하면 자동 분리되며, 별도 `exampleMeaning` 컬럼도 함께 지원 (`gas/Code.gs` 반영)

---

## v3.0.1 (2026-12-01) — 카드 앞면 렌더링·세션 셔플·언어 버튼 버그 수정
* **파일**: `versions/flashcard_v3.0.1.html` (루트 `index.html` 동일)
* **카드 앞면 높이 0 버그 수정**: `.card-front`에서 `.card-face`의 `position: absolute`를 덮어쓰던 `position: relative`를 제거하고 `width/height: 100%`, `transform: rotateY(0deg)`를 명시해 이미지·오버레이·텍스트 카드 앞면이 정상 표시되도록 수정
* **오늘 복습(`due`) 세션 고정 순서 버그 수정**: 복습일 미지정/당일 복습 단어들이 매번 같은 순서로 뽑히던 문제를 그룹별 가중치 랜덤 셔플로 개선하고, `🔄 새 세션` 시 직전 첫 카드 반복 방지
* **Windows 국기 이모지 중복 표시 개선**: 상단 언어 버튼의 `TW TW ▼` / `ES ES ▼` 겹침을 테마 색상 도트 + 언어 코드(`● TW ▼`)로 정리

---

## v3.0.0 (2026-12-01) — 다국어 통합 & 경량 SRS 아키텍처 전면 개편
* **파일**: `versions/flashcard_v3.0.0.html` (루트 `index.html` 동일)
* **통합 다국어 구조**:
  * 단일 구글 스프레드시트(`Flashcard_DB`: `Config`, `TW`, `ES` 탭) + 단일 GAS(`gas/Code.gs`) 연동
  * `Config` 탭 기반 언어 전환 및 언어별 포인트 컬러 자동 적용 (일관된 밝은 라이트 테마, 다크 모드 없음)
* **보안 (PIN 인증)**:
  * GitHub Public 저장소 환경에서도 시트 데이터를 보호하기 위해 GAS 스크립트 속성(`FLASHCARD_PIN`) + `POST` 본문 PIN 검증 적용
  * 기기별 최초 1회 입력 후 `localStorage` 유지, GAS 미연결 상태에서도 확인 가능한 샘플 미리보기 모드 포함
* **카드 UI 이원화 & 오버레이**:
  * `img/{imageKey}` 공용 이미지 지원(`.jpg` → `.webp` → `.png` 자동 탐색) + 이미지 하단 그라데이션 한글 뜻 오버레이(`#front-meaning-overlay`)
  * 이미지 없는 동사·형용사·추상어·문장용 정식 텍스트 카드 앞면 디자인 및 긴 문장 폰트 자동 축소
* **경량 SRS & 탐색**:
  * 숙련도(`Lv.1~5`)에 따른 복습 예정일(`nextReview`: +1/+3/+7/+14/+30일) 자동 계산 및 15장 세션 우선 추출
  * 학습 범위 바텀시트(상태·유형·주제 조합) + 단어 빠른 검색(`🔍`)
* **TTS 안정화 & PC 지원**:
  * `selectBestVoice`로 OS 고품질 보이스 우선 매칭, 대만어(`zh-TW`) 본토 혼입 방어, 스페인어 억양(`es-ES`/`es-MX`) 선택, 미지원 기기 시 퀴즈 `발음→뜻` 자동 제외
  * PC 키보드 단축키 지원 (`Space`, `←`/`→`, `Home`, `S`, `0~5`)
* **추후 버전(v3.1+) 대비**:
  * 오답 노트용 `wrongCount`·`lastWrongAt` 자동 기록, `quizQuestionCount` 설정 분리, `#front-meaning-overlay` 독립 레이어화
