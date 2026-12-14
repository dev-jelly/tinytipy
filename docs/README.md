# 기획 및 스펙 문서 안내 (AppFlowy SSOT)

이 프로젝트의 기획서(PRD), 기능·화면 스펙, 로드맵, 리서치 문서는 **AppFlowy**에서 단일 정본(SSOT)으로 관리됩니다.

- **AppFlowy 위치**: `My Workspace` → `INFRA` → `tinytipy`
- **웹 바로가기**: https://appflowy.octol.ing/app/98fc8f47-50ed-4a39-be0a-48d5e6da9031/775a1e94-1d5b-436f-a00c-a41fa1de5582
- **CLI / 에이전트 조회**:
  ```bash
  appflowy tree "INFRA/tinytipy"
  appflowy export "INFRA/tinytipy" -o /tmp/tinytipy-docs
  ```
- **Git 저장소 유지 문서**: 에이전트/레포 진입 지침(`AGENTS.md`, `README.md`), 아키텍처 결정 기록(`docs/adr/`), 배포·운영 런북(`RUNBOOK.md`, `DEPLOYMENT.md` 등)만 본 저장소에 유지합니다.
