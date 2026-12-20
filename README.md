# 게피티닙·리네졸리드 합성 경로 예측

이 저장소에는 과제 제출 보고서, 보고서 작성 스킬, Python 실행 코드와 모델·재현 안내를 담았습니다.

## 최종 보고서

- [PDF 보고서](report/report.pdf)
- [DOCX 보고서](report/report.docx)

보고서는 15쪽이며, 합성 경로·반응 조건·수율 추정·문헌 비교와 구조 그림 9개를 포함합니다. 모델 예측은 탐색 결과로 표시하고 문헌의 실험 결과와 구분했습니다.

## 스킬

[`skills/synthesis-report/SKILL.md`](skills/synthesis-report/SKILL.md)는 표적 물질을 확인하고 제공된 합성 근거를 사용해 한국어 보고서를 작성하는 절차를 정의합니다. 보고서 작성 당시 스킬의 SHA-256은 `40bbadd65a358414350aed48c1b5af39c6f5e257fcb00cd2577b30ea3bd62c89`입니다.

## 코드와 모델

[`scripts/`](scripts/)에는 물질 식별, 경로·조건 예측, 수율 추정, 근거 검증과 보고서 내보내기 코드가 있습니다. 주요 모델과 도구는 다음과 같습니다.

- **AiZynthFinder**: 역합성 경로 탐색
- **Parrot**, **ASKCOS context recommender**: 반응 조건 후보 생성
- **Yield-BERT (`rxn_yields`)**: 탐색적 수율 추정
- **DRFP**: 반응 지문 및 공개 평가용 입력 표현

모델 역할과 출처는 [`references/models.md`](references/models.md), 설치 안내는 [`references/model-setup.md`](references/model-setup.md), 전체 절차는 [`references/pipeline.md`](references/pipeline.md)에 있습니다. 모델 가중치는 포함하지 않았습니다. 새 물질의 예측을 재현하려면 문서에 적힌 모델 환경과 자산이 필요합니다. 제출 보고서 작성에 쓰인 원시 작업 입력은 공개 저장소에서 제외했습니다.

중간 실행물, 원시 작업 묶음, 테스트 로그, 로컬 설정과 인증정보는 포함하지 않았습니다.
