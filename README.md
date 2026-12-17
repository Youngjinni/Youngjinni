# 김영진 | DBA · 데이터베이스 엔지니어

백석대학교에서 핀테크를 전공했고, 2026년 1월부터 3월까지 DBA 인턴으로 일했습니다.
인턴 때는 Oracle 실행계획을 보며 느린 쿼리를 고쳤고, 팀 프로젝트에서는 테이블 설계와 백엔드를 맡았습니다.

자격증: SQLD, ADsP, 정보처리기사

## 해 본 일

### [DBA 인턴십에서 다룬 SQL 튜닝](https://github.com/Youngjinni/dba-experience)

30초 타임아웃으로 끊기던 쿼리들을 2초대로 줄였습니다. 가장 성과가 컸던 쿼리는 같은 테이블을 여러 번 읽고 있었고, 조인 컬럼에 인덱스도 없었습니다. 실제 쿼리는 공개할 수 없어서 비슷한 구조로 다시 만들어 측정한 결과를 올려 두었습니다.

FK 컬럼에 인덱스가 없으면 부모 행을 지울 때 관계없는 작업까지 기다리는지도 직접 [실험해 봤습니다](https://github.com/Youngjinni/dba-experience/blob/main/FK%20%EC%9D%B8%EB%8D%B1%EC%8A%A4%20%EB%9D%BD%20%EC%8B%A4%EC%8A%B5.md). 인덱스가 없을 때는 약 9.6초를 기다렸고, 인덱스를 만든 뒤에는 0.01초 안에 끝났습니다.

### [MLWEB](https://github.com/Youngjinni/MLWEB)

CSV를 올리면 LSTM과 Random Forest 예측을 돌려 볼 수 있는 구독형 웹 서비스입니다. 3인 팀에서 팀장을 맡아 백엔드와 DB를 만들었습니다.

테이블 9개를 설계했고, 여러 명이 동시에 좋아요를 눌러도 개수가 맞도록 게시글 행을 잠갔습니다(`SELECT ... FOR UPDATE`). 백엔드는 Spring Boot 서비스 6개와 FastAPI로 나눴고, 토스페이먼츠로 월 자동결제를 붙였습니다. 테이블을 왜 이렇게 만들었는지는 [ERD 문서](https://github.com/Youngjinni/MLWEB/blob/master/docs/db/ERD.md)에 적었습니다.

### [머신러닝 프로젝트](https://github.com/Youngjinni/ml-projects)

소고기 사진으로 마블링 등급을 분류하는 모델을 4인 팀에서 만들었습니다. 데이터 준비, 모델 설계와 학습, 카메라 실시간 추론을 맡았습니다.

삼성전자 종가를 LSTM으로 예측해 보기도 했습니다. 오차(MAPE)는 1.52%였는데, 내일도 오늘과 같다고 찍었을 때의 1.46%보다 컸습니다.

## 기술

| 분야 | 사용 기술 |
|---|---|
| Database | Oracle (실행계획, 인덱스 설계, 힌트, 통계), Redis |
| Backend | Java 21, Spring Boot 3, Spring Security, Spring Cloud Gateway, JPA |
| Infra | Docker, Docker Compose, GitHub Actions |
| Data / ML | Python, TensorFlow/Keras, scikit-learn, FastAPI |

## 연락
- Email: lkjmnh1283@gmail.com
