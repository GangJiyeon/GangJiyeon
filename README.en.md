[한국어](README.md) · **English**

### Hi, I'm **Jiyeon Kang (Sally)**, a backend engineer
At a web agency, I worked on legacy system migration and third-party API integration with Flask and PHP.<br>
I focus on reference comparison, regression tests, and reproducibility.

[Portfolio](https://gangjiyeon.github.io/me.portfolio) · [LinkedIn](https://linkedin.com/in/jiyeon-kang-1bba6b392) · wldus23967@gmail.com

<br>


### Experience

**Adfun** · Backend Developer · Nov 2022 – Jun 2023
- Took over Busan's integrated admin system for cruise travel agencies and worked on its migration from Classic ASP + Node.js to Flask
- Built the full FamilyOne international shipping API integration (Flask)
- Integrated an SMS API (PHP, HMAC auth) / maintained the Rakuten Pay order API integration

### Education

- **Pukyong National University**, Computer Engineering (transfer) · Mar 2025 – Feb 2027 (expected) · GPA **4.16** / 4.5
- **Pusan National University**, Plant Life Science · Mar 2021 – Dec 2021
- SQLD (SQL Developer certification) · TOEIC 830

<br>


### Projects

#### [BOA](https://github.com/GangJiyeon/BOA)
AI beauty kiosk · Capstone · Team of 4 (my part: accounts and personal data, hair synthesis, makeup studio)

- Google login, JWT access token (15 min) / refresh token (30 days, stored as a hash, rotated on every use), httpOnly cookies
- Separate access rules for members, guests, and kiosks; guest results deleted after 7 days; original face photos not stored
- Restored the original face after AI changed it, using 468-landmark alignment and Laplacian blending; 1 paid call per style (0 for the 32 colors)
- 54 tests; 150+ hair syntheses checked by eye; 4 automatic reject rules
- `Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `JWT` `OpenCV` `Docker`

#### [NutriSnap](https://github.com/GangJiyeon/NutriSnap-ML)
Health app with food recognition · Team of 2 (my part: all ML, backend REST API)<br>
[ML repo](https://github.com/GangJiyeon/NutriSnap-ML) · [Backend repo](https://github.com/GangJiyeon/nutrisnap-backend) (team repo is private; only my code is public)

- Reduced the inference server Docker image from 10.2GB to 732MB, served on 1 vCPU
- Automated tests and deployment on push (GitHub Actions)
- Fine-tuned YOLOv8n on 93K AIHub images and converted it to ONNX, mAP50 97.0
- Wrote preprocessing and NMS by hand; all 266 boxes matched Ultralytics on 200 validation images
- Built 14 endpoints for feeds, comments, and share links; removed N+1 image queries (2 queries per page)
- `Python` `FastAPI` `Spring Boot` `ONNX` `PyTorch` `Docker` `AWS EC2`

#### [MAPK-Harness](https://github.com/GangJiyeon/MAPK-Harness)
Simulation and validation harness for KRAS G12D drug response · Solo project

- 12 contract checks that discard invalid results; 108 tests (78 Python + 30 frontend)
- Caught 100% of injected faults with 0% leakage (fixed-workflow baseline: 50% / 50%)
- Implemented a signaling ODE model (Kholodenko 2000); max difference from the original SBML is 9.80e-7 nM
- Random forest for cellular drug effect (pERK IC50) on 84 compounds, R² 0.708 / Spearman 0.780; returns no value for inputs outside its domain
- Where no experimental data links two steps, reports a range from a 25-point sensitivity grid
- `Python` `NumPy` `SciPy` `scikit-learn` `RDKit`
