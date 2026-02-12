# ✅ 자동 동기화 시스템 테스트 체크리스트

## 📋 배포 전 확인 사항

### 1️⃣ 파일 확인
- [ ] `config.json` 파일이 프로젝트 루트에 있음
- [ ] `admin.html` 업데이트됨 (동적 배지 로딩)
- [ ] `admin-advanced.html` 업데이트됨 (config.json 생성)
- [ ] `css/style.css`에 모든 배지 CSS 포함
- [ ] `css/pdf-style.css`에 모든 배지 CSS 포함

### 2️⃣ 배지 CSS 확인
css/style.css의 :root 섹션:
```css
:root {
    /* ... 기존 색상 ... */
    --resuscitation: #FF6B9D; /* ⭐ 추가됨 */
}
```

css/style.css의 배지 클래스:
```css
.badge-resuscitation {
    background: var(--resuscitation);
    color: white;
}
```

---

## 🧪 테스트 시나리오

### 시나리오 1: 새 배지 추가

#### admin-advanced.html에서 (당신)
1. [ ] admin-advanced.html 열기
2. [ ] "배지 관리" 탭 클릭
3. [ ] 새 배지 추가:
   - 이름: Test Badge
   - 색상: #9B59B6
4. [ ] "변경사항 적용" 클릭
5. [ ] "내보내기" 탭 → "CSS 코드 복사"
6. [ ] css/style.css에 붙여넣기
7. [ ] "설정 다운로드" 클릭
8. [ ] config.json 다운로드 확인
9. [ ] 프로젝트 루트에 config.json 복사
10. [ ] GitHub 푸시 (또는 Netlify Drop)

#### admin.html에서 (다른 관리자)
1. [ ] 사이트 새로고침 (Ctrl + F5)
2. [ ] admin.html 열기
3. [ ] 개발자 도구 → Console 탭 열기
4. [ ] "✅ 배지 목록 로드 완료" 메시지 확인
5. [ ] "논문 1" 섹션으로 스크롤
6. [ ] "배지 선택" 클릭
7. [ ] ✅ "Test Badge" 배지가 목록에 보임
8. [ ] 배지 클릭하여 선택
9. [ ] 배지 색상이 #9B59B6로 표시됨

---

### 시나리오 2: 기존 배지 색상 변경

#### admin-advanced.html에서
1. [ ] "배지 관리" 탭
2. [ ] "Resuscitation" 배지 선택
3. [ ] 색상을 #FF1493으로 변경
4. [ ] 변경사항 적용 → config.json 다운로드
5. [ ] CSS 코드 복사 → css/style.css 업데이트
6. [ ] 배포

#### admin.html에서
1. [ ] 새로고침
2. [ ] "Resuscitation" 배지 색상이 변경됨
3. [ ] ✅ 새 색상으로 표시

---

## 🐛 문제 해결 테스트

### 문제 1: "배지가 보이지 않음"

**재현 단계:**
1. [ ] config.json 없이 admin.html 열기

**예상 결과:**
- Console에 "❌ config.json 로드 실패" 표시
- 기본 배지 목록 사용 (Editor's Pick, Review Article 등)

**해결 확인:**
1. [ ] config.json을 프로젝트 루트에 추가
2. [ ] 새로고침
3. [ ] ✅ 배지 정상 표시

---

### 문제 2: "배지 색상이 안 나옴"

**재현 단계:**
1. [ ] config.json에는 배지가 있지만
2. [ ] css/style.css에 CSS가 없음

**예상 결과:**
- 배지 이름은 보이지만 배경색이 회색

**해결 확인:**
1. [ ] admin-advanced.html → 내보내기 → CSS 코드 복사
2. [ ] css/style.css에 붙여넣기
3. [ ] 배포
4. [ ] ✅ 색상 정상 표시

---

## 📊 최종 확인 체크리스트

### 배포 후 확인
- [ ] https://your-site.netlify.app/admin.html 접속
- [ ] 개발자 도구 → Console 탭에서 오류 없음
- [ ] "배지 선택" 클릭 시 모든 배지 표시
- [ ] 각 배지의 색상이 정확함
- [ ] 배지 클릭 시 선택/해제 토글 작동

### 협업 테스트
- [ ] 다른 관리자에게 admin.html URL 전달
- [ ] 다른 관리자가 새 배지 확인
- [ ] 문제없이 배지 선택 가능

---

## ✅ 성공 기준

1. **자동 로딩**: admin.html이 config.json에서 배지를 자동으로 가져옴
2. **실시간 반영**: config.json 업데이트 시 새로고침만으로 변경사항 보임
3. **오류 처리**: config.json 없을 때 기본 배지 사용
4. **색상 표시**: 모든 배지의 색상이 정확히 표시됨
5. **협업 가능**: 다른 관리자가 파일 수정 없이 사용 가능

---

## 📝 테스트 완료 보고

### 테스트 일시
- 날짜: _______________
- 테스터: _______________

### 결과
- [ ] ✅ 모든 테스트 통과
- [ ] ⚠️ 일부 이슈 발견 (아래에 기록)
- [ ] ❌ 주요 문제 발견

### 발견된 이슈
```
1. 
2. 
3. 
```

### 추가 코멘트
```


```

---

**버전**: 1.0.0  
**마지막 업데이트**: 2025년 2월 12일
