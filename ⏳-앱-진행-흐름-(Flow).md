## 1. 초기 구동
- **브라우저 로딩 → `index.html` 실행**
- `index.js`에서 **사이드바 생성** 및 **라우팅 처리 연결**
- `DOMContentLoaded` 이벤트 발생 시:
  - 사이드바에서 문서 트리 불러오기 (`listDocuments`)
  - URL 확인 후 현재 문서 선택 (`parseDocumentId`)

---

## 2. 사이드바 (Sidebar)
- 사용자가 사이드바에서 동작을 선택:
  - **문서 선택** → `navigate("/documents/:id")` 실행
  - **문서 생성(루트/하위)** → API 호출(`createDocument`) → 트리 갱신 후 새 문서 선택
  - **문서 삭제** → API 호출(`deleteDocument`) → 트리 갱신 및 선택 해제

➡️ 선택 결과는 `onSelect` 콜백을 통해 **라우터**로 전달

---

## 3. 라우팅 (Router)
- `navigate(path)` 실행 시:
  - URL을 `history.pushState`로 변경
  - `handleRoute()` 호출
- `handleRoute()`:
  - URL에서 문서 ID 추출 (`parseDocumentId`)
  - 에디터에 해당 문서 열기 (`openDocument`)

---

## 4. 에디터 (Editor)
- `openDocument(id)`:
  - `getDocument(id)` API 호출 → 제목/내용 불러오기
  - 에디터에 데이터 세팅
- 사용자가 입력 시:
  - 디바운스로 1초 후 자동 저장(`updateDocument`)
  - 저장 성공 시 사이드바에 이벤트 전달 → `documentTitleUpdated`

---

## 5. 이벤트 동기화
- **사이드바와 에디터가 이벤트로 연결됨**
  - 에디터 저장 성공 → `window.dispatchEvent("documentTitleUpdated")`
  - 사이드바가 이 이벤트를 수신 → 트리에서 제목 갱신 후 다시 렌더링
- **뒤로가기/앞으로가기(popstate)**  
  - 라우터 → 에디터 열기
  - 사이드바 선택 상태 동기화

---

## 📊 흐름도 다이어그램

```
[사용자] 
   │
   ▼
브라우저 로드 → index.js 초기화
   │
   ▼
사이드바.load() ←→ API.listDocuments()
   │
   ▼
문서 선택/추가/삭제
   │
   ▼
navigate("/documents/:id") → router.handleRoute()
   │
   ▼
Editor.openDocument(id) ←→ API.getDocument(id)
   │
   ▼
사용자 입력 (디바운스)
   │
   ▼
API.updateDocument() → 성공 시 이벤트 dispatch
   │
   ▼
Sidebar.updateTitle() ← 이벤트 수신
```

<br/>