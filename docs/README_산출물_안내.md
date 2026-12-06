# PRJ-0072 러닝·운동 인증 챌린지 서비스 모바일 산출물

작성일: 2026-12-06
기준 저장소: https://github.com/jeong-jihyun/workout-challenge-refund-service

## 포함 파일
- PRJ-0072_UI-설계서_v1.0.docx
- PRJ-0072_기능정의서_v1.0.docx
- PRJ-0072_API-설계서_v1.0.docx
- PRJ-0072_디자인-시스템_v1.0.docx
- 모바일 인터랙티브 프로토타입 디자인 시안용.html
- 모바일_화면_미리보기.png

## 실행
압축을 푼 뒤 HTML 파일을 Chrome, Edge, Safari 등 브라우저에서 열면 됩니다. 별도 패키지 설치가 필요 없습니다. 하단 탭, 챌린지 상세, 인증 폼 입력 검증, 메뉴 이동이 동작합니다.

## 기존 저장소 분석 결과
현재 저장소는 Python CLI 기반의 인증 검증·환급 계산 도구입니다. 확인한 핵심 파일은 README.md, challenge/core.py, challenge/cli.py, sample/config.json, sample/participants.csv, sample/logs.csv, tests/test_all.py입니다. 현재 UI, REST API, 결제/송금, GPS/헬스 플랫폼 연동은 존재하지 않습니다.

현행 규칙(기간, 최소 거리·시간, 하루 1회, proof_id 중복, 속도 3~25km/h, 환급/수수료/기부·보너스풀 계산)을 설계에 반영했습니다. API와 모바일 UI는 제품화 제안이며 현행 코드와 연결된 구현이 아닙니다.

## 중요 주의
- HTML은 브라우저에서 동작하는 프론트엔드 컨셉 시안이며 서버 저장·로그인·결제·송금·실제 운동 검증은 하지 않습니다.
- 화면의 참가비·환급·정산 값은 데모용 예시 데이터입니다.
- 저장소 README에서 보증금/환급/보너스풀 방식의 법률 검토가 미완료라고 명시합니다. 실제 운영 전 반드시 관련 법률·결제 사업자 검토가 필요합니다.
