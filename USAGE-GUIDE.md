# 🚀 CEEM Webzine 사용 가이드

## 📋 목차
1. [월간 발간 방법](#1-월간-발간-방법)
2. [팀원과 공유하는 방법](#2-팀원과-공유하는-방법)
3. [Editable 포맷 사용법](#3-editable-포맷-사용법)

---

## 1️⃣ 월간 발간 방법

### 방법 A: 관리자 페이지 사용 (권장) ⭐

1. **`admin.html` 열기**
   - 브라우저에서 `admin.html` 파일을 엽니다
   - 📝 모든 내용을 웹 인터페이스에서 편집 가능

2. **내용 입력**
   - 발행 정보 (Vol, Issue, 날짜)
   - Editor's Note
   - 논문 3편 정보 (제목, 저자, Abstract, PEARL, DOI)
   - 그래프/차트 이미지 업로드

3. **미리보기**
   - "웹 버전 미리보기" 클릭 → `index.html` 확인
   - "PDF 버전 미리보기" 클릭 → `newsletter-pdf.html` 확인

4. **저장 및 배포**
   - "HTML 다운로드" 클릭
   - JSON 파일이 자동 다운로드됨
   - 다음 달 발간 시 이 데이터를 불러올 수 있음

---

### 방법 B: 직접 HTML 편집

#### 웹 버전 (`index.html`)

```html
<!-- 1. 발행 정보 수정 (16-24번 줄) -->
<span class="issue-number">Vol. 13 | Issue 1</span>
<span class="issue-date">January 2026</span>

<!-- 2. Editor's Note 수정 (35-37번 줄) -->
<p>새로운 내용 입력...</p>

<!-- 3. 논문 1 수정 (45-80번 줄) -->
<h3 class="paper-title">새 논문 제목</h3>
<p class="paper-authors">새 저자명</p>
<!-- ... -->
```

#### PDF 버전 (`newsletter-pdf.html`)

동일한 방법으로 수정하세요.

---

### 방법 C: Google Sheets + 자동화 (고급)

**Google Sheets를 데이터베이스로 사용:**

1. Google Sheets에 논문 정보 입력
2. Google Apps Script로 HTML 자동 생성
3. 매월 자동으로 뉴스레터 생성

```javascript
// Google Apps Script 예시
function generateNewsletter() {
  var sheet = SpreadsheetApp.getActiveSheet();
  var data = sheet.getDataRange().getValues();
  
  // HTML 템플릿에 데이터 삽입
  var html = generateHTML(data);
  
  // 이메일로 전송 또는 Drive에 저장
  sendNewsletter(html);
}
```

---

## 2️⃣ 팀원과 공유하는 방법

### 방법 1: GitHub Pages (무료, 추천) ⭐

**가장 쉽고 전문적인 방법!**

#### 단계별 가이드:

1. **GitHub 계정 생성**
   - https://github.com 접속
   - 무료 계정 생성

2. **새 Repository 만들기**
   ```
   Repository 이름: ceem-webzine
   Public으로 설정
   ```

3. **파일 업로드**
   - 모든 프로젝트 파일을 Repository에 업로드
   - `index.html`, `newsletter-pdf.html`, `css/`, `images/` 등

4. **GitHub Pages 활성화**
   - Settings → Pages
   - Source: Deploy from a branch
   - Branch: main → / (root)
   - Save

5. **공유 링크 받기** 🎉
   ```
   https://[사용자명].github.io/ceem-webzine/
   ```

**예시:**
- 웹 버전: `https://yourname.github.io/ceem-webzine/`
- PDF 버전: `https://yourname.github.io/ceem-webzine/newsletter-pdf.html`
- 관리자: `https://yourname.github.io/ceem-webzine/admin.html`

**장점:**
- ✅ 완전 무료
- ✅ 자동 HTTPS
- ✅ 빠른 속도
- ✅ 전문적인 URL
- ✅ 버전 관리 자동

---

### 방법 2: Netlify / Vercel (무료, 쉬움)

#### Netlify Drop 사용:

1. https://app.netlify.com/drop 접속
2. 프로젝트 폴더를 드래그 & 드롭
3. 즉시 공유 링크 생성! 🎉

```
https://random-name-123.netlify.app/
```

**장점:**
- ✅ 드래그 & 드롭만으로 완료
- ✅ 자동 HTTPS
- ✅ 커스텀 도메인 가능

---

### 방법 3: Google Drive (간단)

1. Google Drive에 HTML 파일 업로드
2. 공유 설정 → "링크가 있는 모든 사용자"
3. 링크 복사하여 공유

**단점:** HTML이 직접 실행되지 않고 다운로드됨

---

### 방법 4: 내부 서버 (조직용)

조직 내부 웹 서버가 있다면:

```bash
# 서버에 업로드
scp -r * user@server:/var/www/ceem-webzine/

# 접근 URL
http://intranet.org/ceem-webzine/
```

---

## 3️⃣ Editable 포맷 사용법

### 옵션 1: 현재 프로젝트에 CMS 추가 ✅

**이미 만들어진 `admin.html` 사용:**

```
📁 프로젝트 구조
├── admin.html          ← 여기서 편집!
├── index.html          ← 웹 버전
├── newsletter-pdf.html ← PDF 버전
└── ...
```

**작업 흐름:**
1. `admin.html` 열기
2. 내용 입력 및 이미지 업로드
3. "웹 버전 미리보기" 클릭
4. 만족스러우면 저장

---

### 옵션 2: Notion 사용

**Notion을 데이터베이스로:**

1. Notion에서 Database 생성
2. 논문 정보를 Notion에 입력
3. Notion API로 데이터 가져오기
4. HTML 자동 생성

**장점:**
- ✅ 팀 협업 쉬움
- ✅ 이미지 관리 편함
- ✅ 모바일에서도 편집 가능

---

### 옵션 3: Google Docs Template

1. Google Docs에 템플릿 생성
2. 매월 복사하여 내용 입력
3. Apps Script로 HTML 변환
4. 자동 배포

---

### 옵션 4: WordPress / Ghost

**완전한 CMS 사용:**

- WordPress 설치
- 커스텀 테마로 CEEM 디자인 적용
- 매월 새 글 작성
- RSS Feed로 자동 배포

---

## 🎯 추천 워크플로우

### 초보자용 (가장 쉬움):

```
1. admin.html 열기
2. 내용 입력
3. 이미지 업로드
4. 미리보기
5. Netlify Drop으로 배포
6. 링크 공유
```

### 중급자용:

```
1. GitHub Repository 생성
2. admin.html에서 편집
3. Git으로 커밋 & 푸시
4. GitHub Pages 자동 배포
5. https://yourname.github.io/ceem-webzine/ 공유
```

### 고급자용:

```
1. Google Sheets에 데이터 입력
2. Apps Script로 HTML 자동 생성
3. GitHub Actions로 자동 배포
4. 매월 1일 자동 발행
```

---

## 📧 이메일 발송 방법

### Mailchimp 사용 (권장):

1. Mailchimp 계정 생성
2. HTML 파일을 Mailchimp에 업로드
3. 구독자 리스트 추가
4. 매월 발송

### 직접 발송:

```html
<!-- 이메일용 HTML은 인라인 스타일 필요 -->
<table style="width: 100%; max-width: 600px;">
  <tr>
    <td style="padding: 20px;">
      내용...
    </td>
  </tr>
</table>
```

---

## 🔧 자주 묻는 질문

### Q1: 이미지는 어디에 저장하나요?
**A:** `images/` 폴더에 저장하세요.
```
images/
├── ceem-logo-original.png
├── paper1-graph.png
├── paper2-chart.png
└── paper3-figure.png
```

### Q2: PDF는 어떻게 생성하나요?
**A:** 
1. `newsletter-pdf.html` 열기
2. `Ctrl/Cmd + P` (인쇄)
3. "PDF로 저장" 선택

### Q3: 매월 자동으로 발행할 수 있나요?
**A:** 네! GitHub Actions 사용:
```yaml
# .github/workflows/publish.yml
name: Monthly Newsletter
on:
  schedule:
    - cron: '0 0 1 * *'  # 매월 1일
```

### Q4: 이전 발행호는 어떻게 보관하나요?
**A:** 
```
archive/
├── 2025-01/
├── 2025-02/
└── 2025-03/
```

---

## 🎉 즉시 시작하기

### 1분 만에 공유 링크 만들기:

1. https://app.netlify.com/drop 접속
2. 프로젝트 폴더 드래그
3. 완료! 링크 복사

**또는**

1. https://pages.github.com 가이드 따라하기
2. 10분 안에 완료

---

## 📞 도움이 필요하신가요?

- GitHub Pages 가이드: https://pages.github.com
- Netlify 가이드: https://docs.netlify.com
- 이 프로젝트 README: `README.md` 참고

---

**만든 날짜:** 2026-02-11  
**버전:** 2.0.0

🎊 수고하셨습니다! 이제 매월 멋진 뉴스레터를 발행하세요!
