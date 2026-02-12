# CEEM Webzine - Research Highlights Newsletter

> 전문적이고 가독성 높은 학회/협회용 뉴스레터 플랫폼 (웹 + PDF 버전)

![CEEM Webzine](https://img.shields.io/badge/CEEM-Webzine-1A2A6C?style=for-the-badge)
![Version](https://img.shields.io/badge/version-2.0.0-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-active-success?style=for-the-badge)

## 📋 프로젝트 개요

**CEEM Webzine**은 응급의료 학회/협회(CEEM - Clinical Excellence in Emergency Medicine)를 위한 분기별 뉴스레터 웹 플랫폼입니다. 주요 논문 소개와 연구 하이라이트를 전문적이면서도 접근하기 쉬운 형식으로 제공합니다.

### 🎯 주요 목적
- 분기별(연 4회) 주요 연구 논문 2-3편 소개
- 논문의 핵심 내용(Abstract, 주요 발견사항) 전달
- 그래프/차트를 통한 시각적 정보 제공
- 전문성과 가독성의 균형 유지

---

## ✨ 현재 구현된 기능

### 1. **헤더 섹션**
- ✅ CEEM 로고 영역 (커스터마이징 가능)
- ✅ "CEEM Webzine" 타이틀
- ✅ 분기별 발행 정보 (Vol. 1 | Q1 2026)
- ✅ 발행 기간 표시
- ✅ 블루 그라데이션 배경 (#1A2A6C → #2C5F8D)

### 2. **Editor's Note**
- ✅ 편집자 메모 섹션
- ✅ 분기별 주요 내용 소개
- ✅ 강조 디자인 (좌측 파란 보더)

### 3. **논문 카드 시스템**
각 논문마다 다음 요소 포함:
- ✅ **배지 시스템**
  - Editor's Pick (빨강)
  - Original Article (청록)
  - Case Report (연두)
- ✅ **논문 메타 정보**
  - 저널명 + 발행 연도
  - 저자 목록
- ✅ **콘텐츠 영역**
  - 논문 제목 (세리프 폰트)
  - Abstract 요약 (200-300자)
  - PEARL 박스 (핵심 인사이트)
- ✅ **그림/차트 전용 공간**
  - 300x300px 정사각형 영역
  - Placeholder 아이콘 포함
  - 캡션 텍스트 지원
  - 좌우 교차 배치 (시각적 균형)
- ✅ **액션 버튼**
  - "Full Text" (원문 링크)
  - "View PDF" (PDF 다운로드)

### 4. **구독 섹션**
- ✅ 뉴스레터 구독 CTA
- ✅ 블루 그라데이션 배경
- ✅ 이메일 수집 기능 (JavaScript)

### 5. **푸터**
- ✅ CEEM 로고 및 태그라인
- ✅ 연락처 정보 (이메일, 전화, 주소)
- ✅ 소셜 링크 (Website, LinkedIn, ResearchGate)
- ✅ 저작권 정보

### 6. **인터랙티브 기능**
- ✅ 스크롤 애니메이션 (카드 페이드인)
- ✅ 버튼 호버 효과
- ✅ 헤더 스크롤 효과
- ✅ 구독 기능 (이메일 수집)
- ✅ 인쇄 최적화
- ✅ 공유 기능 (Web Share API)
- ✅ 스무스 스크롤

### 7. **반응형 디자인**
- ✅ 데스크톱 (1200px+)
- ✅ 태블릿 (768px - 968px)
- ✅ 모바일 (< 768px)
- ✅ 인쇄용 스타일

---

## 🎨 디자인 특징

### 컬러 팔레트
```css
Primary Blue:    #1A2A6C (헤더, 타이틀)
Secondary Blue:  #2C5F8D (링크, 강조)
Accent Blue:     #4A90E2 (버튼, 보더)
Light Blue:      #E8F1F8 (PEARL 박스 배경)
Editor's Pick:   #FF6B6B (배지)
Original:        #4ECDC4 (배지)
Case Report:     #95E1D3 (배지)
```

### 타이포그래피
- **헤드라인**: Merriweather (세리프) - 전문성
- **본문**: Noto Sans KR (산세리프) - 가독성
- **크기**: 반응형 스케일링

### 레이아웃
- **컨테이너**: 최대 1200px 중앙 정렬
- **그리드**: 논문 콘텐츠 + 그림 영역 (2열)
- **간격**: 일관된 spacing 시스템 (8px ~ 64px)

---

## 📁 프로젝트 구조

```
ceem-webzine/
├── index.html              # 웹 버전 메인 페이지
├── admin.html             # 기본 관리자 페이지 (월간 편집)
├── admin-advanced.html    # 고급 관리자 페이지 (배지/테마)
├── archives.html          # 아카이브 페이지
├── config.json            # ⭐ 중앙 설정 파일 (자동 동기화)
├── css/
│   ├── style.css          # 웹 버전 스타일시트
│   └── pdf-style.css      # PDF 버전 스타일시트
├── js/
│   └── main.js            # JavaScript 인터랙션
├── images/
│   ├── ceem-logo-perfect.png    # CEEM 로고 (최종)
│   └── (논문 그래프/차트)
├── README.md              # 프로젝트 문서
├── PROJECT-STATUS.md      # ⭐ 현재 프로젝트 상태 요약
├── USAGE-GUIDE.md        # 사용 가이드
├── ADMIN-ADVANCED-GUIDE.md # 고급 관리자 가이드
├── ADMIN-WORKFLOW.md      # 작업 흐름 가이드
├── CONFIG-SYNC-GUIDE.md   # ⭐ 자동 동기화 가이드
├── BADGE-SYNC-FIX.md      # ⭐ 배지 동기화 문제 해결
└── SHARING-GUIDE.md      # 팀원 공유 가이드
```

---

## 🚀 주요 진입점 (URI)

| 경로 | 설명 | 용도 |
|------|------|------|
| `/` 또는 `/index.html` | 웹 인터랙티브 버전 | 온라인 열람용 |
| `/admin.html` | 기본 관리자 페이지 | 월간 콘텐츠 편집 ⭐ |
| `/admin-advanced.html` | 고급 관리자 페이지 | 배지/테마/섹션 관리 ⭐⭐⭐ |
| `/archives.html` | 아카이브 페이지 | 과거 발행호 보기 |
| `/config.json` | 중앙 설정 파일 | 자동 동기화 (배지/설정) 🔄 |

### 🎨 관리자 페이지 역할 분담

#### 기본 관리자 (admin.html) - 월간 배포 담당
- **대상**: 콘텐츠 편집자, 논문 업로드 담당자
- **기능**:
  - 논문 정보 입력, 이미지 업로드
  - 배지 선택 (config.json에서 자동 로드)
  - **🔄 배지 새로고침** 버튼 (새 배지 즉시 로드)
  - HTML 생성 및 다운로드
- **권한**: 콘텐츠 편집만 가능

#### 고급 관리자 (admin-advanced.html) - 시스템 설정 담당
- **대상**: 콘텐츠 편집자, 논문 업로드 담당자
- **기능**:
  - 논문 정보 입력, 이미지 업로드
  - 배지 선택 (config.json에서 자동 로드)
  - 웹/PDF 버전 실시간 미리보기
  - JSON 데이터 저장 및 불러오기
- **권한**: 콘텐츠 편집만 가능

#### 고급 관리자 (admin-advanced.html) - 시스템 설정 담당
- **대상**: 시스템 관리자, 디자인 담당자
- **기능**:
  - 배지 추가/수정/삭제
  - 섹션 제목 변경
  - 테마 색상 커스터마이징
  - 로고 URL/크기 조정
  - config.json 생성 및 배포
- **권한**: 전체 시스템 설정 관리

### 🔄 자동 동기화 시스템 (NEW!)

```
admin-advanced.html (배지 추가)
    ↓
config.json 생성/다운로드
    ↓
GitHub/Netlify 배포
    ↓
admin.html (자동으로 새 배지 인식!)
```

**핵심 원리**: 
- `admin-advanced.html`에서 배지를 추가하면
- `config.json` 파일이 생성되고
- `admin.html`이 페이지 로드 시 `config.json`을 읽어
- 배지 목록을 자동으로 업데이트합니다!

**자세한 사용법**: [CONFIG-SYNC-GUIDE.md](CONFIG-SYNC-GUIDE.md) 참조

#### 고급 관리자 (admin-advanced.html) ⭐ NEW!
- **배지 관리**: 새 배지 추가, 이름/색상 변경, 삭제
- **섹션 제목**: "Editor's Note" 등 모든 제목 변경
- **테마 & 색상**: 웹사이트 전체 색상 커스터마이즈
- **로고 설정**: 로고 이미지 및 크기 조정
- **논문 개수**: 2-5편 중 선택
- **설정 저장/불러오기**: JSON 파일로 관리
- **코드 자동 생성**: 변경사항을 코드로 자동 변환

👉 **자세한 사용법**: [ADMIN-ADVANCED-GUIDE.md](ADMIN-ADVANCED-GUIDE.md)

### 페이지 구성 요소
- `#editors-note` - 편집자 노트 섹션
- `#papers-section` - 논문 목록 섹션
- `#subscribe` - 구독 섹션

---

## 🔧 커스터마이징 가이드

### 1. **로고 추가**
`index.html`의 로고 Placeholder를 실제 로고 이미지로 교체:
```html
<!-- 현재 -->
<div class="logo-placeholder">CEEM</div>

<!-- 변경 후 -->
<img src="images/ceem-logo.png" alt="CEEM Logo" class="logo">
```

### 2. **논문 추가/수정**
`index.html`의 `.paper-card` 섹션을 복사하여 새 논문 추가:
```html
<article class="paper-card">
  <!-- 논문 내용 -->
</article>
```

### 3. **그림/차트 추가**
`.image-placeholder` 영역을 실제 이미지로 교체:
```html
<!-- 현재 -->
<div class="image-placeholder">
  <div class="placeholder-content">...</div>
</div>

<!-- 변경 후 -->
<img src="images/figure1.png" alt="연구 결과 그래프" class="paper-image">
```

### 4. **색상 변경**
`css/style.css`의 CSS Variables 수정:
```css
:root {
    --primary-blue: #1A2A6C;  /* 원하는 색상으로 변경 */
    --secondary-blue: #2C5F8D;
}
```

### 5. **컨텐츠 업데이트**
- 분기별로 `issue-number`, `issue-date` 업데이트
- 논문 정보 (제목, 저자, Abstract) 교체
- PEARL 박스 내용 수정

---

## 📊 데이터 모델

현재 정적 HTML 기반이지만, 향후 동적 데이터 관리를 위한 권장 구조:

### Paper Object
```javascript
{
  id: "paper-001",
  title: "논문 제목",
  authors: ["저자1", "저자2", "저자3"],
  journal: "Journal Name",
  year: 2026,
  type: "Original Article", // or "Case Report"
  isEditorsPick: true,
  abstract: "논문 요약 내용...",
  pearl: "핵심 인사이트",
  figure: {
    url: "images/figure1.png",
    caption: "Figure 1: 설명"
  },
  links: {
    fullText: "https://...",
    pdf: "https://..."
  }
}
```

---

## 🎯 향후 개발 권장 사항

### Phase 2 - 콘텐츠 관리 시스템
- [ ] 논문 데이터를 JSON 파일로 분리
- [ ] 테이블 스키마 정의 (TableSchemaUpdate)
- [ ] 논문 CRUD 관리 인터페이스
- [ ] 실제 이미지 업로드 기능

### Phase 3 - 고급 기능
- [ ] 논문 검색 및 필터링
- [ ] 카테고리별 분류 (응급처치, 외상, 중환자 등)
- [ ] 다운로드 통계 추적
- [ ] 이메일 구독 관리 시스템 (Mailchimp 연동)
- [ ] PDF 자동 생성 기능

### Phase 4 - PDF 버전
- [ ] HTML to PDF 변환 (A4 세로형)
- [ ] 인쇄 최적화 레이아웃
- [ ] 다운로드 버튼 추가

### Phase 5 - 아카이브
- [ ] 과거 발행호 아카이브 페이지
- [ ] 연도별/분기별 네비게이션
- [ ] 논문 검색 기능

### Phase 6 - 소셜 기능
- [ ] 소셜 미디어 공유 버튼
- [ ] QR 코드 생성 (논문 링크)
- [ ] 논문 북마크 기능

---

## 🛠 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 
  - CSS Variables (커스터마이징)
  - Flexbox & Grid (레이아웃)
  - Media Queries (반응형)
  - Animations (인터랙션)
- **JavaScript (ES6+)**:
  - Intersection Observer (스크롤 애니메이션)
  - Web Share API (공유 기능)
  - Event Listeners (인터랙션)
- **Google Fonts**: Noto Sans KR, Merriweather

---

## 📱 브라우저 지원

| 브라우저 | 버전 |
|---------|------|
| Chrome | 90+ ✅ |
| Firefox | 88+ ✅ |
| Safari | 14+ ✅ |
| Edge | 90+ ✅ |
| Mobile Safari | iOS 14+ ✅ |
| Chrome Mobile | Android 10+ ✅ |

---

## 📄 인쇄 가이드

웹 페이지를 PDF로 저장하려면:
1. 브라우저에서 `Ctrl/Cmd + P` (인쇄)
2. 대상을 "PDF로 저장" 선택
3. 배경 그래픽 포함 체크
4. 여백: 기본값
5. 저장

또는 JavaScript 콘솔에서:
```javascript
CEEM.printNewsletter();
```

---

## 📧 연락처

**Editorial Office**
The Korean Society of Emergency Medicine
101-3104, Brownstone Seoul, 464 Cheongpa-ro, Jung-gu, Seoul 04510, Korea

**TEL:** +82-31-709-0918  
**E-mail:** office@ceemjournal.org

---

## 📚 추가 문서

- **[USAGE-GUIDE.md](USAGE-GUIDE.md)** - 사용 가이드 및 월간 발행 방법
- **[ADMIN-ADVANCED-GUIDE.md](ADMIN-ADVANCED-GUIDE.md)** - **고급 관리자 페이지 완전 가이드 ⭐⭐⭐ NEW!**
- **[NETLIFY-DEPLOY.md](NETLIFY-DEPLOY.md)** - Netlify 배포 가이드
- **[PDF-DISTRIBUTION-GUIDE.md](PDF-DISTRIBUTION-GUIDE.md)** - PDF 배포 완전 가이드 (5가지 방법)
- **[SHARING-GUIDE.md](SHARING-GUIDE.md)** - 다른 담당자와 프로젝트 공유하기
- **[EMAIL-TEMPLATE.md](EMAIL-TEMPLATE.md)** - 담당자에게 보낼 이메일 템플릿

---

## 📜 라이선스

© 2026 CEEM. All rights reserved.

---

## 🔄 버전 히스토리

### v1.0.0 (2026-02-10)
- ✨ 초기 릴리즈
- 3개 논문 카드 레이아웃
- 그림/차트 전용 공간 추가
- 반응형 디자인 완성
- 스크롤 애니메이션 구현
- 구독 기능 추가
- 인쇄 최적화

---

## 🙏 기여

이 프로젝트는 CEEM 회원들의 지식 공유와 학술 교류를 위해 제작되었습니다.

---

**Built with ❤️ for Clinical Excellence in Emergency Medicine**

---

## 📤 월간 발간 및 팀 공유 가이드

### 🚀 팀원과 즉시 공유하기

#### 방법 1: Netlify (1분 완성, 무료)
1. https://app.netlify.com/drop 접속
2. 프로젝트 폴더 드래그 & 드롭
3. 공유 링크 생성 완료! 🎉
   ```
   https://ceem-webzine-random.netlify.app/
   ```

#### 방법 2: GitHub Pages (전문적, 무료)
1. GitHub에 Repository 생성
2. 모든 파일 업로드
3. Settings → Pages → Branch: main 선택
4. 공유 링크:
   ```
   https://yourname.github.io/ceem-webzine/
   ```

### 📝 월간 콘텐츠 업데이트 방법

#### 옵션 A: 관리자 페이지 사용 (추천) ⭐
```
1. admin.html 브라우저에서 열기
2. 발행 정보 입력 (Vol, Issue, 날짜)
3. Editor's Note 작성
4. 논문 3편 정보 입력
5. 그래프/차트 이미지 업로드
6. "웹 버전 미리보기" 클릭하여 확인
7. "HTML 다운로드"로 저장
8. Netlify/GitHub에 업로드
```

#### 옵션 B: HTML 직접 편집
```html
<!-- index.html 수정 -->
<span class="issue-number">Vol. 13 | Issue 1</span>
<span class="issue-date">January 2026</span>
<p class="paper-title">새 논문 제목</p>
```

### 📖 자세한 가이드

**`USAGE-GUIDE.md` 파일을 참고하세요!**

다음 내용을 포함합니다:
- ✅ 월간 발간 상세 워크플로우
- ✅ 이미지 업로드 및 관리 방법
- ✅ Google Sheets 연동 (고급)
- ✅ 자동 배포 설정
- ✅ 이메일 발송 방법
- ✅ 이전 발행호 아카이브

### 🌐 공유 링크 예시

배포 후 팀원들에게:
- **웹 버전**: `https://your-domain.com/`
- **PDF 버전**: `https://your-domain.com/newsletter-pdf.html`
- **관리자 페이지**: `https://your-domain.com/admin.html`

### 💡 팁

- 매월 1일 자동 배포: GitHub Actions 활용
- 구독자에게 이메일 발송: Mailchimp 연동
- 모바일 편집: Notion 또는 Google Docs 템플릿 사용

---

**Built with ❤️ for Clinical Excellence in Emergency Medicine**
