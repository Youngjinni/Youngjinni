# 김영진 | DBA · 데이터베이스 엔지니어

> Oracle 실행계획을 읽고 느린 쿼리를 고치는 일, 서비스의 테이블과 동시성을 설계하는 일을 해 왔습니다.
> 핀테크 전공(백석대학교) · DBA 인턴(2026.01 ~ 2026.03) · SQLD · ADsP · 정보처리기사

## 해 본 일

- **SQL 튜닝** — DBA 인턴십에서 30초 타임아웃으로 실패하던 쿼리들을 실행계획 분석으로 2초대까지 줄여 정상화. 같은 구조를 Oracle 21c에 재현해 블록 읽기 약 1,200만 회 → 3,832회를 직접 측정 · [dba-experience](https://github.com/Youngjinni/dba-experience)
- **DB 설계** — 구독형 웹 서비스의 테이블 9개 설계, 좋아요 수는 행 잠금(`SELECT ... FOR UPDATE`)으로 동시 요청을 직렬화, 결제·구독 이력 관리. ERD·DDL과 설계 이유 공개 · [MLWEB DB 설계](https://github.com/Youngjinni/MLWEB/blob/master/docs/db/ERD.md)
- **백엔드** — Spring Boot 마이크로서비스 6개 + FastAPI, JWT + Redis 토큰 회전, 토스페이먼츠 월 자동결제, GitHub Actions CI · [MLWEB](https://github.com/Youngjinni/MLWEB)
- **머신러닝** — ResNet50 전이학습 소고기 마블링 등급 분류(4인 팀), LSTM 삼성전자 종가 예측(MAPE 1.52%, "내일 = 오늘" 기준선 1.46%와 비교해 한계까지 기록) · [ml-projects](https://github.com/Youngjinni/ml-projects)

## 기술

| 분야 | 사용 기술 |
|---|---|
| Database | Oracle (실행계획 · 인덱스 설계 · 힌트 · 통계), Redis |
| Backend | Java 21, Spring Boot 3, Spring Security, Spring Cloud Gateway, JPA |
| Infra | Docker, Docker Compose, GitHub Actions |
| Data / ML | Python, TensorFlow/Keras, scikit-learn, FastAPI |

## 프로젝트

| 프로젝트 | 한 줄 소개 | 역할 |
|---|---|---|
| [dba-experience](https://github.com/Youngjinni/dba-experience) | Oracle SQL 튜닝 · 인덱스 설계 사례, 재현 스크립트와 측정값 | 개인 |
| [MLWEB](https://github.com/Youngjinni/MLWEB) | CSV만 올리면 LSTM·RF 예측을 돌려 보는 구독형 ML 웹 서비스 | 팀장 · 백엔드 · DB 설계 (3인 팀) |
| [ml-projects](https://github.com/Youngjinni/ml-projects) | 소고기 마블링 등급 분류 · 삼성전자 종가 예측 | 데이터 준비 · 모델 설계·학습 · 실시간 추론 |

## 연락
- Email: lkjmnh1283@gmail.com
