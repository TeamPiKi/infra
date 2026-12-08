# infra

PiKi 네 repo(core / extractor / renderer / infra)에
걸치는 **공통 자산의 SSOT**. 두 갈래를 담는다.

- **배포 공통화** — 배포 계약·공유 블록 (각 서비스 `deploy.yml` 이 이 블록들을 조립)
- **개발 규약 공통화** — 커밋 규약·git hooks 등, repo 마다 복제되면 어긋나는 개발 컨벤션

각 서비스의 terraform 은 자기 repo `infra/` 에 그대로 두고, 이 repo 는 **여러 repo 에
걸치는 공통 자산**만 담는다. 전체 시스템 구성은 [core](https://github.com/TeamPiKi/core) 를 참고한다.

## 입장 기준 (잡동사니 서랍 방지)

이 repo 에 들어올 수 있는 자산은 다음 두 조건을 **모두** 만족하는 것뿐이다.

1. **2개 이상의 repo 가 소비**한다 (한 repo 전용이면 그 repo 에 둔다).
2. **SSOT + 배선이 필요**하다 — 복제해 두면 어긋나는(drift) 성질이 있어, 정본 한 곳과
   각 repo 로의 배선(동기화) 메커니즘이 필요한 자산.

"공통이니까 일단 여기에"는 금지. 위 기준을 못 넘으면 원래 repo 에 둔다.

## 왜 블록식인가 (배포 갈래)

세 서비스의 배포는 "같은 블록들의 다른 부분집합 + 다른 파라미터"로 표현된다.

각 서비스의 부분집합은 그 repo 의 `.github/workflows/deploy.yml` 이 정본이다. 세 서비스 모두
blue-green(`deploy_slot.sh`)이다.

환경 차이의 대부분은 블록 본문이 아니라 **블록에 넘기는 인자**다. 블록이 도는 실행 기반은 **SSH runner 단일**로 확정했고,
러너는 SSM Session Manager 를 거쳐 박스에 붙는다(`ssm-ssh`, 박스 SG 에 22 번 인바운드 없음). 블록은 순수 bash 라 실행 위치에 중립이다.

## 구조

파일 단위 설명은 각 파일의 머리 주석이 갖는다. 설치 대상 목록과 위치의 정본은 `install.sh` 다.

| 디렉터리 | 담는 것 | 소비 방식 |
|---|---|---|
| `contracts/` | 서비스 간 계약: 추출 · 렌더 proto, 헬스 · 관측 규약, 내부 주소 목록, 포트 | 소비 repo 의 CI 가 checkout, 로컬은 `install.sh` 가 `shared-infra/contracts/` 로 설치 |
| `blocks/` | 실행 위치 중립 배포 블록(bash)과 관측 수집기 설정. 블록마다 같은 이름의 `.test.sh` | 각 서비스 `deploy.yml` 이 원격 fetch |
| `.github/actions/` | GitHub Actions 모양의 공유 블록 | 소비 repo 워크플로가 `TeamPiKi/infra/.github/actions/<이름>@main` 으로 조립 |
| `conventions/` | 서비스 공통 규약과 이 repo 자산의 작성 규칙 | 일부는 `install.sh` 가 각 repo 의 `.claude/rules/` 로 설치 |
| `skills/` | 스킬 정본 (commit · pr · issue 등) | `install.sh` 가 각 repo 의 `.claude/commands/` 로 설치 |
| `hooks/` | git hooks 정본 | `install.sh` 가 각 repo 로 설치 |
| `workspace/` | 워크스페이스 루트(로비) 규칙과 팀원 부트스트랩 스크립트 | `install.sh` 가 루트의 `.claude/rules/` 로 설치 |
| `claude/` | Claude Code 세션 훅 · 유틸. 사용자 홈(`~/.claude`) 구조를 미러링 | `install.sh` 가 사용자 홈으로 설치 |
| `.github/workflows/` | 이 repo 의 CI (shellcheck · 블록 셀프 테스트) | 없음 |
