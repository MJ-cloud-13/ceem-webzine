# 📝 admin.html 작업 흐름 가이드

## 🎯 배지가 변경되지 않는 이유

**문제**: admin.html에서 배지를 선택하고 "웹 버전 미리보기"를 눌러도 배지가 바뀌지 않음

**원인**: admin.html은 **데이터 입력 도구**일 뿐, 직접 index.html을 수정하지 않습니다!

---

## ✅ 올바른 작업 흐름

### 1단계: admin.html에서 데이터 입력
```
1. admin.html 열기
2. 발행 정보 입력 (Vol, Issue, Date)
3. 논문 1, 2, 3 정보 입력:
   - 배지 선택 (클릭해서 선택)
   - 제목, 저자, 저널, Abstract, PEARL, DOI
4. "HTML 다운로드" 버튼 클릭
```

### 2단계: 생성된 HTML 확인
```
1. "HTML 코드를 새 창에서 보시겠습니까?" → "확인" 클릭
2. 새 창에 HTML 코드가 표시됨
3. 전체 선택 (Ctrl + A) → 복사 (Ctrl + C)
```

### 3단계: index.html에 붙여넣기
```
1. index.html 파일 열기 (텍스트 에디터)
2. 해당 섹션 찾기:
   - 발행 정보 부분
   - Editor's Note 부분
   - 논문 카드 부분
3. 기존 내용 삭제 → 새 HTML 붙여넣기
4. 저장
```

### 4단계: 배포
```
1. GitHub 푸시
   또는
2. Netlify Drop으로 업로드
```

---

## 🔧 실전 예제

### 예제: "Resuscitation" 배지 적용하기

#### admin.html에서:
```
논문 1:
1. "배지 선택" 영역에서 "Resuscitation" 클릭 (선택됨)
2. 제목: "Advanced Cardiac Life Support Update"
3. 저자: Dr. John Smith
4. ... (나머지 정보 입력)
5. "HTML 다운로드" 클릭
```

#### 생성된 HTML (일부):
```html
<article class="paper-card">
    <div class="paper-header">
        <div class="badges">
            <span class="badge badge-resuscitation">Resuscitation</span>
        </div>
        <h3 class="paper-title">Advanced Cardiac Life Support Update</h3>
        ...
    </div>
</article>
```

#### index.html에 적용:
```
1. index.html 열기
2. 기존 논문 1의 <article class="paper-card"> 섹션 찾기
3. 전체 삭제
4. 새 HTML 붙여넣기
5. 저장 → 배포
```

---

## ⚡ 빠른 방법: 직접 수정

배지만 바꾸고 싶다면 index.html을 직접 수정하세요:

### Before:
```html
<div class="badges">
    <span class="badge badge-editor">Editor's Pick</span>
</div>
```

### After:
```html
<div class="badges">
    <span class="badge badge-resuscitation">Resuscitation</span>
</div>
```

---

## 📋 배지 클래스 이름 참고

| 배지 이름 | CSS 클래스 |
|----------|-----------|
| Editor's Pick | `badge-editor` |
| Review Article | `badge-article` |
| Imaging | `badge-imaging` |
| Emergency Medical Services | `badge-ems` |
| Digital Health & Informatics | `badge-digital` |
| Resuscitation | `badge-resuscitation` |

---

## 🎯 미리보기 vs 실제 배포

### "웹 버전 미리보기" 버튼
- **현재 index.html**을 새 탭에서 엽니다
- admin.html의 변경사항은 **반영되지 않음**
- 단순히 현재 상태를 확인하는 용도

### 실제로 반영하려면:
1. "HTML 다운로드" 클릭
2. 생성된 HTML을 index.html에 붙여넣기
3. 저장 → 배포

---

## 💡 자동화 계획 (향후)

현재는 수동으로 복사/붙여넣기가 필요하지만, 향후 다음 기능을 추가할 수 있습니다:

### 옵션 1: 로컬 스토리지 연동
```javascript
// index.html이 로드될 때
const savedData = localStorage.getItem('ceemNewsletterData');
if (savedData) {
    // 자동으로 데이터를 표시
}
```

### 옵션 2: JSON 파일 기반
```javascript
// index.html이 data.json을 로드
fetch('newsletter-data.json')
    .then(response => response.json())
    .then(data => renderNewsletter(data));
```

### 옵션 3: GitHub Actions
```yaml
# .github/workflows/deploy.yml
# JSON 파일 변경 감지 → 자동으로 HTML 생성 → 배포
```

---

## 🔍 문제 해결

### Q1: 배지가 회색으로 나와요
**A**: CSS가 누락되었습니다.
```css
/* css/style.css에 추가 */
.badge-resuscitation {
    background: #FF6B9D;
    color: white;
}
```

### Q2: HTML 다운로드를 눌렀는데 아무 일도 안 일어나요
**A**: 
1. 개발자 도구 → Console 탭 확인
2. "생성된 HTML:" 로그 확인
3. JSON 파일이 다운로드 폴더에 있는지 확인

### Q3: 생성된 HTML이 깨져 보여요
**A**: 
1. UTF-8 인코딩 확인
2. 특수문자(< > & 등)가 제대로 변환되었는지 확인
3. HTML 유효성 검사 (validator.w3.org)

---

## 📚 관련 문서

- **[CONFIG-SYNC-GUIDE.md](CONFIG-SYNC-GUIDE.md)**: 배지 자동 동기화
- **[ADMIN-ADVANCED-GUIDE.md](ADMIN-ADVANCED-GUIDE.md)**: 고급 관리자 페이지
- **[SOLUTION-SUMMARY.md](SOLUTION-SUMMARY.md)**: 전체 시스템 요약

---

**마지막 업데이트**: 2025년 2월 12일  
**버전**: 1.0.0
