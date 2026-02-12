# 🚀 Netlify 배포 가이드

## 📦 배포할 파일 목록

현재 프로젝트는 다음 파일들로 구성되어 있습니다:

```
프로젝트 폴더/
├── index.html              ✅ 필수
├── newsletter-pdf.html     ✅ 필수
├── admin.html             ✅ 필수
├── css/
│   ├── style.css          ✅ 필수
│   └── pdf-style.css      ✅ 필수
├── js/
│   └── main.js            ✅ 필수
├── images/
│   └── ceem-logo-original.png  ✅ 필수
├── README.md              ℹ️ 선택
└── USAGE-GUIDE.md         ℹ️ 선택
```

---

## 🎯 배포 방법 (3가지)

### 방법 1: Netlify Drop (가장 쉬움!)

#### 단계 1: 프로젝트 다운로드
현재 Preview 화면에서:
1. **Files 탭** 클릭
2. **Download All Files** 버튼 클릭
3. ZIP 파일 다운로드
4. ZIP 파일 압축 해제

#### 단계 2: Netlify 업로드
1. https://app.netlify.com/drop 접속
2. **압축 해제된 폴더**를 드래그 & 드롭
3. 업로드 완료 대기 (30초~1분)
4. 🎉 완료! 링크가 생성됩니다

```
예시 링크:
https://musical-panda-123abc.netlify.app/
```

---

### 방법 2: Netlify CLI (터미널 사용)

#### 설치:
```bash
npm install -g netlify-cli
```

#### 배포:
```bash
# 프로젝트 폴더로 이동
cd ceem-webzine

# Netlify 로그인
netlify login

# 배포
netlify deploy --prod
```

---

### 방법 3: GitHub → Netlify 연동 (자동 배포)

#### 단계 1: GitHub에 업로드
1. GitHub 계정 생성
2. 새 Repository 만들기
3. 모든 파일 업로드

#### 단계 2: Netlify 연결
1. Netlify 계정 생성
2. "New site from Git" 클릭
3. GitHub Repository 선택
4. Deploy 클릭

**장점:** 파일 수정 시 자동 재배포!

---

## 💾 현재 프로젝트 다운로드 방법

### A. Preview에서 직접 다운로드

**현재 작업 화면에서:**

1. 좌측 **Files** 탭 클릭
2. 각 파일 우클릭 → **Download** 선택

**또는**

3. **Download All** 버튼이 있다면 클릭

---

### B. ZIP 파일로 일괄 다운로드

**필요한 파일만 선택해서 ZIP으로 압축:**

```
필수 파일:
☑️ index.html
☑️ newsletter-pdf.html
☑️ admin.html
☑️ css/ 폴더 (전체)
☑️ js/ 폴더 (전체)
☑️ images/ 폴더 (전체)
```

---

## 📋 체크리스트

배포 전 확인사항:

- [ ] `index.html` 파일 존재
- [ ] `newsletter-pdf.html` 파일 존재
- [ ] `admin.html` 파일 존재
- [ ] `css/` 폴더 및 파일들
- [ ] `js/` 폴더 및 파일들
- [ ] `images/` 폴더 및 로고 파일
- [ ] 브라우저에서 `index.html` 정상 작동 확인

---

## 🎬 실전 예시

### 시나리오 1: 지금 바로 배포하기

```
1. Preview의 Publish 탭 클릭
2. "Deploy" 버튼 클릭
3. 자동으로 호스팅 서비스 제공
4. 링크 복사하여 공유
```

### 시나리오 2: 로컬에서 작업 후 배포

```
1. 모든 파일을 한 폴더에 정리
   ceem-webzine/
   ├── index.html
   ├── newsletter-pdf.html
   ├── admin.html
   ├── css/
   ├── js/
   └── images/

2. https://app.netlify.com/drop 접속

3. ceem-webzine 폴더를 드래그 & 드롭

4. 완료!
```

---

## 🔍 문제 해결

### Q: 파일을 어디서 다운로드하나요?
**A:** 현재 Preview 화면에서:
- Files 탭 → 각 파일 다운로드
- 또는 Publish 탭 → 자동 배포

### Q: 폴더 구조가 복잡해요
**A:** 최소 필수 파일만:
```
프로젝트/
├── index.html
├── newsletter-pdf.html
├── admin.html
├── css/style.css
├── css/pdf-style.css
├── js/main.js
└── images/ceem-logo-original.png
```

### Q: 드래그가 안 돼요
**A:** 
1. ZIP 파일 압축 해제 확인
2. **폴더 전체**를 드래그 (파일만 X)
3. 또는 Netlify CLI 사용

---

## 🎉 배포 완료 후

배포가 완료되면:

```
✅ 웹 버전:
https://your-site-name.netlify.app/

✅ PDF 버전:
https://your-site-name.netlify.app/newsletter-pdf.html

✅ 관리자:
https://your-site-name.netlify.app/admin.html
```

이 링크들을 팀원들에게 공유하세요!

---

## 📞 추가 도움

- Netlify 가이드: https://docs.netlify.com/site-deploys/create-deploys/
- GitHub Pages 가이드: https://pages.github.com
- 이 프로젝트 문서: `README.md`

---

**배포 성공을 기원합니다! 🚀**
