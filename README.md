<!-- GitAnimals -->

<!--
<div align="left">
  <a href="https://www.gitanimals.org/en_US?utm_medium=image&utm_source=GangJiyeon&utm_content=farm">
    <img src="https://render.gitanimals.org/farms/GangJiyeon" width="300" height="150"/>
  </a>
</div>

-->

**한국어** · [English](README.en.md)

### 안녕하세요, 백엔드 엔지니어 **강지연**입니다
웹 에이전시에서 레거시 시스템 이전과 Flask·PHP 기반 외부 API 연동을 담당하였습니다.<br>
레퍼런스 대조, 회귀 테스트, 재현성에 중점을 둡니다.

[Portfolio](https://gangjiyeon.github.io/me.portfolio) · [LinkedIn](https://linkedin.com/in/jiyeon-kang-1bba6b392) · wldus23967@gmail.com

<br>


### Experience

**Adfun** · 백엔드 개발 · 2022.11 – 2023.06
- 부산시 크루즈 여행사 통합 관리자 시스템 인수, Classic ASP + Node.js → Flask 이전 작업 담당
- FamilyOne 해외배송 API 연동 전체 구현 (Flask)
- SMS 발송 API 연동 (PHP, HMAC 인증) / 라쿠텐 페이 주문 API 유지보수

### Education

- **부경대학교** 컴퓨터공학전공 (편입) · 2025.03 – 2027.02 졸업예정 · GPA **4.16** / 4.5
- **부산대학교** 식물생명과학과 · 2021.03 – 2021.12
- SQLD · TOEIC 830

<br>


### Projects

#### [BOA](https://github.com/GangJiyeon/BOA)
AI 뷰티 키오스크 · 캡스톤 디자인 · 4인 팀 (담당: 계정·개인정보, 헤어 합성, 메이크업 스튜디오)

- Google 로그인, JWT 액세스 15분 / 리프레시 30일 (해시 저장, 갱신마다 교체), httpOnly 쿠키
- 회원·비회원·키오스크 접근 권한 분리, 비회원 결과 7일 후 자동 삭제, 얼굴 원본 미저장
- 468 랜드마크 정합·라플라시안 블렌드로 AI가 변형한 얼굴을 원본으로 복원, 스타일당 유료 호출 1회 (색상 32종 0회)
- 테스트 54개, 헤어 합성 150회 이상 육안 검증, 자동 리젝 규칙 4개 적용
- `Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `JWT` `OpenCV` `Docker`

#### [NutriSnap](https://github.com/GangJiyeon/NutriSnap-ML)
음식 인식 기반 건강관리 앱 · 2인 팀 (담당: ML 전체, 백엔드 REST API)<br>
[ML 레포](https://github.com/GangJiyeon/NutriSnap-ML) · [백엔드 레포](https://github.com/GangJiyeon/nutrisnap-backend) (팀 레포 비공개, 담당 코드만 공개)

- 추론 서버 Docker 이미지 10.2GB → 732MB, 1 vCPU 서버 서빙
- 푸시 시 테스트·배포 자동화 (GitHub Actions)
- AIHub 9.3만 장으로 YOLOv8n 파인튜닝 및 ONNX 변환, mAP50 97.0
- 전처리·NMS 직접 구현, 검증 200장에서 Ultralytics와 266박스 전부 일치
- 피드·댓글·공유 링크 엔드포인트 14개 구현, 이미지 조회 N+1 제거 (페이지당 쿼리 2회)
- `Python` `FastAPI` `Spring Boot` `ONNX` `PyTorch` `Docker` `AWS EC2`

#### [MAPK-Harness](https://github.com/GangJiyeon/MAPK-Harness)
KRAS G12D 약물 반응 시뮬레이션·검증 하네스 · 개인 프로젝트

- 계약 검사 12개로 위반 시 결과 폐기, 테스트 108개 (Python 78 + 프런트 30)
- 주입 고장 검출 100% / 누출 0% (고정 워크플로 기준선 50% / 50%)
- 신호 전달 ODE 모델(Kholodenko 2000) 직접 구현, 원본 SBML 대비 최대차 9.80e-7 nM
- 세포 약효(pERK IC50) 예측 RF, 화합물 84종, R² 0.708 / Spearman 0.780, 적용 범위 밖 입력은 수치 미반환
- 실험값이 없는 연결 구간은 25조합 민감도 분석으로 범위 보고
- `Python` `NumPy` `SciPy` `scikit-learn` `RDKit`
