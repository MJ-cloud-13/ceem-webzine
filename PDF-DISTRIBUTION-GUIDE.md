# 📄 CEEM Webzine PDF 배포 가이드

## 🎯 PDF 배포 방법 총정리

CEEM Webzine을 PDF로 배포하는 **5가지 방법**을 안내합니다.

---

## 방법 1️⃣: 웹사이트에서 직접 다운로드 (가장 추천 ⭐)

### 📌 개념
웹사이트에 PDF 버전 페이지를 만들어, 방문자가 직접 인쇄/저장할 수 있게 합니다.

### ✅ 장점
- 별도 PDF 파일 생성 불필요
- 항상 최신 버전 유지
- 서버 저장공간 절약
- 자동으로 업데이트됨

### 🔧 구현 방법

**1단계: 웹사이트 배포**
```
Publish 탭 → Deploy 클릭
→ 링크 생성: https://your-project.genspark.ai/
```

**2단계: PDF 버전 링크 공유**
```
웹 버전:  https://your-project.genspark.ai/
PDF 버전: https://your-project.genspark.ai/newsletter-pdf.html
```

**3단계: 사용자가 PDF 저장**
```
1. PDF 버전 링크 클릭
2. Ctrl + P (인쇄)
3. "PDF로 저장" 선택
4. "배경 그래픽" 체크
5. 저장
```

### 📮 이메일 발송 예시
```
제목: CEEM Webzine Vol. 12, Issue 4 발간

안녕하세요, CEEM 독자 여러분!

최신 호를 확인하세요:
🌐 웹 버전: https://your-project.genspark.ai/
📄 PDF 버전: https://your-project.genspark.ai/newsletter-pdf.html

PDF 저장 방법:
- PDF 버전 링크 클릭
- Ctrl + P 누르고 "PDF로 저장"
```

---

## 방법 2️⃣: PDF 파일로 만들어 첨부 (전통적)

### 📌 개념
newsletter-pdf.html을 실제 PDF 파일로 변환하여 이메일에 첨부하거나 다운로드 링크 제공

### ✅ 장점
- 이메일 첨부 가능
- 오프라인에서도 열람 가능
- 전통적인 방식 (익숙함)

### ❌ 단점
- 매월 수동으로 생성 필요
- 파일 크기 관리 필요
- 버전 관리 필요

### 🔧 구현 방법

**옵션 A: 브라우저에서 저장 (무료)**

1. `newsletter-pdf.html` 파일을 브라우저에서 열기
2. `Ctrl + P` (인쇄)
3. "대상"에서 "PDF로 저장" 선택
4. 설정:
   - ✅ 배경 그래픽 체크
   - 여백: 없음
   - 용지: A4
   - 방향: 세로
5. 저장 → `CEEM-Webzine-Vol12-Issue4.pdf`

**옵션 B: 온라인 도구 (무료)**

1. **HTML to PDF 온라인 변환기**
   - https://www.web2pdfconvert.com/
   - https://pdfcrowd.com/
   - https://www.sejda.com/html-to-pdf

2. 사용 방법:
   ```
   1. 웹사이트에 파일 업로드 또는 URL 입력
   2. 변환 클릭
   3. PDF 다운로드
   ```

**옵션 C: 프로그래밍 도구 (자동화)**

Puppeteer (Node.js):
```javascript
const puppeteer = require('puppeteer');

async function generatePDF() {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  
  await page.goto('file:///path/to/newsletter-pdf.html', {
    waitUntil: 'networkidle0'
  });
  
  await page.pdf({
    path: 'CEEM-Webzine-Vol12-Issue4.pdf',
    format: 'A4',
    printBackground: true,
    margin: { top: 0, right: 0, bottom: 0, left: 0 }
  });
  
  await browser.close();
  console.log('PDF 생성 완료!');
}

generatePDF();
```

---

## 방법 3️⃣: 다운로드 버튼 추가 (자동화)

### 📌 개념
웹사이트에 "PDF 다운로드" 버튼을 추가하여, 클릭 시 자동으로 PDF 생성/다운로드

### ✅ 장점
- 사용자가 원할 때 다운로드
- 자동화
- 사용자 친화적

### 🔧 구현 방법

**index.html에 버튼 추가:**
```html
<div class="pdf-download-section">
  <h2>📄 PDF 버전 다운로드</h2>
  <p>인쇄하거나 저장하려면 PDF 버전을 다운로드하세요.</p>
  <a href="newsletter-pdf.html" target="_blank" class="btn-pdf-download">
    📥 PDF 다운로드
  </a>
</div>
```

**CSS 스타일:**
```css
.pdf-download-section {
  text-align: center;
  padding: var(--spacing-xl) 0;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  margin-top: var(--spacing-xxl);
}

.btn-pdf-download {
  display: inline-block;
  padding: 15px 40px;
  background: var(--primary-blue);
  color: white;
  text-decoration: none;
  border-radius: var(--radius-md);
  font-size: 1.1rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-pdf-download:hover {
  background: var(--secondary-blue);
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}
```

---

## 방법 4️⃣: 아카이브 페이지 (과거 호 보관)

### 📌 개념
과거 발행된 모든 호를 보관하는 아카이브 페이지 생성

### ✅ 장점
- 모든 과거 호 열람 가능
- 검색 가능
- 전문적인 이미지

### 🔧 구현 방법

**archives.html 생성 (이미 생성됨!)**

파일 구조:
```
ceem-webzine/
├── index.html              (최신 호)
├── newsletter-pdf.html     (최신 호 PDF)
├── archives.html           (과거 호 아카이브) ✅
├── archives/
│   ├── 2025-vol12-issue4/
│   │   ├── index.html
│   │   └── newsletter-pdf.html
│   ├── 2025-vol12-issue3/
│   │   ├── index.html
│   │   └── newsletter-pdf.html
│   └── ...
```

**매월 발행 워크플로우:**
```
1. 기존 최신 호를 archives/2025-vol12-issue4/로 복사
2. admin.html에서 새 호 작성
3. archives.html에 새 호 추가
4. 배포
```

---

## 방법 5️⃣: 이메일 뉴스레터 통합

### 📌 개념
이메일 서비스(Mailchimp, SendGrid 등)와 연동하여 자동 발송

### ✅ 장점
- 구독자에게 자동 발송
- 열람률 추적
- 전문적인 이메일 마케팅

### 🔧 구현 방법

**옵션 A: Mailchimp (추천)**

1. **Mailchimp 계정 생성** (무료 플랜: 500명까지)
   - https://mailchimp.com/

2. **캠페인 생성**
   ```
   Campaigns → Create Campaign → Email
   → Import or paste HTML
   ```

3. **HTML 코드 붙여넣기**
   ```html
   <!-- newsletter-pdf.html의 내용 복사 -->
   <!-- 또는 웹 버전 링크 추가 -->
   <a href="https://your-project.genspark.ai/">
     최신 호 보기
   </a>
   ```

4. **발송 예약**

**옵션 B: 간단한 이메일 템플릿**

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>CEEM Webzine Vol. 12, Issue 4</title>
</head>
<body style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto;">
  <div style="background: linear-gradient(135deg, #1A2A6C 0%, #4A90E2 100%); 
              color: white; padding: 30px; text-align: center;">
    <h1 style="margin: 0;">CEEM Webzine</h1>
    <p style="margin: 10px 0 0 0;">Vol. 12 | Issue 4 | December 2025</p>
  </div>
  
  <div style="padding: 30px; background: #f5f5f5;">
    <h2 style="color: #1A2A6C;">최신 호가 발간되었습니다!</h2>
    
    <p>이번 호의 주요 논문:</p>
    <ul>
      <li><strong>SOFA-2 Score</strong> - Seung Mok Ryoo</li>
      <li><strong>Prehospital Ultrasound</strong> - Jose Luis Piñeros-Alvarez et al.</li>
      <li><strong>AI Ethics in Emergency Medicine</strong> - Hyunjae Cha, Junhewk Kim</li>
    </ul>
    
    <div style="text-align: center; margin: 30px 0;">
      <a href="https://your-project.genspark.ai/" 
         style="display: inline-block; 
                background: #1A2A6C; 
                color: white; 
                padding: 15px 40px; 
                text-decoration: none; 
                border-radius: 5px;
                font-weight: bold;">
        📖 웹에서 읽기
      </a>
      
      <a href="https://your-project.genspark.ai/newsletter-pdf.html" 
         style="display: inline-block; 
                background: #4A90E2; 
                color: white; 
                padding: 15px 40px; 
                text-decoration: none; 
                border-radius: 5px;
                font-weight: bold;
                margin-left: 10px;">
        📄 PDF 저장
      </a>
    </div>
  </div>
  
  <div style="padding: 20px; text-align: center; color: #666; font-size: 0.9rem;">
    <p>The Korean Society of Emergency Medicine</p>
    <p>office@ceemjournal.org | +82-31-709-0918</p>
  </div>
</body>
</html>
```

---

## 📊 방법 비교표

| 방법 | 난이도 | 비용 | 자동화 | 추천도 |
|------|--------|------|--------|--------|
| 1. 웹 직접 다운로드 | ⭐ 쉬움 | 무료 | ✅ 자동 | ⭐⭐⭐⭐⭐ |
| 2. PDF 파일 첨부 | ⭐⭐ 보통 | 무료 | ❌ 수동 | ⭐⭐⭐ |
| 3. 다운로드 버튼 | ⭐ 쉬움 | 무료 | ✅ 자동 | ⭐⭐⭐⭐ |
| 4. 아카이브 페이지 | ⭐⭐ 보통 | 무료 | 반자동 | ⭐⭐⭐⭐ |
| 5. 이메일 통합 | ⭐⭐⭐ 어려움 | 일부 유료 | ✅ 자동 | ⭐⭐⭐⭐⭐ |

---

## 🎯 추천 배포 전략

### 🥇 최고의 조합

```
1. 웹사이트 배포 (Publish 탭)
   → https://your-project.genspark.ai/
   → https://your-project.genspark.ai/newsletter-pdf.html

2. 이메일 발송 (웹 링크 포함)
   → "최신 호 보기" 버튼 클릭 시 웹사이트로 이동
   → "PDF 저장" 버튼 클릭 시 PDF 페이지로 이동

3. 아카이브 페이지 유지
   → 과거 호 모두 열람 가능
```

---

## 🚀 실전 워크플로우 (매월 발행)

### 📅 월간 발행 체크리스트

**1주차: 준비 (1-7일)**
- [ ] 논문 3편 선정
- [ ] 초록 및 PEARL 정리
- [ ] 그래프/차트 준비

**2주차: 작성 (8-14일)**
- [ ] `admin.html` 열기
- [ ] 발행 정보 입력 (Vol, Issue, 날짜)
- [ ] Editor's Note 작성
- [ ] 논문 3편 정보 입력
- [ ] 이미지 업로드
- [ ] 미리보기 확인

**3주차: 검토 (15-21일)**
- [ ] 웹 버전 확인
- [ ] PDF 버전 확인
- [ ] 링크 테스트
- [ ] 오타 수정

**4주차: 배포 (22-30일)**
- [ ] **Publish 탭 → Deploy** 클릭
- [ ] 배포 완료 확인
- [ ] 이메일 발송
  ```
  제목: CEEM Webzine Vol. 12, Issue 4 발간
  
  웹 버전: https://your-project.genspark.ai/
  PDF 버전: https://your-project.genspark.ai/newsletter-pdf.html
  ```
- [ ] 소셜 미디어 공유
- [ ] 아카이브에 추가

**다음 달:**
- [ ] 기존 호를 `archives/` 폴더로 이동
- [ ] 새 호 작성 시작

---

## 💡 자동화 팁

### 자동 이메일 발송 (Zapier)

1. **Zapier 계정 생성** (무료)
   - https://zapier.com/

2. **Zap 생성**
   ```
   Trigger: Schedule (매월 1일)
   ↓
   Action: Gmail/Mailchimp → 이메일 발송
   ```

3. **이메일 템플릿**
   ```
   제목: CEEM Webzine Vol. {{volume}}, Issue {{issue}} 발간
   본문: 최신 호를 확인하세요!
   링크: https://your-project.genspark.ai/
   ```

---

## 📞 문의 및 지원

PDF 배포 관련 질문이 있으시면:
- 📧 Email: office@ceemjournal.org
- 📞 Tel: +82-31-709-0918

---

## 🎊 축하합니다!

이제 CEEM Webzine을 **전문적으로 배포**할 수 있습니다! 🎉

**다음 단계:**
1. ✅ Publish 탭 → Deploy
2. ✅ 링크 복사하여 팀원에게 공유
3. ✅ 첫 이메일 발송!

**Good luck with your newsletter! 🚀**
