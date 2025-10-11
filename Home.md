## FE
https://buyorbye.co.kr, https://buyorbye.netlify.app (테스트)

## BE
https://buy-or-bye-backend.onrender.com


## 개발 일정
```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title 프로젝트 개발 일정표

    section 초기 단계 및 기획
    1차 팀 구성 및 주제 결정     :a1, 2025-09-17, 1d
    운영국 팀 구성 검토          :a2, 2025-09-17, 2d
    팀 최종 확정 및 변경         :a3, 2025-09-18, 1d
    프로젝트 사전 특강 및 컨설팅 :a4, 2025-09-19, 1d
    초기 기획서 작성 및 제출     :a5, 2025-09-22, 4d
    멘토 컨설팅 (초기 기획서 기반) :a6, after a5, 1d

    section 개발 단계
    상세 설계 및 아키텍처 수립 :b1, after a6, 3d
    핵심 기능 개발             :b2, after b1, 6d
    부가 기능 개발             :b3, after b2, 3d

    section 테스트 및 완성
    통합 테스트 및 버그 수정     :c1, after b3, 3d
    최종 발표 준비 및 문서화     :c2, after c1, 2d
    프로젝트 최종 완성         :d1, 2025-10-13, 1d
```
## 백엔드 실행 방법
- 클론 후 cmd에서 실행
```
python -m venv venv
```
```
venv\Scripts\activate
```
```
pip install -r requirements.txt
```



