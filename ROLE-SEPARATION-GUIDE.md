# 🔄 CEEM Webzine 역할 분담 및 동기화 가이드

> admin-advanced.html과 admin.html 간의 협업 방법

---

## 👥 역할 분담

### 🎨 관리자 A (당신) - 설정 관리자
**책임:** admin-advanced.html 관리
- 배지 추가/수정/삭제
- 섹션 제목 변경
- 테마 색상 변경
- 전체 설정 관리

### 📝 관리자 B (다른 담당자) - 콘텐츠 관리자
**책임:** admin.html 관리
- 월간 논문 입력
- Editor's Note 작성
- 이미지 업로드
- 웹사이트 배포
- 아카이브 저장

---

## ❓ 자동 업데이트 가능 여부

### 현재 상황:

**❌ 자동 업데이트 안 됨**

관리자 A가 admin-advanced.html에서 배지를 추가해도,  
관리자 B의 admin.html은 자동으로 업데이트되지 않습니다.

**이유:**
- 정적 HTML 파일 (데이터베이스 없음)
- 각 파일이 독립적
- 실시간 동기화 시스템 없음

---

## 💡 해결 방법

### 방법 1️⃣: 수동 동기화 (현재 방식)

#### 워크플로우:

```
📅 Day 1: 관리자 A (설정 변경)
─────────────────────────────────
1. admin-advanced.html 열기
2. 배지 추가 (예: "Resuscitation")
3. "내보내기" 탭 → CSS 코드 복사
4. GitHub/Netlify에서 css/style.css 수정
5. admin.html도 수정 (배지 옵션 추가)
6. Commit & Push

📅 Day 2: 관리자 B (콘텐츠 작성)
─────────────────────────────────
1. 웹사이트 접속
2. admin.html 열기 (자동으로 최신 버전)
3. 새 배지 "Resuscitation" 사용 가능 ✅
4. 논문 작성 및 배포
```

#### 장점:
- ✅ 추가 개발 불필요
- ✅ 지금 바로 사용 가능
- ✅ 간단함

#### 단점:
- ❌ 관리자 A가 2개 파일 수정 필요
- ❌ 배포 필요

---

### 방법 2️⃣: config.json 공유 (추천 ⭐⭐⭐⭐⭐)

#### 개념:

```
config.json (중앙 설정 파일)
    ↓
admin-advanced.html → 수정
    ↓
admin.html → 자동 로드 ✅
```

#### 구현:

**1. config.json 파일 생성** (이미 생성됨 ✅)

```json
{
  "badges": [
    {"id": "editor", "name": "Editor's Pick", "color": "#FF6B6B"},
    {"id": "resuscitation", "name": "Resuscitation", "color": "#FF6B9D"}
  ]
}
```

**2. admin.html 수정** (JavaScript 추가)

```javascript
// admin.html에 추가
window.onload = async function() {
    // config.json 로드
    const response = await fetch('config.json');
    const config = await response.json();
    
    // 배지 자동 생성
    loadBadgesFromConfig(config.badges);
};

function loadBadgesFromConfig(badges) {
    const badgeSelectors = document.querySelectorAll('.badge-selector');
    
    badgeSelectors.forEach(selector => {
        selector.innerHTML = '';
        badges.forEach(badge => {
            const option = document.createElement('div');
            option.className = 'badge-option';
            option.setAttribute('data-badge', badge.id);
            option.textContent = badge.name;
            selector.appendChild(option);
        });
    });
}
```

**3. admin-advanced.html 수정**

```javascript
// 설정 저장 시 config.json 업데이트
function saveConfig() {
    const configData = JSON.stringify(config, null, 2);
    // config.json 다운로드
    downloadFile('config.json', configData);
}
```

#### 워크플로우:

```
📅 Day 1: 관리자 A
─────────────────────────────────
1. admin-advanced.html 열기
2. 배지 추가 → "Resuscitation"
3. "설정 다운로드" 클릭
4. config.json 파일 저장
5. GitHub/Netlify에 config.json 업로드
6. CSS도 업데이트 (색상 적용)

📅 Day 2: 관리자 B
─────────────────────────────────
1. admin.html 열기
2. 자동으로 config.json 로드 ✅
3. 새 배지 "Resuscitation" 자동 표시 ✅
4. 논문 작성 및 배포
```

#### 장점:
- ✅ 자동 동기화
- ✅ admin.html 수정 불필요
- ✅ 중앙 관리

#### 단점:
- ❌ JavaScript 구현 필요 (30분)
- ❌ CSS는 여전히 수동 업데이트

---

### 방법 3️⃣: Google Sheets 연동 (고급)

#### 개념:

```
Google Sheets (온라인 스프레드시트)
    ↓
admin-advanced.html → 수정
    ↓
admin.html → 실시간 동기화 ✅
```

#### 구현:

**1. Google Sheets 생성**

| Badge ID | Badge Name | Color | Active |
|----------|-----------|-------|--------|
| editor | Editor's Pick | #FF6B6B | TRUE |
| resuscitation | Resuscitation | #FF6B9D | TRUE |

**2. Apps Script API 사용**

```javascript
// admin.html
const SHEET_URL = 'https://sheets.googleapis.com/v4/spreadsheets/...';

async function loadBadgesFromSheet() {
    const response = await fetch(SHEET_URL);
    const data = await response.json();
    // 배지 생성
}
```

#### 워크플로우:

```
📅 Day 1: 관리자 A
─────────────────────────────────
1. Google Sheets 열기
2. 새 행 추가: Resuscitation | #FF6B9D
3. 저장 (자동)

📅 Day 2: 관리자 B
─────────────────────────────────
1. admin.html 열기
2. 자동으로 Google Sheets에서 로드 ✅
3. 새 배지 즉시 사용 가능 ✅
```

#### 장점:
- ✅ 완전 자동 동기화
- ✅ 실시간 업데이트
- ✅ 웹 인터페이스 (Sheets)

#### 단점:
- ❌ Google API 설정 필요
- ❌ 복잡함

---

## 🎯 추천 방법

### 상황별 추천:

| 상황 | 추천 방법 |
|------|----------|
| 지금 바로 사용 | 방법 1 (수동) ⭐⭐⭐ |
| 중기적 해결 | 방법 2 (config.json) ⭐⭐⭐⭐⭐ |
| 장기적 해결 | 방법 3 (Google Sheets) ⭐⭐⭐⭐ |

### 우리 상황에는?

**방법 2 (config.json 공유) 추천!**

**이유:**
- ✅ 구현 시간: 30분
- ✅ 자동 동기화 가능
- ✅ 파일 기반 (간단)
- ✅ GitHub/Netlify와 호환

---

## 📋 방법 2 구현 가이드

### Step 1: config.json 사용 (이미 생성됨 ✅)

프로젝트 루트에 `config.json` 파일 있음

### Step 2: admin.html 수정

admin.html 하단에 JavaScript 추가 필요:

```javascript
<script>
// config.json에서 배지 로드
async function loadConfigBadges() {
    try {
        const response = await fetch('config.json');
        const config = await response.json();
        
        // 모든 배지 선택 영역 찾기
        const badgeSelectors = document.querySelectorAll('.badge-selector');
        
        badgeSelectors.forEach(selector => {
            // 기존 배지 제거
            selector.innerHTML = '';
            
            // config.json의 배지로 재생성
            config.badges.forEach(badge => {
                const option = document.createElement('div');
                option.className = 'badge-option';
                option.setAttribute('data-badge', badge.id);
                option.textContent = badge.name;
                option.style.borderColor = badge.color;
                
                // 클릭 이벤트
                option.addEventListener('click', function() {
                    this.classList.toggle('selected');
                });
                
                selector.appendChild(option);
            });
        });
        
        console.log('✅ 배지 로드 완료:', config.badges.length + '개');
    } catch (error) {
        console.error('❌ 배지 로드 실패:', error);
    }
}

// 페이지 로드 시 실행
window.addEventListener('DOMContentLoaded', loadConfigBadges);
</script>
```

### Step 3: admin-advanced.html 수정

"설정 다운로드" 기능이 이미 있음 ✅

### Step 4: 워크플로우

```
관리자 A:
1. admin-advanced.html → 배지 추가
2. "설정 다운로드" → config.json 저장
3. GitHub에 config.json 업로드
4. CSS도 업데이트 (css/style.css)

관리자 B:
1. admin.html 열기
2. 자동으로 최신 config.json 로드 ✅
3. 새 배지 사용!
```

---

## 🔧 현재 시스템 (수동 방식)

### 관리자 A (당신) 해야 할 일:

배지를 추가할 때:

```
1. admin-advanced.html 열기
2. 배지 관리 → 새 배지 추가
3. "변경사항 적용" 클릭
4. "내보내기" 탭 → CSS 코드 복사
5. css/style.css 수정 (GitHub/로컬)
6. admin.html도 수정 (배지 옵션 추가)
   - 논문 1 섹션
   - 논문 2 섹션
   - 논문 3 섹션
7. 배포 (GitHub/Netlify)
```

### 관리자 B (다른 담당자) 해야 할 일:

논문을 발행할 때:

```
1. admin.html 열기 (최신 버전 자동 로드)
2. 발행 정보 입력
3. Editor's Note 작성
4. 논문 3편 정보 입력
5. 배지 선택 (당신이 추가한 배지 포함)
6. 이미지 업로드
7. 배포
8. 아카이브 저장
```

---

## 💡 실전 시나리오

### 시나리오: "Resuscitation" 배지 추가

#### 수동 방식 (현재):

```
👨‍💻 관리자 A (30분):
1. admin-advanced.html → Resuscitation 추가
2. CSS 코드 생성 및 복사
3. css/style.css 수정
4. css/pdf-style.css 수정
5. admin.html 수정 (3곳)
6. GitHub Commit & Push

👩‍💼 관리자 B (즉시):
1. admin.html 새로고침
2. Resuscitation 배지 사용 가능 ✅
```

#### config.json 방식 (방법 2):

```
👨‍💻 관리자 A (5분):
1. admin-advanced.html → Resuscitation 추가
2. "설정 다운로드" → config.json 저장
3. GitHub에 config.json 업로드
4. CSS 수정 (색상용)

👩‍💼 관리자 B (즉시):
1. admin.html 열기
2. 자동으로 Resuscitation 로드 ✅
3. 즉시 사용 가능 ✅
```

---

## ✅ 권장 설정

### 지금 당장:

**수동 방식 사용**
- 이미 모든 파일 업데이트됨
- 바로 사용 가능
- 관리자 B에게 설명만 하면 됨

### 다음 주:

**config.json 방식 구현**
- admin.html에 JavaScript 추가 (30분)
- 테스트
- 다음 배지부터 자동화

---

## 📞 관리자 B에게 전달할 내용

```
안녕하세요,

CEEM Webzine 관리를 부탁드립니다.

📝 당신의 역할:
- admin.html에서 월간 논문 입력
- 이미지 업로드
- 웹사이트 배포
- 아카이브 저장

🎨 제 역할:
- admin-advanced.html에서 배지/테마 관리
- 배지를 추가하면 알려드리겠습니다
- CSS 업데이트는 제가 할게요

📁 파일:
- admin.html: https://your-site.com/admin.html
- 가이드: USAGE-GUIDE.md
- 배포: NETLIFY-DEPLOY.md

❓ 질문이 있으면 연락주세요!
```

---

## 🎊 결론

### 현재 상황:
- ❌ 자동 업데이트 안 됨
- ✅ 수동 동기화 가능
- ✅ 역할 분담 가능

### 개선 방법:
- ⭐⭐⭐⭐⭐ config.json 시스템 (추천)
- 30분 개발로 자동화 가능

### 지금 할 일:
1. 수동 방식으로 시작
2. 관리자 B에게 설명
3. 다음 주에 config.json 구현

---

**config.json 자동 동기화를 구현해드릴까요?** (30분 소요)
