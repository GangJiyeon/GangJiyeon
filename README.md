<!-- GitAnimals -->

<!--
<div align="left">
  <a href="https://www.gitanimals.org/en_US?utm_medium=image&utm_source=GangJiyeon&utm_content=farm">
    <img src="https://render.gitanimals.org/farms/GangJiyeon" width="300" height="150"/>
  </a>
</div>

-->

### 안녕하세요, 백엔드 엔지니어 **강지연**입니다
웹 에이전시에서 레거시 시스템 이전과 Flask·PHP 기반 외부 API 연동을 담당하였습니다.<br>
레퍼런스 대조, 회귀 테스트, 재현성에 중점을 둡니다.

[Portfolio](https://gangjiyeon.github.io/me.portfolio) · [LinkedIn](https://linkedin.com/in/jiyeon-kang-1bba6b392) · wldus23967@gmail.com

<br>


### Experience

**Adfun** · 백엔드 개발 · 2022.11 – 2023.06
- Classic ASP + Node.js 기반 부산시 크루즈 여행사 통합 관리자 시스템 인수 후 Flask 이전
- FamilyOne 해외배송 API 연동 전체 구현 (Flask) / SMS 발송 API 연동 (PHP, HMAC 인증) / 라쿠텐 페이 주문 API 유지보수

### Education

- **부경대학교** 컴퓨터공학전공 (편입) · 2025.03 – 2027.02 졸업예정 · GPA **4.16** / 4.5<br>
- **부산대학교** 식물생명과학과 · 2021.03 – 2021.12<br>
- SQLD · TOEIC 830

<br>


### Projects

#### [MAPK-Harness](https://github.com/GangJiyeon/MAPK-Harness)
KRAS G12D 약물 반응 시뮬레이션·검증 하네스

- Kholodenko2000 ODE 직접 구현, 원본 SBML 대비 최대차 9.80e-7 nM / Gillespie SSA 직접 구현
- 특허 기반 세포 pERK IC50 RF 84종, R² 0.708 / Spearman 0.780, 6단계 도메인 거절 시 수치 미반환
- 계약 검사 12개로 위반 시 결과 폐기, 테스트 108개 (Python 78 + 프런트 30)
- 적응형 정책 주입 고장 검출 100% / 누출 0% (기준선 fixed_workflow 50% / 50%)
- 연결부 미보정 → 배수·기울기 25조합 민감도 격자로 범위 보고
- `Python` `NumPy` `SciPy` `scikit-learn` `RDKit`



#### [NutriSnap](https://github.com/GangJiyeon/NutriSnap-ML)
음식 인식 기반 건강관리 앱 · 팀 프로젝트 (담당: ML 전체, 백엔드 REST API)

- AIHub 9.3만 장으로 YOLOv8n 파인튜닝 및 ONNX 변환, 1 vCPU 서버 서빙
- 전처리·NMS 직접 구현, 검증 200장에서 Ultralytics와 266박스 전부 일치 (mAP50 97.0)
- 푸시 시 테스트·배포 자동화 (GitHub Actions), Docker 이미지 10.2GB → 732MB
- 단일 음식 학습 데이터로 다중 플레이트 검출 한계 확인
- `Python` `PyTorch` `ONNX` `FastAPI` `Spring Boot` `Docker` `AWS EC2`



#### [BOA](https://github.com/GangJiyeon/BOA)
AI 뷰티 키오스크 · 캡스톤 디자인 · 4인 팀 (담당: 계정·개인정보, 헤어 합성, 메이크업 스튜디오)

- 모델이 얼굴까지 변형, 468 랜드마크 정합·라플라시안 블렌드로 원본 얼굴 복원
- 얼굴 30명·합성 150회 조건별 검증 및 임계값 기반 자동 리젝 규칙 4개 설정
- 스타일당 유료 호출 1회(색상 32종 0회), 테스트 54개, 남은 보안 경계 정리
- `Python` `FastAPI` `JWT` `MySQL`


