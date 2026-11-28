# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트

쉬는 시간에 컴퓨터 브라우저에서 혼자 푸는 4지선다 상식 퀴즈 게임. 문서와 화면 글은 한국어다.

- `PRD.md`: 요구사항 기준 문서. `(제안)`은 사용자가 요청하지 않은 기본값이라는 표시다.
- `STEPS.md`: 뼈대 → 기능 → 디자인 → 점검 4단계 체크리스트. 직접 확인한 항목만 체크한다.

동작이나 화면을 바꾸면 두 문서도 맞춰 고친다.

## 제약

- 결과물은 `index.html` 파일 하나다 (HTML·CSS·JS 모두 포함). 인터넷 없이 파일을 바로 열어 동작해야 하므로 외부 스크립트, 글꼴, 이미지를 넣지 않는다.
- 저장은 `localStorage`만 쓴다.
- 빌드, 린트, 자동 테스트는 없다. `index.html`을 브라우저로 열어 확인한다.

## 확인할 때 주의

- Claude 앱의 파일 미리보기는 `data:` 주소라서 `localStorage`가 `SecurityError`를 낸다. 저장 관련 확인은 `localhost`로 서빙해서 한다. 이 컴퓨터에는 Node와 Python이 없어, 이전에는 PowerShell `HttpListener`를 쓴 임시 스크립트를 스크래치 폴더에 만들어 썼다.
- 테스트 기록은 확인 후 지운다 (`localStorage` 키 `quizRanking`).

## 구조 (`index.html`)

- `QUESTIONS` 배열 하나에 모든 문제가 있다: `category`, `difficulty`(하/중/상), `question`, `choices`(4개), `answer`(0~3). 카테고리마다 10문제이고 정답 위치는 고르게 둔다.
- 화면은 `<section id="screen-*">` 네 개(start, quiz, result, ranking)이며 `showScreen()`이 하나만 보여 준다.
- 진행 상태는 전역 `game` 객체 하나에 있고 `startGame()`이 새로 만든다. 문제 순서만 섞고 보기 순서는 섞지 않는다.
- 순위표는 카테고리별(전체 포함 5개)로 상위 5명이다. 모든 기록이 `quizRanking` 키의 배열 하나에 있고, `topRecords()`가 카테고리별로 정렬해 자른다. 동점은 먼저 저장한 기록이 위에 오는데, 이는 새 기록을 뒤에 붙이고 안정 정렬하는 데 의존한다.
- 저장값은 깨졌을 수 있고 저장은 실패할 수 있다고 보고 처리한다 (`loadRecords()`, `addRecord()`).
- 사용자 입력과 문제 글은 `textContent`로만 넣는다.
- 보기 버튼과 [다음]은 `event.detail > 1`을 무시한다. 더블클릭의 두 번째 클릭이 새로 나타난 버튼을 누르는 것을 막기 위한 것이므로 지우지 않는다.

## 디자인

KB국민은행 design.md의 데스크톱 웹 값을 참고했다: 직각 상자, 1px 선, 회갈색 중립색, 노랑 띠. 색은 `:root` 변수로 모여 있다. 은행의 로고, 이름, `KBText` 서체는 쓰지 않는다. 정답(초록)과 오답(빨강)은 색과 ✓ / ✗ 표시를 함께 쓴다.
