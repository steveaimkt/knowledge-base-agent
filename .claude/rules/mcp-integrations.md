---
paths:
  - "**/*"
---

# MCP 도구 사용 규칙

## NotebookLM
- 작업 시작 전 `get_health` 호출로 서버 상태 & 인증 확인
- `list_notebooks` 호출 시 반환된 실제 ID 사용 (placeholder 금지)
- `ask_question` 호출 시:
  - `question` 필수, `notebook_id` 지정 권장
  - `session_id` 유지하여 후속 질문 시 컨텍스트 보존
  - 응답에 소스 인용 포함 시 원본 문서명 표시
- `add_notebook` 호출 시: `url`, `name`, `description`, `topics` 필수
- `select_notebook` 호출 시: `id` 필수 (라이브러리에 등록된 노트북 ID)
- 인증 실패 시: `setup_auth` → `get_health` 순서로 복구

## Discord
- 비관리자 응답은 `send_draft` 필수 (기존 모더레이션 정책 준수)
- 관리자 응답은 `reply` 도구로 직접 전송
- 긴 답변은 요약 + "자세히 알려면 /ask 명령어를 사용하세요" 안내
