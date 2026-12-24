---
description: MyKnowledge 00_Inbox의 미처리 Markdown 자료를 분석해 지식 노트로 정리하고 09_Archive로 이동
---

다음 지침에 따라 MyKnowledge 볼트의 Inbox를 일괄 처리하세요.

1. `.agents/skills/inbox/SKILL.md`와 `08_System/Prompts/05-Inbox-to-Knowledge.md`를 읽고 적용합니다.
2. `00_Inbox`에서 `Inbox.md`를 제외한 미처리 `.md` 파일을 찾고, 이미 처리된 파일은 YAML과 작업 로그를 대조해 제외합니다.
3. 각 파일의 핵심 개념, 출처, 사실/의견을 분석하고 `03_Knowledge`의 기존 노트와 중복 여부를 확인합니다.
4. 신규 노트 또는 기존 노트 통합 계획, 내부 링크, `04_Sources` 연결, 변경할 파일 목록을 한국어로 먼저 보고합니다.
5. 사용자 승인을 받은 작업만 실행합니다.
6. 승인된 원본의 YAML(`status`, `processed_date`, `linked_notes`)을 업데이트하고 `09_Archive`로 이동합니다.
7. `08_System/Logs/AI-Work-Log.md`에 작업 목적, 변경 파일, 승인 여부를 기록합니다.
8. 추측하지 않고 모든 분석 및 보고는 한국어로 작성합니다.
