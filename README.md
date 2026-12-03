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

```
infra/
  install.sh     # 개발 규약 자산 설치기 (정본) — 자산 목록·설치 위치·실패 처리를 여기만 안다.
                 # 배포 갈래(blocks)는 설치 대상이 아니다 — 각 서비스 deploy 가 원격 fetch 로 소비.
                 # contracts 도 산문은 같지만, 기계가 읽는 proto·내부 주소 목록만 소비 repo 의
                 # shared-infra/contracts 로 설치한다 (로컬 참조 편의 — CI 는 checkout 으로 직접 받는다)
  conventions/   # 규약 (서비스 공통 기준선 + 이 repo 자산의 작성 규칙)
    infra.md     # terraform state·컨테이너 배포단위·네트워크 격리
    blocks.md    # 블록 작성 원칙 (실행위치 중립·서비스별 값은 호출부·종료코드·셀프검증)
    testing.md   # 테스트 컨벤션 원칙 (스택 무관 + JVM/Spring 공통) — install.sh 가 소비 repo 의
                 # .claude/rules/testing-principles.md 로 설치, 언어 바인딩은 각 repo 소유
    writing.md   # 개조식 작성 규약 (commit·PR·issue 본문의 문체·뎁스·라벨) — install.sh 가 스킬이 깔리는 모든 곳
                 # (소비 repo·infra 자신·워크스페이스 루트)의 .claude/rules/writing-style.md 로 설치, /commit·/pr·/issue 가 읽는다
  contracts/     # 서비스 간 계약 (판정 방식·규약)
    health.md    # 헬스체크 계약 (첫 통일 대상)
    observability.md  # 관측 계약 (Alloy 수집·라벨·로그 형식)
    extraction-api.md            # 추출 API 계약 (core -> extractor: 응답 3갈래·동작 규칙·타임아웃 예산)
    extraction.proto             # 그 계약의 와이어 모양·code 분류 정본 (소비 repo 가 빌드 시점에 클래스 생성)
    render.proto                 # 렌더 계약 (extractor -> renderer: 요청·응답 모양·경로·read 타임아웃)
    internal-ranges.txt          # SSRF 로 막는 내부 주소 목록 (extractor·renderer·서버 방화벽이 함께 읽음)
    ports.json                   # 서비스별 포트와 서버 Name 태그
  blocks/        # 실행 위치 중립 공유 블록 (bash 스크립트 + 관측 설정). 인자와 종료 코드는 각 파일 머리 주석, 셀프 테스트는 같은 이름의 .test.sh
    deploy_slot.sh   # blue-green 배포 조립. 아래 네 블록을 정해진 순서로 엮는다
    slot_decide.sh   # 서빙 슬롯 판정
    run_container.sh # 컨테이너 기동
    healthcheck.sh   # 준비 완료까지 헬스 폴링
    slot_switch.sh   # upstream 전환과 실패 시 원복
    prune_images.sh  # 이미지 정리와 여유 공간 가드
    service_url.sh   # 다른 서비스의 사설 주소 계산
    ssm_env.sh       # SSM 파라미터로 컨테이너 env 파일 생성
    egress_wall.sh   # 컨테이너에서 내부 주소로 나가는 연결을 거절하는 서버 방화벽
    alloy/       # 관측 수집기(Alloy) 공통 블록 (config.alloy·provision-alloy.sh·provision-alloy-ssm.sh)
  hooks/         # git hooks 정본 (commit-msg) — install.sh 가 각 repo 로 설치
  skills/        # 스킬 정본 (commit·coderabbit·pr·issue·session-check·session-close) — install.sh 가
                 # 각 repo(infra 자신 포함)의 .claude/commands 로 설치한다
  workspace/     # 워크스페이스 루트(로비) 자산 정본 — install.sh 가 루트의 .claude/rules 로 설치
    piki-workspace.md  # 로비 규칙 (지도·hop 규칙·hop 후 차이). 루트 CLAUDE.md 의 import 가 있어야 로드된다
    workspace-init.sh       # 팀원 1회 부트스트랩 (루트 git init·.gitignore·settings.json·CLAUDE.md import·repo clone)
    workspace-init.test.sh  # 위 스크립트 셀프 테스트 (오프라인 모드라 CI 에서도 돈다)
  claude/        # Claude Code 세션 자산 정본 — 설치 대상이 repo 가 아니라 사용자 홈(~/.claude)이라 그 구조를 미러링한다
    hooks/       # 세션 훅 (session-title-emit·session-title-compute 는 제목 갱신, ensure-assets 는 옮겨 간 워크트리에 공통 자산 설치)
    scripts/     # 워크스페이스 유틸 (piki-worktrees)
  .github/workflows/  # CI (정본) — shellcheck·블록 셀프테스트
    ci.yml
  .github/actions/    # GitHub Actions 모양의 공유 블록 — 소비 repo 워크플로가 `TeamPiKi/infra/.github/actions/<이름>@main` 으로 조립
    app-jar-upload/   # CI 가 부트 JAR 을 아티팩트로 올림 (plain jar 제외·보존 3일)
    app-jar-resolve/  # 배포 러너가 JAR 을 확보 — workflow_run 이면 트리거 run 의 아티팩트, 아니면 러너 빌드
    ssm-ssh/          # Name 태그로 찾은 박스에 SSM Session Manager 경유 SSH 를 준비 — 뒤 스텝은 ssh·scp 를 그대로 쓴다
    ops-pull/         # 비공개 ops repo 의 패치를 사람이 승인한 것만 PR 로 연다
```
