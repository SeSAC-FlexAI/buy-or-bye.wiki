원칙 | 핵심 목표 | 우리 앱 적용상태 평가 예시
-- | -- | --
공정성 (Fairness) | 모델이 특정 그룹에 대한 편향 없이 공평하게 작동함을 입증 | openai text-embedding-3-small 모델과 pinecone을 활용하여 다양한 사용자 쿼리에 대해 편향 없이 공정한 응답을 목표로 함
신뢰성 및 안전성 (Reliability & Safety) | 시스템이 일관되게, 안전하게, 그리고 의도된 대로 작동함을 강조 | openai 챗봇의 일관된 응답을 목표로 하여 검색 증강 생성(RAG) 기법으로 정확한 정보를 제공하도록 함
개인 정보 보호 및 보안 (Privacy & Security) | 사용자 데이터를 보호하고 시스템을 보안 위협으로부터 방어했음을 명시 | 사용자 정보는 대칭키 암호화를 통해 sqlite db에 저장됩니다. 또한 접근 통제 및 연합학습 같은 프라이버시 보호 기술 도입도 고려 중임
포용성 (Inclusiveness) | 다양한 사용자가 접근하고 활용할 수 있도록 설계했음을 부각 | 챗봇은 다국어를 지원하며 접근 장벽을 낮추기 위한 음성 인식 기능도 고려 중임
투명성 (Transparency) | 시스템의 작동 방식과 의사 결정 과정을 설명할 수 있음을 제시 | openai 챗봇 결과에 대한 설명 가능성은 프롬프트 설계 및 로그 기록으로 부분 관리하며, 데이터 출처는 주기적으로 검토 및 문서화되고 있음
책임 (Accountability) | 문제 발생 시 책임 주체와 대응 프로세스가 마련되어 있음을 확인 | 백엔드 sqlite db 관리 및 openai 챗봇 운영에 대한 내부 책임 구분과 감사 추적 체계를 준비 중이며, 문제 발생 시 대응 절차 문서화와 AI 운영팀 구성 계획을 수립할 예정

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



