---
name: inbox
description: >-
  MyKnowledge 볼트의 00_Inbox 폴더에 있는 미처리 Markdown 자료를 분석해
  03_Knowledge 지식 노트로 정리하거나 기존 노트에 통합한 뒤, 원본을 09_Archive로 이동하는 일괄 처리 스킬.
---

# Inbox 일괄 처리

## 기본 지침

- 세부 분석·작성·상태 관리 규칙은 `08_System/Prompts/05-Inbox-to-Knowledge.md`를 따릅니다.
- 모든 분석과 보고, 작성 결과는 한국어로 작성하며 확인되지 않은 정보는 추측하지 않습니다.
- 새로 생성하는 지식 노트의 파일명은 직관적인 **한국어**(통용되는 기술 용어 제외)로 작성합니다.
- 원본 Inbox 파일은 삭제하지 않고, 처리 완료 후 `09_Archive` 폴더로 이동합니다.
- 사용자 승인 없이 파일을 생성·수정·이동·삭제하지 않습니다.

## 실행 절차

1. **미처리 파일 검색**: `00_Inbox`에서 `Inbox.md`를 제외한 `.md` 파일을 찾고, 원본 YAML(`status: 처리 완료`) 및 `08_System/Logs/AI-Work-Log.md` 이력을 대조해 이미 처리된 파일을 제외합니다.
2. **분석 및 중복 확인**: 새 파일의 핵심 개념·출처·사실/의견을 분석하고 `03_Knowledge` 기존 노트와 중복 여부를 확인합니다.
3. **계획 보고 및 승인 요청**: 신규 생성(`07_Templates/Concept.md` 준수) 또는 기존 노트 통합 계획, 내부 링크(`[[노트명]]`), `04_Sources` 연결, 변경 대상 파일 목록을 먼저 보고하고 **사용자 승인**을 받습니다.
4. **실행 및 기록**: 승인된 작업만 실행한 뒤, 원본 Inbox 파일의 YAML 상태(`status`, `processed_date`, `linked_notes`)를 업데이트하고 `09_Archive` 폴더로 이동하며, `08_System/Logs/AI-Work-Log.md` 작업 로그를 기록합니다.
