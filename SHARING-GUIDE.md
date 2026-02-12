# 📤 CEEM Webzine 공유 가이드

> GenSpark를 사용하지 않는 담당자와 프로젝트를 공유하는 방법

---

## 🎯 목표

GenSpark를 사용하지 않는 다른 담당자가:
1. ✅ 웹사이트를 볼 수 있어야 함
2. ✅ 콘텐츠를 편집할 수 있어야 함
3. ✅ 매월 업데이트할 수 있어야 함
4. ✅ 기술적 지식이 없어도 사용 가능해야 함

---

## 방법 1️⃣: Netlify로 공유 (추천 ⭐⭐⭐⭐⭐)

### 📌 개념
- 웹사이트를 무료 호스팅하고 공유 링크 제공
- 담당자가 파일만 업로드하면 자동 업데이트
- **기술적 지식 불필요**

### ✅ 장점
- 완전 무료 (소규모 프로젝트)
- 드래그 앤 드롭만으로 업데이트
- 자동 HTTPS 제공
- 즉시 배포 (30초 이내)

### 🔧 설정 방법

#### Step 1: 프로젝트 파일 다운로드

**GenSpark에서:**
```
1. Files 탭 클릭
2. "Download All" 버튼 클릭
3. ZIP 파일 다운로드
4. 압축 해제 → ceem-webzine 폴더 생성
```

**폴더 구조 확인:**
```
ceem-webzine/
├── index.html
├── newsletter-pdf.html
├── admin.html
├── archives.html
├── css/
│   ├── style.css
│   └── pdf-style.css
├── js/
│   └── main.js
├── images/
│   └── ceem-logo-original.png
└── (문서 파일들)
```

#### Step 2: Netlify에 배포

**2-1. Netlify Drop 사용 (가장 쉬움)**

```
1. https://app.netlify.com/drop 접속
2. ceem-webzine 폴더를 드래그 앤 드롭
3. 배포 완료! (30초)
4. 링크 복사:
   예시: https://ceem-webzine-abc123.netlify.app/
```

**주의:** Netlify Drop은 24시간 후 삭제됩니다.
→ 영구 보관을 원하면 Step 2-2로 진행

**2-2. Netlify 계정으로 영구 배포**

```
1. https://www.netlify.com/ 접속
2. "Sign Up" (무료 계정 생성)
   - 이메일로 가입 (office@ceemjournal.org 추천)
   
3. "Add new site" → "Deploy manually" 클릭

4. ceem-webzine 폴더를 드래그 앤 드롭

5. 배포 완료!
   - 링크: https://random-name-12345.netlify.app/
   
6. 도메인 변경 (선택사항):
   Site settings → Domain management
   → Change site name → "ceem-webzine"
   결과: https://ceem-webzine.netlify.app/
```

#### Step 3: 담당자에게 공유

**공유 패키지 준비:**

1. **웹사이트 링크**
   ```
   웹 버전:  https://ceem-webzine.netlify.app/
   PDF 버전: https://ceem-webzine.netlify.app/newsletter-pdf.html
   관리자:   https://ceem-webzine.netlify.app/admin.html
   아카이브: https://ceem-webzine.netlify.app/archives.html
   ```

2. **프로젝트 파일** (ZIP 파일)
   - 담당자가 로컬에서 편집할 수 있도록
   - Google Drive, Dropbox 등에 업로드

3. **업데이트 가이드** (아래 참조)

---

## 방법 2️⃣: GitHub Pages로 공유 (전문적 ⭐⭐⭐⭐)

### 📌 개념
- GitHub에서 무료 호스팅
- 버전 관리 (이전 버전 복구 가능)
- 협업에 최적화

### ✅ 장점
- 완전 무료 (무제한)
- 버전 히스토리 관리
- 여러 담당자 협업 가능
- 커스텀 도메인 지원 (www.ceemjournal.org)

### ❌ 단점
- GitHub 계정 필요
- Git 기본 지식 필요 (5분이면 배울 수 있음)

### 🔧 설정 방법

#### Step 1: GitHub 계정 생성

```
1. https://github.com/ 접속
2. "Sign Up" 클릭
3. 이메일: office@ceemjournal.org
4. 계정 생성
```

#### Step 2: Repository 생성

```
1. GitHub 로그인
2. "New repository" 클릭
3. Repository name: ceem-webzine
4. Public 선택
5. "Create repository" 클릭
```

#### Step 3: 파일 업로드

**옵션 A: 웹에서 업로드 (쉬움)**

```
1. Repository 페이지에서 "uploading an existing file" 클릭
2. ceem-webzine 폴더의 모든 파일을 드래그 앤 드롭
3. "Commit changes" 클릭
```

**옵션 B: GitHub Desktop 사용 (추천)**

```
1. https://desktop.github.com/ 에서 GitHub Desktop 다운로드
2. 설치 후 GitHub 계정으로 로그인
3. "Clone a repository" → ceem-webzine 선택
4. 로컬 폴더에서 파일 수정
5. "Commit to main" → "Push origin" 클릭
```

#### Step 4: GitHub Pages 활성화

```
1. Repository 페이지에서 "Settings" 클릭
2. 좌측 메뉴에서 "Pages" 클릭
3. Source: "Deploy from a branch" 선택
4. Branch: "main" 선택 → "/" (root) 선택
5. "Save" 클릭
6. 배포 완료! (2-3분 소요)
   링크: https://yourname.github.io/ceem-webzine/
```

#### Step 5: 담당자 추가

**협업자 초대:**
```
1. Repository 페이지 → Settings → Collaborators
2. "Add people" 클릭
3. 담당자 GitHub 이메일 입력
4. 담당자가 초대 수락
5. 담당자도 파일 수정 가능!
```

---

## 방법 3️⃣: Google Drive로 공유 (간단 ⭐⭐⭐)

### 📌 개념
- Google Drive에 파일 업로드
- 담당자가 다운로드하여 편집
- 편집 후 Netlify에 업로드

### ✅ 장점
- 매우 간단
- 익숙한 인터페이스
- 파일 버전 관리 자동

### ❌ 단점
- 웹사이트 자동 업데이트 안 됨
- 매번 수동 배포 필요

### 🔧 설정 방법

#### Step 1: Google Drive 폴더 생성

```
1. Google Drive 접속 (drive.google.com)
2. "새로 만들기" → "폴더" → "CEEM Webzine"
3. ceem-webzine 폴더의 모든 파일 업로드
```

#### Step 2: 공유 설정

```
1. CEEM Webzine 폴더 우클릭 → "공유" 클릭
2. 담당자 이메일 입력
3. 권한: "편집자" 선택
4. "전송" 클릭
```

#### Step 3: 업데이트 가이드 공유

**담당자에게 전달할 가이드:**

```
📝 월간 업데이트 방법

1. Google Drive에서 "CEEM Webzine" 폴더 열기
2. admin.html 다운로드
3. 브라우저에서 admin.html 열기
4. 논문 정보 입력
5. "HTML 다운로드" 클릭
6. 다운로드한 파일을 Google Drive에 업로드 (덮어쓰기)
7. Netlify에 재배포:
   - https://app.netlify.com/drop 접속
   - 폴더 드래그 앤 드롭
```

---

## 방법 4️⃣: Notion으로 공유 (협업 최적 ⭐⭐⭐⭐)

### 📌 개념
- Notion 페이지에 가이드 작성
- 파일 링크 공유
- 업데이트 매뉴얼 제공

### ✅ 장점
- 팀 협업에 최적화
- 문서 + 파일 + 가이드 한곳에
- 실시간 업데이트

### 🔧 설정 방법

#### Step 1: Notion 페이지 생성

```
1. Notion 접속 (notion.so)
2. "새 페이지" 생성: "CEEM Webzine 관리"
3. 다음 섹션 추가:
   - 📊 현재 발행 정보
   - 🔗 웹사이트 링크
   - 📁 파일 다운로드
   - 📝 업데이트 가이드
   - 📅 발행 일정
   - ✅ 월간 체크리스트
```

#### Step 2: 템플릿 작성

```notion
# CEEM Webzine 관리

## 📊 현재 발행 정보
- **최신 호**: Vol. 12 | Issue 4
- **발행일**: December 2025
- **다음 호**: Vol. 13 | Issue 1 (January 2026)

## 🔗 웹사이트 링크
- 웹 버전: [https://ceem-webzine.netlify.app/](url)
- PDF 버전: [https://ceem-webzine.netlify.app/newsletter-pdf.html](url)
- 관리자: [https://ceem-webzine.netlify.app/admin.html](url)

## 📁 파일 다운로드
→ [Google Drive 폴더](link)
→ [GitHub Repository](link)

## 📝 월간 업데이트 가이드
### 1주차 (1-7일): 준비
- [ ] 논문 3편 선정
- [ ] 초록 및 PEARL 정리
- [ ] 그래프/차트 준비

### 2주차 (8-14일): 작성
- [ ] admin.html 열기
- [ ] 발행 정보 입력
- [ ] 논문 정보 입력
- [ ] 이미지 업로드

### 3주차 (15-21일): 검토
- [ ] 웹 버전 확인
- [ ] PDF 버전 확인
- [ ] 오타 수정

### 4주차 (22-30일): 배포
- [ ] Netlify에 업로드
- [ ] 이메일 발송
- [ ] 아카이브 추가

## 📞 문의
- Email: office@ceemjournal.org
- Tel: +82-31-709-0918
```

#### Step 3: 담당자 초대

```
1. Notion 페이지 우측 상단 "공유" 클릭
2. 담당자 이메일 입력
3. 권한: "편집 가능" 선택
4. "초대" 클릭
```

---

## 📦 담당자에게 전달할 패키지

### 🎁 공유 패키지 구성

**1. 이메일 템플릿**

```
제목: CEEM Webzine 프로젝트 공유

안녕하세요,

CEEM Webzine 프로젝트를 공유드립니다.

🌐 웹사이트:
- 웹 버전: https://ceem-webzine.netlify.app/
- PDF 버전: https://ceem-webzine.netlify.app/newsletter-pdf.html
- 관리자 페이지: https://ceem-webzine.netlify.app/admin.html

📁 프로젝트 파일:
- Google Drive: [링크]
- 또는 첨부파일 (ceem-webzine.zip)

📖 가이드 문서:
1. 프로젝트 개요: README.md
2. 사용 가이드: USAGE-GUIDE.md
3. 배포 가이드: NETLIFY-DEPLOY.md
4. PDF 배포: PDF-DISTRIBUTION-GUIDE.md
5. 공유 가이드: SHARING-GUIDE.md ← 지금 읽고 계신 문서

🎯 빠른 시작:
1. admin.html 파일을 브라우저에서 열기
2. 논문 정보 입력 및 이미지 업로드
3. "웹 버전 미리보기" 클릭하여 확인
4. 완료되면 Netlify에 업로드 (아래 가이드 참조)

❓ 질문이 있으시면:
- Email: office@ceemjournal.org
- Tel: +82-31-709-0918

감사합니다!
```

**2. 폴더 구조**

```
공유 폴더/
├── ceem-webzine.zip          (전체 프로젝트 파일)
├── 빠른 시작 가이드.pdf
├── Netlify 배포 가이드.pdf
├── 월간 업데이트 체크리스트.pdf
└── 스크린샷/
    ├── admin-page.png
    ├── netlify-deploy.png
    └── website-preview.png
```

**3. 빠른 시작 가이드 (1페이지)**

```markdown
# CEEM Webzine 빠른 시작 가이드

## ⚡ 5분 만에 시작하기

### Step 1: 파일 다운로드
- ceem-webzine.zip 다운로드
- 압축 해제

### Step 2: 관리자 페이지 열기
- admin.html 파일을 더블클릭
- 브라우저에서 열림

### Step 3: 콘텐츠 입력
- 발행 정보: Vol. 13, Issue 1, January 2026
- Editor's Note 작성
- 논문 3편 정보 입력
- 그래프 이미지 드래그 앤 드롭

### Step 4: 미리보기
- "웹 버전 미리보기" 버튼 클릭
- 내용 확인

### Step 5: 배포
- https://app.netlify.com/drop 접속
- ceem-webzine 폴더 드래그 앤 드롭
- 완료! (30초)

## 📞 도움이 필요하면
- Email: office@ceemjournal.org
- Tel: +82-31-709-0918
```

---

## 🎓 담당자 교육 자료

### 📹 동영상 가이드 (추천)

**Loom 또는 OBS로 녹화:**

1. **영상 1: 프로젝트 소개** (3분)
   - 웹사이트 둘러보기
   - 주요 기능 설명

2. **영상 2: 관리자 페이지 사용법** (5분)
   - admin.html 열기
   - 논문 정보 입력
   - 이미지 업로드
   - 미리보기

3. **영상 3: Netlify 배포** (3분)
   - Netlify Drop 사용
   - 배포 완료 확인

**업로드:**
- YouTube (비공개 링크)
- Loom (무료)
- Google Drive

---

## 🔄 월간 업데이트 워크플로우

### 담당자를 위한 간단한 워크플로우

```
📅 매월 1일-5일

1. Google Drive에서 ceem-webzine 폴더 다운로드
2. admin.html 열기
3. 새 발행 정보 입력:
   - Vol. XX, Issue X
   - 날짜
4. Editor's Note 작성
5. 논문 3편 정보 입력
6. 그래프/차트 업로드
7. "웹 버전 미리보기" 클릭
8. 확인 후 "HTML 다운로드"

📅 매월 6일-10일

9. https://app.netlify.com/drop 접속
10. 다운로드한 폴더 드래그 앤 드롭
11. 배포 완료 대기 (30초)
12. 링크 확인:
    https://ceem-webzine.netlify.app/

📅 매월 11일

13. 이메일 발송:
    - 제목: CEEM Webzine Vol. XX, Issue X 발간
    - 본문: 웹 링크 포함
14. 소셜 미디어 공유
```

---

## 🆘 자주 묻는 질문 (FAQ)

### Q1: 담당자가 HTML을 모르는데 괜찮나요?
**A:** 네! `admin.html`을 사용하면 코드 편집 없이 GUI로 작업 가능합니다.

### Q2: 파일을 잘못 수정했어요. 복구할 수 있나요?
**A:** GitHub를 사용하면 이전 버전으로 복구 가능합니다.
Google Drive도 버전 히스토리 기능이 있습니다.

### Q3: Netlify가 어려워요. 더 쉬운 방법은?
**A:** Netlify Drop을 사용하세요. 드래그 앤 드롭만으로 배포됩니다.
또는 담당자가 파일만 수정하고, 다른 사람이 배포를 맡을 수도 있습니다.

### Q4: 이미지 크기가 너무 큰데 어떻게 하나요?
**A:** 
- https://tinypng.com/ 에서 압축
- 또는 PowerPoint/Photoshop에서 "웹용으로 저장"
- 권장 크기: 300x300px, 100KB 이하

### Q5: 도메인을 www.ceemjournal.org로 바꾸고 싶어요.
**A:** 
1. 도메인 구입 (가비아, Godaddy 등)
2. Netlify에서 커스텀 도메인 설정
3. DNS 레코드 설정 (가이드 제공)

### Q6: 여러 담당자가 동시에 편집하려면?
**A:** GitHub + GitHub Desktop 사용을 추천합니다.
- 브랜치로 분리 작업
- Pull Request로 리뷰 후 병합

### Q7: 이전 발행호를 보관하고 싶어요.
**A:** `archives.html` 페이지를 사용하세요. (이미 생성됨)
매월 발행 후:
1. 현재 파일을 `archives/2025-vol12-issue4/` 폴더로 복사
2. 새 호 작성
3. archives.html에 링크 추가

### Q8: 모바일에서도 편집할 수 있나요?
**A:** 
- admin.html은 모바일에서도 작동하지만 PC 권장
- Google Drive 앱으로 파일 관리 가능
- Netlify 모바일 앱으로 배포 가능

---

## 🎯 추천 공유 전략

### 시나리오별 추천

**시나리오 1: 담당자가 기술에 익숙하지 않음**
→ **Netlify Drop + Google Drive**
- 가장 간단
- 드래그 앤 드롭만
- 30초 배포

**시나리오 2: 여러 담당자가 협업**
→ **GitHub + Notion**
- 버전 관리
- 협업 최적화
- 체계적

**시나리오 3: 정기적인 업데이트**
→ **GitHub + GitHub Actions (자동화)**
- 매월 1일 자동 배포
- 이메일 자동 발송
- 노력 최소화

**시나리오 4: 빠른 공유 (1회성)**
→ **Netlify Drop + ZIP 파일**
- 24시간 임시 링크
- 즉시 공유
- 0원

---

## 📊 비교표

| 방법 | 난이도 | 비용 | 협업 | 버전관리 | 추천도 |
|------|--------|------|------|----------|--------|
| Netlify Drop | ⭐ | 무료 | ❌ | ❌ | ⭐⭐⭐ |
| Netlify + 계정 | ⭐⭐ | 무료 | ⭐ | ❌ | ⭐⭐⭐⭐⭐ |
| GitHub Pages | ⭐⭐⭐ | 무료 | ✅ | ✅ | ⭐⭐⭐⭐⭐ |
| Google Drive | ⭐ | 무료 | ⭐ | ⭐ | ⭐⭐⭐ |
| Notion | ⭐⭐ | 무료 | ✅ | ❌ | ⭐⭐⭐⭐ |

---

## 🎊 완료 체크리스트

### 공유 준비 완료 확인:

- [ ] 프로젝트 파일 다운로드 (ZIP)
- [ ] Netlify 또는 GitHub Pages 배포
- [ ] 웹사이트 링크 확인
- [ ] Google Drive 폴더 생성 및 공유
- [ ] 담당자 이메일 작성
- [ ] 가이드 문서 첨부 (README, USAGE-GUIDE 등)
- [ ] Notion 페이지 생성 (선택)
- [ ] 동영상 가이드 녹화 (선택)
- [ ] 담당자 교육 일정 잡기
- [ ] 첫 업데이트 함께 진행

---

## 📞 지원

공유 과정에서 도움이 필요하시면:

**Editorial Office**
The Korean Society of Emergency Medicine

**TEL:** +82-31-709-0918  
**E-mail:** office@ceemjournal.org

---

## 🚀 다음 단계

1. ✅ 위 방법 중 하나 선택
2. ✅ 담당자에게 이메일 발송
3. ✅ 첫 업데이트 함께 진행
4. ✅ 월간 발행 시작!

**축하합니다! 이제 팀 전체가 CEEM Webzine을 관리할 수 있습니다! 🎉**

---

**Built with ❤️ for Clinical Excellence in Emergency Medicine**
