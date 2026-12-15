# 2027 Planner Generator — 웹툴 1호 (+ 2호 수록)

**Live: https://kimbongseop0610.github.io/2027-planner-generator/** · 배포: GitHub Pages(`main` / root), 0원
**2호: https://kimbongseop0610.github.io/2027-planner-generator/budget-calculator/** (`budget-calculator/index.html`)

무료 온라인 **2027 습관 트래커 & 주간 플래너 커스텀 생성기**. 방문자가 브라우저에서 월·습관·주 시작일·용지를 고르면
A4/US Letter 인쇄용 페이지가 즉시 만들어지고, `Print / Save as PDF`로 저장할 수 있습니다.
수익은 두 갈래입니다 — ① 하단 Gumroad $6 업셀(전체 20쪽 번들), ② Google AdSense 슬롯 3개.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 단일 파일 앱(HTML+CSS+JS 인라인, 외부 의존성 0). 이 파일 하나만 올리면 동작합니다. |
| `budget-calculator/index.html` | **웹툴 2호** — 2027 50/30/20 예산·저축목표 계산기(단일 파일, 같은 방식으로 배포됨) |
| `README.md` | 이 문서. 배포·애드센스·SEO 설정 안내 |

## 웹툴 2호 — 50/30/20 Budget & Savings Calculator

`/budget-calculator/` 하위 폴더에 단일 HTML로 들어 있습니다. 루트 페이지 헤더·본문·푸터와 서로 링크되어 있습니다.

- 월 실수령액 → 50%(필수지출)·30%(자유소비)·20%(저축) 자동 계산, 하루 환산액, 세부 14개 카테고리 배분(비율을 바꾸면 함께 스케일)
- 저축 목표 시뮬레이터: 이미 모은 돈 + 연 수익률(월 복리)로 도달 개월 수와 도달 예상 월 계산, "저축 5%p 더" 비교 제공
- 요약 복사 / 1장 인쇄 시트 / 초기화, 값은 `localStorage`에만 저장
- 언어 7종, 통화 14종(언어에 맞는 통화·기본 금액 자동 선택)
- AdSense 슬롯 3개 — `budget-calculator/index.html` 하단 `ADS` 객체에 같은 방식으로 ID를 넣으면 켜집니다(`?ads=preview`로 자리 확인)
- 업셀: `https://rosybloom01.gumroad.com/l/2027-notion-life-finance-os` ($15 노션 템플릿)
- `budget-calculator/budget-preview.png` — `og:image`용 1200×630 실제 화면 캡처

## 배포 (0원)

정적 파일 하나라 어디든 무료로 올라갑니다.

1. **Netlify Drop** — https://app.netlify.com/drop 에 이 폴더를 끌어다 놓으면 끝. 계정만 있으면 `*.netlify.app` URL이 바로 나옵니다.
2. **GitHub Pages** — 저장소에 `index.html`을 올리고 Settings → Pages → Branch `main` / `/root` 저장.
3. **Cloudflare Pages** — 저장소 연결 후 빌드 명령 없이 배포.

배포 후 할 일:
- `index.html`의 `<title>`/`<meta name="description">`은 이미 영어 SEO 문구로 채워져 있습니다. 도메인이 정해지면 `<link rel="canonical">`를 추가하세요.
- `pipeline-30d/assets/pins/pin-04-free-generator.png` 핀에 이 URL을 연결해 게시하면 무료 트래픽 → Gumroad 유입 경로가 완성됩니다.

## AdSense 켜기

`index.html` 하단 스크립트의 `ADS` 객체만 채우면 됩니다.

```js
var ADS = {
  client: 'ca-pub-XXXXXXXXXXXXXXXX',  // 애드센스 게시자 ID
  top: '1234567890',                  // 상단 리더보드 슬롯 ID
  mid: '1234567890',                  // 본문 중간 슬롯
  bottom: '1234567890'                // 하단 슬롯
};
```

- 값이 비어 있으면 슬롯은 화면에서 숨겨집니다(레이아웃만 예약).
- 디자인 자리를 눈으로 확인하려면 `?ads=preview`를 붙여 접속하세요 — 점선 박스로 슬롯 위치가 보입니다.
- AdSense는 사이트 심사(승인) 후에만 광고가 나옵니다. 승인 전에는 위 슬롯이 비어 있는 것이 정상입니다.

## 업셀 링크

모든 CTA는 `https://rosybloom01.gumroad.com/l/2027-minimalist-planner`로 연결됩니다.
Gumroad 상품 ID가 바뀌면 스크립트의 `GUMROAD` 상수와 HTML의 `href` 값(헤더 CTA·본문 업셀·푸터 3곳)을 함께 바꾸세요.

## 기능 요약

- **페이지 종류**: 월별 습관 트래커 / 주간 플래너 / 둘 다
- **월 선택**: 시작 월 + 1·3·6·12개월, 2027년 달력 자동 계산(주 시작 요일 표시, 주말 음영)
- **주간 페이지**: 시작일·주 수(1~8), ISO 주차 자동 표시, 요일별 괘선, TOP 3·습관 체크·메모·다음 주 칸
- **습관**: 최대 10개 직접 입력, 빈 칸 허용
- **용지**: A4 / US Letter (`@page` 크기를 선택에 따라 바꿈)
- **색**: 세이지 / 클레이 / 잉크 3가지 포인트
- **언어**: English · 한국어 · Español · Français · Deutsch · Português · 日本語 (요일·월 이름은 `Intl.DateTimeFormat` 사용)
- **저장**: 설정은 `localStorage`에 남아 다시 방문해도 유지
- **개인정보**: 서버 전송 없음, 추적 스크립트 없음(애드센스 스크립트를 켜기 전까지)

## 인쇄 품질 팁(사용자 안내용)

- 인쇄 대화상자에서 **여백: 없음**, **머리글/바닥글 끄기**를 선택해야 페이지가 종이에 꽉 찹니다.
- 회색 음영(주말 칸)을 살리려면 **배경 그래픽** 옵션을 켜세요.
- PDF로 저장한 뒤 GoodNotes·Notability에서 열면 태블릿 필기용으로 쓸 수 있습니다.

## 다음 단계 후보

1. 커스텀 도메인 연결(`rosybloom.studio`) + `/2027-planner-generator/` 경로
2. AdSense 신청 → 승인 후 `ADS` 값 입력
3. 무료 툴 → Gumroad 업셀 전환 측정(GA4 또는 Gumroad UTM)
4. 두 번째 웹툴(예: 청약·가계부·독서 기록 생성기)으로 내부 링크 연결 — **완료: `/budget-calculator/`**
