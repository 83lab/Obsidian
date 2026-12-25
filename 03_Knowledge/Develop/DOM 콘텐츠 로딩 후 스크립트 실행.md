---
type: concept
created: '2026-12-25'
updated: '2026-12-25'
tags:
  - 지식
  - JavaScript
  - DOM
  - DOMContentLoaded
  - 스크립트실행
---

# DOM 콘텐츠 로딩 후 스크립트 실행

## 한 줄 정의

HTML 문서의 DOM 구성이 끝난 시점에 스크립트를 실행하는 브라우저 이벤트와 jQuery 방식입니다.

## 핵심 내용

- `DOMContentLoaded`는 HTML 문서와 DOM 구조가 준비된 시점을 나타냅니다.
- DOM을 선택하거나 조작하는 스크립트는 이 시점 이후 실행하는 것이 안전합니다.
- 순수 JavaScript는 `document.addEventListener('DOMContentLoaded', ...)`를 사용합니다.
- jQuery는 `$(document).ready(...)`를 사용해 같은 시점을 처리할 수 있습니다.

## 상세 설명

스크립트가 DOM보다 먼저 로드되더라도 `DOMContentLoaded` 핸들러 안에서 실행하면 필요한 요소가 아직 없는 문제를 줄일 수 있습니다. 다만 이미 DOM이 준비된 뒤 스크립트가 실행되는 경우에는 이 이벤트를 기다리면 늦게 실행될 수 있으므로 실행 시점을 함께 확인해야 합니다.

## 실제 활용

- 페이지가 완전히 구성된 뒤 헤더, 폼, 버튼 등의 요소에 이벤트를 연결합니다.
- 스크립트의 DOM 의존성과 로드 순서를 명확하게 관리합니다.

## 사례

```javascript
document.addEventListener('DOMContentLoaded', function () {
  // DOM 조작
});
```

jQuery에서는 다음과 같이 실행합니다.

```javascript
$(document).ready(function () {
  // DOM 조작
});
```

## 관련 지식

- [[스크롤 방향에 따른 요소 표시 전환]]
- [[SMART 목표 실행 기법]]
- [[검증된 콘텐츠 패턴 재활용 전략]]
- [[디지털 콘텐츠 판매와 자산화]]
- [[콘텐츠 검증 순서와 퍼널 확장 전략]]
- [[콘텐츠 판매에 필요한 요소]]
- [[크리에이터 분야별 콘텐츠 전략]]

## 참고 자료

- 원본: `09_Archive/DOMContentLoaded.md`

## 나의 생각
