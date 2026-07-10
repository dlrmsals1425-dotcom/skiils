---
name: educational-webtoon
description: Creates educational webtoons (교육용 웹툰) that teach a concept, historical event, or story through a short comic — as a single self-contained HTML file with hand-drawn SVG panels, speech bubbles, and captions. No external image-generation API required, so it works in any coding agent that can write files (Claude Code, Cursor, Copilot CLI, etc.). Use this skill whenever the user asks to turn a topic into a webtoon, comic, 만화, or 카드뉴스-style visual story for learners — e.g. "이 개념을 웹툰으로 만들어줘", "역사 사건을 만화로 설명해줘", "학생들이 이해하기 쉽게 웹툰 만들어줘", or any request to explain something visually and sequentially for students. Also trigger when the user wants a comic-strip explainer even if they don't say the word "webtoon" (e.g. "이걸 만화 형식으로 보여줘", "스토리 형식으로 설명하는 자료 만들어줘").
---

# 교육용 웹툰 제작 (Educational Webtoon)

하나의 개념·사건·이야기를 짧은 웹툰(컷툰) 형식으로 풀어내는 스킬입니다. 결과물은
외부 이미지 생성 API 없이, **SVG로 직접 그린 그림 + HTML/CSS 레이아웃**으로 만드는
단일 HTML 파일입니다. 코드(SVG, HTML, CSS)만 작성할 수 있으면 되므로 어떤 코딩
에이전트에서도 그대로 동작합니다.

## 왜 이 방식인가

이미지 생성 API에 의존하면 에이전트나 환경에 따라 사용 가능 여부가 갈리고, 결과의
일관성도 보장하기 어렵습니다. 반면 SVG는 텍스트로 작성하는 벡터 그래픽이라 어떤
에이전트든 "코드를 쓸 수 있다"는 능력만으로 그릴 수 있고, 브라우저만 있으면 바로
확인할 수 있습니다. 대신 그림 실력이 아니라 **연출력(구도, 표정, 색, 말풍선 배치)**
으로 승부해야 합니다 — 자세한 요령은 `references/svg-character-guide.md`를 참고하세요.

## 작업 순서

### 1단계 — 주제와 조건 확정

사용자 요청에서 아래 정보를 최대한 파악하고, 빠진 부분만 짧게 물어보세요. 매번
모든 걸 되묻지 말고, 합리적인 기본값으로 채우고 결과를 보여준 뒤 조정받는 편이
더 빠릅니다.

- **핵심 개념/메시지**: 이 웹툰이 끝났을 때 독자가 무엇을 이해해야 하는가? 웹툰 한
  편에 메시지 하나만 담으세요. 욕심내서 여러 개념을 넣으면 산만해지고 학습 효과가
  떨어집니다.
- **대상 독자**: 기본값은 중고등학생. 초등학생이면 어휘를 더 쉽게, 문장을 더
  짧게, 그림을 더 단순하고 크게. 대학생/성인이면 정보 밀도를 높여도 됩니다.
- **분량**: 기본값은 6~10컷. 개념이 단순하면 6컷 근처, 인과관계나 여러 단계가
  있으면 10컷 근처로.
- **캐릭터**: 보통 선생님/학생, 또는 두 명의 또래 캐릭터가 대화하며 개념을 풀어가는
  구성이 학습 효과가 좋습니다 (한쪽이 질문하면 다른 쪽이 설명). 의인화된 캐릭터
  (세포, 분자, 역사적 인물 등)도 좋은 선택입니다.

### 2단계 — 스토리보드(콘티) 작성

그림을 그리기 전에 반드시 컷별 콘티를 먼저 텍스트로 작성하세요. 이 단계를
건너뛰고 바로 SVG를 그리면 이야기 흐름이 끊기거나 컷마다 정보량이 들쭉날쭉해집니다.

`references/storyboard-guide.md`에 기승전결 구조와 컷 배분 요령이 있습니다. 각 컷마다
다음을 정의합니다:

1. 장면 설명 (배경, 등장인물의 위치와 행동)
2. 캐릭터 표정/포즈 (감정이 드러나야 그림에 생기가 생깁니다)
3. 대사 또는 내레이션 (한 컷에 대사는 1~2줄을 넘기지 않기 — 웹툰은 읽는 게 아니라
   보는 매체입니다)

콘티를 사용자에게 먼저 보여주고 확인받는 것도 좋은 방법입니다. 특히 교육 내용의
정확성은 그림보다 텍스트 단계에서 검증하는 게 훨씬 쉽습니다.

### 3단계 — 캐릭터 일관성 확보

같은 캐릭터가 컷마다 다르게 생기면 몰입이 깨집니다. 컷을 그리기 전에 캐릭터별로
"이름표"를 만드세요: 머리 모양/색, 옷 색, 얼굴 비율을 컷마다 재사용할 수 있는
간단한 SVG 스니펫으로 고정합니다. `references/svg-character-guide.md`의 단순 도형
기반 캐릭터 만드는 법과 표정 변형 패턴을 따르세요.

### 4단계 — SVG 컷 그리기

`assets/template.html`을 복사해서 시작하세요. 이 템플릿에는:

- 웹툰 세로 스크롤 레이아웃 (컷이 위에서 아래로 이어지는 세로형 — 모바일 웹툰 방식)
- 말풍선(대사), 내레이션 박스, 컷 번호 스타일이 이미 CSS로 정의되어 있음
- 예시 컷 2개 (그대로 컷 개수만큼 복제해서 내용을 바꾸면 됨)

각 `<div class="panel">` 안에 배경 SVG + 캐릭터 SVG + 말풍선을 넣습니다. 배경은
컷마다 새로 그리지 말고, 장소가 같으면 재사용하고 소품만 바꾸는 식으로 효율화하세요.

### 5단계 — 조립 및 검토

모든 컷을 하나의 HTML 파일에 순서대로 배치한 뒤, 아래를 스스로 점검하세요:

- [ ] 첫 컷만 봐도 무슨 이야기인지 궁금증이 생기는가 (도입이 밋밋하면 안 됨)
- [ ] 컷 사이 정보량이 고르게 분배되어 있는가 (한 컷에 정보 몰림 금지)
- [ ] 마지막 컷에 핵심 메시지가 한 번 더 요약되는가
- [ ] 같은 캐릭터가 컷마다 동일하게 그려졌는가 (색, 비율)
- [ ] 브라우저에서 실제로 열어 스크롤이 자연스러운지, 텍스트가 잘리지 않는지 확인
      (가능하면 실제로 파일을 열어보거나 스크린샷으로 확인)

결과물은 사용자가 요청한 위치에 `<주제>-webtoon.html` 형식으로 저장하세요.

## 참고 자료

- `references/storyboard-guide.md` — 콘티 작성법, 기승전결 컷 배분, 학년별 어휘 톤
- `references/svg-character-guide.md` — 단순 도형 기반 캐릭터/표정 SVG 그리는 법
- `assets/template.html` — 그대로 복사해서 쓰는 웹툰 HTML 템플릿 (컷 레이아웃, 말풍선 CSS 포함)
