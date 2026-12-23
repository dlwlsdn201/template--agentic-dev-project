# 단위 작업 시작 가이드

[v6 템플릿](../template-harness-docs-v6/README.md)을 씁니다. 저장소 설정은 [HARNESS.md](../template-harness-docs-v6/HARNESS.md)를 한 번 채워 두고 따릅니다.

1. 총괄 세션이 [KICKOFF.md](../template-harness-docs-v6/KICKOFF.md)의 질문으로 역할, 크기, 교차 리뷰를 사용자에게 묻습니다.
2. 작은 작업은 폴더를 만들지 않습니다. 짧은 계획은 이슈 본문에, 결과는 MR 본문에 적습니다.
3. 보통과 위험 작업은 티켓 번호로 폴더를 만들고 필요한 문서를 복사합니다. 이미 폴더가 있으면 기존 문서로 이어 갑니다.

```bash
ticket=FE-142
template=docs/template-harness-docs-v6   # 다른 저장소에서는 HARNESS.md의 템플릿 경로
work_dir="docs/unit-work/$ticket"

mkdir "$work_dir" &&
  cp "$template"/{PROCESS,TASK_PLAN,TASK_RESULT,REVIEW}.md "$work_dir/"
```

4. `PROCESS.md`의 빈칸에 1번의 답을 적고, `TASK_PLAN.md`에 원문, 범위, 완료 기준을 적습니다.
5. 사용자가 결정할 것이 생기면 `DECISION_REQUEST.md`와 `decision-view/index.html`을 복사합니다. 위험 작업은 `FINAL_REPORT.md`도 복사합니다.
6. 작업이 끝난 날 `RETROSPECTIVE.md`의 다섯 항목을 채워 보내고, 문서는 티켓 폴더에 그대로 보관합니다.

이 폴더의 [PROCESS.md](PROCESS.md)는 v5 절차이며 이전 판으로 남겨 둡니다. 제품 요구사항은 루트 [PRD.md](../../PRD.md), 프로젝트에 남길 교훈은 [프로젝트 회고](../RETROSPECTIVE.md)를 사용합니다.
