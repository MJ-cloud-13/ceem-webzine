# 🔄 config.json 자동 동기화 가이드

## 📌 핵심 개념

`admin-advanced.html`에서 배지를 추가하면 → `config.json` 저장 → `admin.html`이 자동으로 감지!

---

## ✅ 작동 원리

```
┌─────────────────────┐
│ admin-advanced.html │  → 배지 관리, 색상 변경
│   (고급 관리자)      │  → config.json 생성
└─────────────────────┘
          ↓
    config.json (중앙 설정 파일)
          ↓
┌─────────────────────┐
│     admin.html      │  → config.json 자동 로드
│   (기본 관리자)      │  → 배지 목록 동기화
└─────────────────────┘
```

---

## 🚀 사용 방법

### 1️⃣ 배지 추가하기 (admin-advanced.html)

```
1. admin-advanced.html 열기
2. "배지 관리" 탭 클릭
3. 새 배지 추가:
   - 이름: Resuscitation
   - 색상: #FF6B9D
4. "변경사항 적용" 클릭
5. "내보내기" 탭 → "설정 다운로드" 클릭
```

**결과**: `config.json` 파일이 다운로드됩니다.

---

### 2️⃣ config.json 배포하기

#### 방법 A: GitHub 배포 (추천)

```bash
# 1. 다운로드한 config.json을 프로젝트 루트에 복사
cp ~/Downloads/config.json ./

# 2. Git에 추가 & 커밋
git add config.json
git commit -m "Add Resuscitation badge to config"

# 3. 푸시 (자동 배포)
git push origin main
```

✅ **완료!** Netlify가 자동으로 배포하고, 다른 관리자의 `admin.html`에서 새 배지를 바로 볼 수 있습니다.

---

#### 방법 B: Netlify Drop (수동)

```
1. https://app.netlify.com/drop 접속
2. config.json을 프로젝트 폴더에 추가
3. 전체 폴더를 드래그 앤 드롭
```

---

### 3️⃣ 다른 관리자가 확인하기 (admin.html)

```
1. 사이트 새로고침 (Ctrl + F5)
2. admin.html 열기
3. "배지 선택" 클릭
4. ✅ "Resuscitation" 배지가 자동으로 보임!
```

---

## 🎯 실전 예제

### 시나리오: "Toxicology" 배지 추가

#### 관리자 A (admin-advanced.html 담당)

```
1. admin-advanced.html 열기
2. 배지 관리 → 새 배지 추가
   - 이름: Toxicology
   - 색상: #9B59B6 (보라색)
3. 변경사항 적용 → 설정 다운로드 (config.json)
4. GitHub에 푸시 (또는 Netlify Drop)
```

#### 관리자 B (admin.html 담당)

```
1. 사이트 새로고침
2. admin.html 열기
3. 논문 1 → 배지 선택 클릭
4. ✅ "Toxicology" 배지가 목록에 나타남!
```

---

## 🔍 config.json 구조

```json
{
  "publication": {
    "vol": 12,
    "issue": 4,
    "date": "December 2025"
  },
  "badges": [
    {
      "id": "editor",
      "name": "Editor's Pick",
      "color": "#FF6B6B"
    },
    {
      "id": "resuscitation",
      "name": "Resuscitation",
      "color": "#FF6B9D"
    }
  ],
  "sections": {
    "editorsNote": "Editor's Note",
    "majorPapers": "Major Papers of the Month"
  }
}
```

---

## ⚠️ 중요 사항

### ✅ 해야 할 것

- `config.json`을 프로젝트 루트에 배치
- 배지 추가 시 CSS도 함께 업데이트 (admin-advanced.html의 "내보내기" 탭 참고)
- 변경 후 팀원에게 알림

### ❌ 하지 말아야 할 것

- `config.json`을 수동으로 편집 (admin-advanced.html 사용 권장)
- 파일명 변경 (`config.json` 고정)
- 배포하지 않고 로컬에만 저장

---

## 🐛 문제 해결

### 문제 1: admin.html에서 배지가 보이지 않음

**해결책:**
```
1. config.json이 프로젝트 루트에 있는지 확인
2. 브라우저 캐시 삭제 (Ctrl + Shift + Delete)
3. 사이트 새로고침 (Ctrl + F5)
4. 개발자 도구 → Console 탭에서 오류 확인
```

**예상 로그:**
```
✅ 배지 목록 로드 완료: (6) [...]
```

---

### 문제 2: config.json 로드 실패

**오류 메시지:**
```
❌ config.json 로드 실패: Failed to fetch
```

**해결책:**
1. 파일명이 정확히 `config.json`인지 확인
2. 프로젝트 루트 경로에 있는지 확인
3. Netlify 배포 시 파일이 포함되었는지 확인

---

### 문제 3: 배지 색상이 적용되지 않음

**해결책:**
```
1. css/style.css에 배지 CSS 추가 필요
2. admin-advanced.html → 내보내기 탭
3. "CSS 코드 복사" 클릭
4. css/style.css의 :root 섹션에 붙여넣기
5. 배포
```

---

## 📋 체크리스트

### 배지 추가 시 확인 사항

- [ ] admin-advanced.html에서 배지 추가
- [ ] 변경사항 적용 클릭
- [ ] config.json 다운로드
- [ ] CSS 코드도 함께 복사 (내보내기 탭)
- [ ] config.json을 프로젝트 루트에 추가
- [ ] css/style.css에 배지 CSS 추가
- [ ] GitHub 푸시 (또는 Netlify Drop)
- [ ] 사이트 새로고침 후 admin.html에서 확인
- [ ] 팀원에게 변경사항 공유

---

## 💡 팁

### 1. 배지 색상 미리보기
```
admin-advanced.html의 "배지 관리" 탭에서:
- 색상 변경 시 실시간 미리보기
- 여러 색상 비교 가능
```

### 2. 백업
```bash
# config.json 백업하기
cp config.json config.backup.json
```

### 3. 버전 관리
```
config.json 파일명에 날짜 포함:
- config-2025-02-12.json
- 변경 이력 추적 용이
```

---

## 📞 추가 도움

- **ADMIN-ADVANCED-GUIDE.md**: admin-advanced.html 전체 사용 가이드
- **SHARING-GUIDE.md**: 팀원과 협업하는 방법
- **README.md**: 프로젝트 전체 개요

---

**마지막 업데이트**: 2025년 2월 12일  
**버전**: 1.0.0
