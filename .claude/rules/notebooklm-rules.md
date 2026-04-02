---
paths:
  - "**/*"
---

# NotebookLM MCP 사용 규칙

## 작업 전 필수 확인
- 모든 NotebookLM 작업 전 `get_health` 호출로 서버 상태 확인
- `authenticated: false`이면 `setup_auth` 도구로 Google 로그인 안내
- 인증 실패 반복 시: `cleanup_data(confirm: true, preserve_library: true)` → `setup_auth` 순서

## 도구별 호출 규칙

### 질의 (ask_question)
- `question` 필수 — 명확하고 구체적으로 변환 (필요시 원문 보완)
- `notebook_id` 지정 권장 — `config/knowledge-sources.json`의 실제 ID 사용
- `session_id` — 첫 질의 시 반환된 값을 후속 질문에 재사용 (컨텍스트 유지)
- 응답에 소스 인용(citations) 포함 시 원본 문서 이름 함께 표시

### 노트북 관리
- `list_notebooks` — 작업 시작 시 호출하여 실제 라이브러리 상태 확인
- `add_notebook(url, name, description, topics)` — 새 노트북 등록 시 4개 필드 필수
- `select_notebook(id)` — 기본 노트북 설정 시
- `get_notebook(id)` — 특정 노트북 상세 정보 확인 시
- `update_notebook(id, ...)` — 메타데이터 수정 시
- `remove_notebook(id)` — 라이브러리에서 제거 시

### 세션 관리
- `list_sessions` — 활성 세션 확인
- `close_session(session_id)` — 작업 완료 후 세션 정리
- `reset_session(session_id)` — 대화 히스토리 초기화 (세션 유지)

## 노트북 선택 규칙
- `config/knowledge-sources.json`의 `searchOrder` 순서대로 검색
- 질문 카테고리에 맞는 노트북 우선 선택
- 첫 노트북 답변이 불충분하면 다음 노트북으로 순차 검색
- `config/channel-map.json`에 채널별 매핑이 있으면 해당 노트북 우선

## 에러 처리
- MCP 서버 미응답 시: "NotebookLM 서버에 연결할 수 없습니다. get_health로 상태를 확인해주세요." 안내
- 노트북 ID 오류 시: `list_notebooks`로 유효 ID 재확인
- 빈 응답 시: "해당 노트북에서 관련 정보를 찾지 못했습니다" 표시 후 다음 노트북 검색
- 인증 만료 시: `re_auth` 도구로 재인증 시도
