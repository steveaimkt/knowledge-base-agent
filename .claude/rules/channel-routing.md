---
paths:
  - "**/*"
---

# 채널별 라우팅 규칙

## 디스코드 메시지 처리
1. 메시지 수신 시 `config/channel-map.json` 참조
2. 해당 채널에 매핑된 노트북으로 질의
3. 매핑 없는 채널은 `defaultNotebook`으로 검색

## 응답 모드
- **direct**: 관리자 채널 — reply 도구로 직접 답변
- **moderated**: 일반 채널 — send_draft로 관리자 승인 후 답변

## 알림 전달
- 채널의 `notifications` 배열에 설정된 알림만 해당 채널로 전달
- 알림 형식: 요약(summary), 전문(full), 파일 첨부(attachment)
