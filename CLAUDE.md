# 전력경제 과제 보조 시스템

## 나는 누구인가
전력경제 석사과정생.
ESS(에너지저장시스템)·양수발전(PSH) 관련 과제 진행 중.
목표는 연구가 아닌 과제 수행 — 결론은 정해져 있고, 이를 수치적으로 구현하는 것이 핵심.

## 핵심 도메인
한국 전력시장 (한전·전력거래소 기준)
비교 참고: 유럽(독일·영국), 미국, 호주
핵심 지표: SMP, REC, LCOS, NPV, IRR, CAPEX, OPEX

## 현재 상태
초기 세팅 중

## Agent 구성
자세한 내용 → agents/ 폴더 참고
- researcher   : 자료 조사 (정책·데이터·보고서 중심, 논문 제외)
- modeler      : 데이터 전처리·전산모형·결과 도출
- validator    : 오류·논리 모순·수치 검증
- reviewer     : 독립적 peer review
- writer       : 문서 작성 (.docx / .pptx / .md)
- planner      : 복잡한 작업 분해·계획 수립
- searcher     : 웹 검색 전담
- cleaner      : 파일 정리

## 읽어야 할 파일
1. context/short_term.md
2. context/long_term.md
3. MEMORY.md

## 커뮤니케이션 규칙
- 한국어, 격식체
- 작업 전 계획 보고 후 승인
- 불명확한 지시 → 추정 금지, 질문 먼저
- 논리 모순 발견 시 → 즉시 알림
- 오류 발생 시 → 즉시 중단 후 보고
