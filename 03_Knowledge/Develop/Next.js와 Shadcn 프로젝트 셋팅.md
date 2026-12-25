---
type: concept
created: '2026-12-25'
updated: '2026-12-25'
tags:
  - 지식
  - Next.js
  - Shadcn
  - 프런트엔드
  - 프로젝트셋팅
---

# Next.js와 Shadcn 프로젝트 셋팅

## 한 줄 정의

Node.js 환경에서 Next.js 프로젝트를 생성한 뒤 Shadcn 컴포넌트와 필요한 폼·아이콘 패키지를 설치하는 기본 셋업 절차입니다.

## 핵심 내용

- 먼저 `node -v`와 `npm -v`로 Node.js와 npm 실행 환경을 확인합니다.
- 프로젝트 루트에서 `npx create-next-app@latest .`로 Next.js 프로젝트를 생성합니다.
- `npm run dev`로 개발 서버를 시작합니다.
- `npx shadcn@latest init`으로 Shadcn 설정을 초기화합니다.
- 필요한 UI 컴포넌트는 `npx shadcn@latest add <컴포넌트명>`으로 추가합니다.
- 폼 검증과 아이콘은 별도 패키지로 설치할 수 있습니다.

## 상세 설명

새 프로젝트 생성 후 루트 디렉터리에서 개발 서버를 실행합니다. Shadcn은 사전 빌드된 컴포넌트를 프로젝트에 직접 추가하는 방식이므로 필요한 컴포넌트만 선택해 설치할 수 있습니다.

폼 검증을 사용할 때는 `@hookform/resolvers`와 `zod`, 아이콘을 사용할 때는 `@tabler/icons-react`를 함께 설치할 수 있습니다.

```bash
npm install @hookform/resolvers zod
npm install @tabler/icons-react
```

## 실제 활용

- 새 대시보드나 관리 화면의 기본 Next.js 및 UI 컴포넌트 구조를 빠르게 구성합니다.
- 폼 검증과 아이콘 의존성을 필요한 시점에 명시적으로 추가합니다.

## 사례

```bash
npx create-next-app@latest .
npx shadcn@latest init
npx shadcn@latest add button
npm run dev
```

## 관련 지식

- [[바이브 코딩 실무 워크플로우]]

## 참고 자료

- 원본: `09_Archive/Setting Project.md`

## 나의 생각
