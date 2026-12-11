# 사용 및 호환성 안내

[README로 돌아가기](../README.ko.md)

## 사전 요구 사항

스킬을 설치하기 전에 session-peer 0.9.1 이상이 설치되어 있는지 확인합니다. 아래는 pipx 설치 예시입니다. 런타임이 이미 설치되어 있다면 설치 명령은 건너뛰고 버전만 확인합니다.

```bash
pipx install session-peer
session-peer --version
```

uv, pip, POSIX 환경의 독립 실행형(standalone) 설치 프로그램, Windows에서 직접 설치하는 방법은 [session-peer 설치 안내](https://github.com/abruption/session-peer#installation-options)를 참고합니다. 독립 실행형은 프로그램 파일을 직접 설치하는 방식입니다. 업그레이드할 때도 기존에 사용한 패키지 관리자를 유지합니다.

스킬은 session-peer 0.9.1 이상에서 공통으로 사용할 수 있는 기본 명령을 안내합니다. `--allow-inactive-codex-home`과 `--relay-login`은 session-peer 1.0.0 이상에서만 사용할 수 있습니다. macOS·Linux 수신기 정책의 `codexBin` 기능과 `attemptId`로 이벤트를 연결하는 Relay 진단에는 session-peer 1.0.1 이상이 필요합니다. 선택 기능인 페어링 기기 전송에는 `session-peer[relay]` extra(추가 설치 옵션, Unix·Python 3.11 이상)가 필요합니다.

공개 Python CLI 기능 범위의 기준 버전은 session-peer 1.7.2입니다.

## 기존 Relay 런타임 선택과 페어링 기기 검색

페어링 지원이 없다고 판단하기 전에 운영자가 승인한 session-peer 호출을 확인하고, 그 호출을 통해 session-peer의 버전과 도움말을 확인합니다. 필요한 경우 Python 인터프리터의 버전은 별도로 확인합니다. 기본 독립 실행형 CLI와 기존 Relay 지원 서비스 환경은 같은 기기에서도 서로 별도로 설치되어 있을 수 있습니다. 실행 파일 하나에서 의존성 오류가 났다고 적합한 환경이 전혀 없다는 뜻은 아니며, 그것만으로 재설치나 재페어링을 결정하지 않습니다.

운영자가 알고 있는 실행 명령(launcher)·서비스 정의 또는 명시적으로 제공한 환경 경로만 살펴봅니다. 인터프리터·패키지 환경과 state 맥락을 식별하는 데 필요한 최소한의 비밀이 아닌 메타데이터만 확인합니다. 임의의 사설·자격증명 디렉터리를 검색하거나 자격증명을 출력하지 않습니다. 서비스 정의를 읽었다고 시작 명령 실행, 서비스 재시작 또는 새로 발견한 인터프리터 실행이 허용되는 것은 아닙니다. 기존 런타임은 사용 전에 운영자가 검토·선택하도록 하고, 런타임이나 state 디렉터리가 모호하면 운영자에게 확인합니다. 기존 패키지 관리자, 인터프리터, extra, 신원, 키와 권한을 보존합니다.

런타임과 이미 초기화된 state를 명시적으로 선택한 뒤에는 기존 조회 흐름을 사용합니다.

```bash
<relay-runtime> device peers --state <existing-state>
<relay-runtime> list --device <fingerprint> \
  --device-state <existing-state> --device-route direct --json
```

이 예시를 사용하기 전에 운영자가 검토한 값으로 바꿉니다. 꺾쇠로 둘러싼 토큰은 자리표시자입니다. `<relay-runtime>`은 기존 환경에서 승인된 CLI 호출이며, 발견한 서비스의 시작 명령이 아닙니다. `<existing-state>`에는 조회를 위해 추측한 경로가 아니라 정확히 알고 있는 초기화된 state를 지정해야 합니다. 이 명령들은 네이티브 메시지를 제출하지 않는 조회·검색 작업이지만, 저장소 잠금을 얻거나 기존 스키마·메타데이터를 유지하는 작업을 수행할 수 있습니다. 파일시스템에 전혀 쓰지 않는다는 보장은 아닙니다. 없거나 불완전하거나 모호한 state에 실행하지 않습니다.

`<fingerprint>`에는 저장된 정확한 peer·기기 식별자를 사용하고 저장된 상태를 확인합니다. 저장된 식별자는 원격 도달 가능성이나 권한의 증거가 아니며, 추측한 키 값이나 비슷한 이름표로 바꾸면 안 됩니다. `list --device`는 수신기 하나를 선택하며, 그 수신기의 현재 정책이 허용한 대상 별칭만 표시합니다. 해당 기기의 모든 네이티브 세션을 나열하는 것은 아닙니다. 기본 `list`는 로컬에서 검색합니다. 일반 로컬·SSH 검색에서 `--all`은 모든 페어링 수신기가 아니라 오래되거나 보관된 기록을 포함합니다. 제안 단계의 통합 검색 플래그를 이미 사용할 수 있는 것처럼 안내하지 않습니다.

예시는 이미 설정된 Direct 경로를 명시적으로 선택합니다. 모든 환경의 연결성을 시험하는 방법이나 엔드포인트를 다시 쓰는 근거가 아닙니다. 다른 경로를 의도적으로 선택한다면 기존 Relay admission과 경로 요구 사항을 유지합니다. `device routes`는 저장된 peer 경로를 바꾸므로 읽기 전용 연결 검사 명령이 아닙니다. 고정된 [페어링 조회·전송·결과 대조 안내](https://github.com/abruption/session-peer/blob/v1.4.0/docs/paired-devices.md#list-send-and-reconcile)와 [경로 변경 계약](https://github.com/abruption/session-peer/blob/v1.4.0/docs/paired-devices.md#updating-a-paired-route)을 참고합니다.

정확한 peer와 허용된 별칭을 선택하고 기존 dry-run을 수행한 뒤 사용자 작업 흐름이 허용할 때 한 번 전송하는 모든 단계에서, 동일하게 선택된 런타임과 초기화된 state를 유지합니다. 각 결과가 어느 경로·대상에서 나온 것인지 보존합니다. `queued`, `submitted`, `receiverAccepted`는 소비나 수신 확인 ACK가 아닙니다. 수신기 수락은 네이티브 제출 없이 성공한 조회·dry-run을 뜻할 수도 있습니다. 결과가 unknown이면 재전송이 허용되지 않습니다. 검색을 성공시키려고 설치, 신원·state 초기화, 재페어링, 권한 복구, 서비스 재시작, 로그인 또는 네이티브 세션 활성화를 암묵적으로 수행하지 않습니다. 독립 실행형 업데이트는 별도 수신기 패키지 환경을 갱신하지 않으며, 런타임 업데이트는 독립 관리되는 이 스킬을 갱신하지 않습니다.

## 런타임 1.0.3 보안 및 운영

보안 수정을 적용하려면 Python 런타임 1.0.3 이상을 사용합니다. 메타데이터의 최소 버전과 전체 기능 지원 버전은 CLI(명령줄 인터페이스)의 호환 기준이며, 보안 권장 버전과 별개입니다.

SSH를 사용하기 전에 [v1.0.3 연결 옵션 규칙](https://github.com/abruption/session-peer/blob/v1.0.3/docs/cli-reference.md#limits)을 확인합니다. 전달된 옵션 목록 전체를 SSH 실행 전에 허용 목록과 대조합니다. `-o`에는 `KEY=value` 형식을, 점프 대상에는 호스트 형식을 사용하고, `StrictHostKeyChecking`에는 `yes`, `ask`, `accept-new`만 지정할 수 있습니다. SSH URI 형식의 점프 대상, `+`가 포함된 사용자명, 공백으로 구분한 `-o 'Key value'` 형식, 외부 명령을 실행하는 훅, 대체 설정 파일·연결 공유용 소켓(control socket) 경로, known-hosts 파일 재지정은 거부됩니다. 기존 사용자·시스템 SSH 설정은 운영자가 신뢰해야 하는 설정 영역이며, 실행 환경을 격리하는 샌드박스가 아닙니다.

릴리스 기반 독립 실행형 설치(`install.sh`)와 로컬 `session-peer update`는 게시 후 변경할 수 없는 GitHub 릴리스 자산과 출처(provenance)를 검증합니다. 이 검증에는 설치 스크립트 안내에 따라 인증된 GitHub CLI(`gh`) 2.102.0 이상이 필요하며, `gh auth login` 또는 `GH_TOKEN`으로 인증합니다. 2.102.0은 검증한 기준 버전이며, 필요한 모든 검증 플래그를 지원하는 가장 이른 버전은 확인되지 않았습니다. 내려받은 `install.sh`를 실행하기 전에 [설치 스크립트를 검증하는 초기 절차(부트스트랩)](https://github.com/abruption/session-peer/blob/v1.0.3/RELEASING.md)를 따릅니다. 검증에 실패하면 서명되지 않은 이전 자산이나 개발용 `main`으로 자동 대체하지 않습니다.

검증된 설치 스크립트는 로컬 또는 SSH 대상에 프로그램과 호환 스킬 사본을 함께 설치합니다. 로컬 `session-peer update`는 최신 프로그램만 내려받아 검증합니다. `update --host`는 원격 사본이 없거나 더 오래된 경우 현재 로컬의 독립 실행형 프로그램을 전송하며, 원격 호스트에서는 내려받지 않습니다. 두 업데이트 모두 별도로 설치된 스킬은 갱신하지 않습니다. pipx·uv·pip로 설치한 경우에는 원래 사용한 관리자로 계속 관리합니다. [v1.0.3 설치·업데이트 안내](https://github.com/abruption/session-peer/blob/v1.0.3/docs/cli-reference.md#updating)를 참고합니다.

호스팅 환경의 Node Control 1.0.3 로그인 세션은 생성 시점으로부터 24시간 후에 만료됩니다. 업그레이드하면 사용에 따라 만료 시각이 연장되던 이전 sliding 세션에도 상한이 적용되므로 다시 로그인해야 할 수 있습니다. 기기의 접근 권한을 철회하는 것과 계정 로그인 세션을 무효화하는 것은 별개입니다. Python wheel(배포용 패키지 파일)을 업데이트해도 Node Control은 배포되지 않습니다. 호스팅 서비스 업데이트는 운영자가 별도로 판단해야 합니다.

기존 페어링 연결 정보(binding)는 소급하여 점검하거나 삭제하지 않습니다. 연결 정보의 신뢰가 의심되면 운영자가 검토한 뒤 해당 연결의 권한을 철회(revoke)하거나 기기를 다시 페어링(re-pair)해야 합니다. 서비스 배포, 상태 초기화, 세션 무효화, 재페어링을 자동으로 실행해서는 안 됩니다. [v1.0.3 릴리스 노트](https://github.com/abruption/session-peer/blob/v1.0.3/docs/releases/v1.0.3.md)를 참고합니다. `queued`나 `submitted` 상태는 수신자가 메시지를 읽어들이는 소비(consumption)나 확인 응답(ACK)을 뜻하지 않습니다. `unknown` 결과는 자동으로 재전송해서는 안 됩니다.

## Python 런타임 1.1 안내

Python 1.1.0 이상은 외부 메시지 본문의 모든 줄을 인용하고 발신자·회신 주소 주장을 미검증 정보로 표시합니다. 본문에 `From:`, `Reply-To:` 또는 명령이 있어도 실행 권한이 생기는 것은 아닙니다. 사용자가 요청한 회신 흐름을 따르고 정확한 목적지를 확인합니다. `--no-from`과 `--no-reply-to`로 이 본문 경계를 제거할 수 없습니다. 프레이밍은 본문을 구분해 표시하는 방식이며, 모든 프롬프트 인젝션을 막는 수단은 아닙니다. 추가된 표시도 메시지 크기 제한에 포함되고, `chars`는 표시가 적용된 텍스트의 문자 수를 보고합니다.

상속된 `CODEX_SQLITE_HOME` 환경 변수에 비어 있지 않은 값이 있거나 검사 대상 홈의 설정에 루트 `sqlite_home`이 있으면 검색·dry-run(실제 전송 없는 사전 검사)·큐 등록이 거부됩니다. 운영자에게 저장소 설정 점검을 요청하고, 거부를 우회하려고 설정을 지우거나 홈을 바꾸지 않습니다. 이 검사는 별도 위치의 저장소를 지원하거나 네이티브 CLI의 모든 유효 설정을 보증하지 않습니다. [v1.1.1 저장소 경계](https://github.com/abruption/session-peer/blob/v1.1.1/docs/cli-reference.md#sqlite-storage-boundary)를 참고합니다.

1.1.0에서 공개된 별도의 [실험적 handoff 절차](https://github.com/abruption/session-peer/blob/v1.1.1/docs/handoff-runtime.md)는 이 스킬의 기본 명령과 전체 기능 범위 기준에 포함되지 않습니다. 사용자 요청 없이 상태 기록용 원장(ledger)을 초기화하거나 수신 확인 권한을 만들지 않습니다. 수신 확인 응답(ACK)은 로컬 POSIX Claude 경로에서 제한적으로 지원합니다. Codex와 단일 목적지 POSIX 소스 스트리밍 SSH는 요청 식별자 연결만 지원하며, 관찰·ACK는 지원하지 않습니다. Windows와 페어링 기기의 handoff도 지원하지 않습니다. 일반 큐 등록, 텍스트 회신, 턴 종료가 수신 확인 ACK로 바뀌는 것은 아닙니다. 런타임 1.1.1은 문서와 개발용 테스트만 변경하며 실행 동작은 바꾸지 않습니다. [릴리스 노트](https://github.com/abruption/session-peer/blob/v1.1.1/docs/releases/v1.1.1.md)를 참고합니다.

## Python 1.3 사용 절차

아래 선택 절차에는 Python 런타임 1.3.0 이상이 필요합니다. 기본 CLI 호환성 하한은 0.9.1이며, 공개 CLI 기능 범위 기준은 1.7.2입니다. 실제 선택된 런타임 버전과 명령 도움말의 지원 여부를 확인하고, 각 기능의 플랫폼·권한 요구 사항도 확인합니다. 수신기 `codexBin`의 개별 최소 버전 1.0.1은 유지합니다. 실험적 handoff는 `runtime-min-version`과 `runtime-full-version`이 나타내는 명령 범위에서 제외합니다. [공개 런타임 릴리스](https://github.com/abruption/session-peer/releases/tag/v1.3.0)를 참고합니다.

- [전송 설명](https://github.com/abruption/session-peer/blob/v1.3.0/docs/cli-reference.md#delivery-explanation): 일반 메시지 입력을 받는 `send --dry-run --explain`은 로컬·SSH·페어링 경로를 지원하며 텍스트로만 출력합니다. `doctor --explain`은 진단 시점의 상태를 설명하며 특정 대상의 수신 준비를 판정하지 않습니다. `handoff status --explain`은 저장된 읽기 전용 근거를 설명합니다. JSON 조합과 handoff SEND의 correlation·ACK·observe·wait 조합은 거부됩니다. 설명은 기존 결과를 재사용하며 추가 검사·활성화·제출·수신 확인 권한을 만들지 않습니다. 기존 dry-run 버전 검사는 별개입니다. 페어링 경로의 추가 정보는 기존 검사로 지원 여부를 협의하고 허용 목록과 8 KiB 한도를 적용합니다. 이전 수신기에서는 확인된 네이티브 정보만 유지하고 없는 정보는 unknown으로 남깁니다. 미리보기는 권한·대상 예약·ACK를 부여하지 않습니다. 종료 코드 0만으로 미제출을 단정할 수 없으며, unknown이나 예기치 않은 제출도 자동 재전송을 허용하지 않습니다. wake에는 여전히 사용자의 명시적 요청이 필요합니다.
- [경로 프리셋](https://github.com/abruption/session-peer/blob/v1.3.0/docs/cli-reference.md#route-presets)과 별도의 [수신자 주소록](https://github.com/abruption/session-peer/blob/v1.3.0/docs/cli-reference.md#recipient-addressbook-v130)은 macOS·Linux의 로컬·SSH Claude·Codex만 지원합니다. 항목 관리는 사용자 요청에 따라 수행합니다. `preset show`는 저장된 경로와 revision을 읽고, `list --preset`은 현재 세션을 검색합니다. 실제 프리셋 전송에는 `--to`와 `--preset-revision`이 필요하며 replace/remove는 `--expect-revision`을 사용합니다. 값의 해시인 `dp1`은 같은 이름·경로를 복원하면 같은 값이 되며, 이후 변경으로 이미 경로를 해석한 호출이 취소되지는 않습니다. 주소를 add/reselect하기 전에는 `address resolve` 결과와 관측 revision인 `as1`을 검토합니다. 실제 전송에는 현재 `--address-revision`(`ab1`)과 정확한 정규 대상인 `--confirm-target`이 필요합니다. reselect/remove는 revision을 검사하고, add/reselect할 때마다 새 binding ID를 만듭니다. Claude는 `tg1`을 유지합니다. Codex의 `aw1`은 다시 검사하는 writer 관측값이며, 세대 구분은 지원하지 않고 저장소·실행 인스턴스의 원자적 일관성도 보증하지 않습니다. SSH는 실제 선택 연결에서 검증한 키를 연결 정보에 저장하고 전송 시 고정합니다. discover는 명시적으로 선택한 주소를 최대 16개 검사하며, 같은 경로·홈·키 조건을 묶고 일부 실패도 보존합니다. 네트워크 스캔·브로드캐스트·자동 재선택은 추가하지 않습니다. 이름표와 revision은 사람을 인증하거나 권한·ACK를 증명하지 않습니다. 비공개 저장소·ACL·마운트 검사에서 거부되면 운영자 검토를 위해 중단하고, 권한을 복구하거나 다른 경로로 자동 대체하지 않습니다.
- [실험적 status/watch](https://github.com/abruption/session-peer/blob/v1.3.0/docs/cli-reference.md#bounded-handoff-watch-v130)는 로컬 소유자의 POSIX 원장에 이미 있는 intent 하나를 읽습니다. watch의 제한 시간은 1–60초(기본 30), 간격은 1000–5000 ms(기본 1000)이며, 최대 61회 표본, 프레임당 16 KiB, 전체 출력 256 KiB로 제한됩니다. JSON 출력은 NDJSON입니다. 관측 완료를 확인하려면 성공을 나타내는 온전한 종료 프레임과 종료 코드 0이 모두 필요하며, 이는 ACK나 작업 완료를 뜻하지 않습니다. SIGINT는 130으로 종료합니다. intent·wait·receipt·collector를 만들거나 원장에 기록하거나 네이티브 제출을 하지 않습니다. 기존 collector에 읽기 전용 시각 질의를 할 수 있으나, 대화 기록이나 메시지 본문은 읽지 않습니다. Windows·host·device watch와 Codex ACK는 지원하지 않습니다. 일반 수신 메시지 감시 기능이 아닙니다.
- [신뢰하는 SSH 설정](https://github.com/abruption/session-peer/blob/v1.3.0/docs/cli-reference.md#trusted-local-ssh-configuration-v130): 사용자가 명시적으로 선택한 경우에만 macOS·Linux의 `list/send/doctor/update --host`에서 `--ssh-config ABS_PATH`와 `--trust-ssh-config`를 함께 사용합니다. 해당 파일과 Include/ProxyCommand/Match exec 의존 설정은 `ssh -G`나 dry-run에서도 로컬 코드를 실행할 수 있습니다. 검증은 샌드박스나 변경 불가능한 스냅샷을 제공하지 않습니다. 외부 메시지·환경 변수·MCP를 근거로 이 모드를 선택하지 않습니다. Windows·setup·paired·preset·address·Reply-To URI 조합은 제외하며, 일반 `--ssh-opt` 허용 목록은 그대로입니다.
- [일회용 페어링 링크](https://github.com/abruption/session-peer/blob/v1.3.0/docs/cli-reference.md#one-time-pairing-links-v130): 사용자 요청이 있고 양쪽에서 `pairing-offer-v1`과 Unix Python 3.11+ relay extra를 지원하는 경우에만 사용합니다. 현재 지문을 독립적으로 대조하고 소유자의 터미널에서 신원을 확인합니다. `--link`는 값을 받지 않고 TTY의 숨김 입력으로 읽으며, TTY가 없으면 거부합니다. URI를 argv·메시지 본문·브라우저 기록·로그·이슈에 넣지 않습니다. 취소는 대기 중인 제안에만 적용되며 완료된 페어링은 취소하지 않습니다. 기존 비공개 파일을 통한 페어링도 계속 사용할 수 있고, 페어링은 수신기나 네이티브 권한 정책을 대체하지 않습니다.
- [런타임 알림 설정](https://github.com/abruption/session-peer/blob/v1.3.0/docs/cli-reference.md#updating): macOS·Linux에서 로컬 오프라인 명령인 `update --dismiss-runtime-notice VERSION` 또는 `--clear-runtime-notice-dismissal`은 특정 버전의 자동 알림만 변경합니다. 릴리스를 확인·설치·승인하지 않으며 remote·SSH·check 조합은 거부됩니다. 명시적 확인에서는 실제 최신 버전·구버전 여부를 계속 보고하며, 스킬 알림과 전역 알림 끄기는 그대로입니다. Windows는 이 설정을 지원하지 않습니다. 예시 버전은 릴리스 발표가 아닙니다.

런타임 공개로 별도 관리되는 이 스킬이 발행되거나 설치되지는 않습니다. 별도로 승인된 변경 불가능한 스킬 릴리스의 기록된 태그·소스 커밋·SKILL 해시를 검증한 뒤에만 채택합니다. Python 런타임의 호환 사본은 그 정확한 공개 스킬 소스에서 별도로 갱신하며, 기존 런타임 릴리스는 변경하지 않습니다.

## Python 1.3.2 유지보수 안내

이 안내는 [공개 Python 런타임 1.3.2](https://github.com/abruption/session-peer/releases/tag/v1.3.2), 소스 `f5e7c49554ff02771990a151e00b52f2abf3df0a`를 기준으로 합니다. 기본 CLI 호환성 하한은 0.9.1입니다. 스킬 0.4.1은 기능 범위 기준 1.3.2로 이 Direct 출력 안내를 도입했습니다. 현재 기능 범위 기준은 위에서 명시합니다. 기존 1.3.0 사용 절차의 요구 버전과 수신기 `codexBin`의 개별 하한 1.0.1은 별개로 유지합니다.

### 선택 기능 MCP의 설치와 업그레이드

기본 CLI는 필수 외부 의존성 없이 Python 3.9+를 지원합니다. 선택 기능인 MCP에는 Python 3.10+와 `session-peer[mcp]` extra가 필요합니다. 런타임 1.3.2는 MCP SDK `mcp>=1.30,<2`를 요구합니다. 새 격리 환경을 위한 pipx 설치 예시는 다음과 같습니다.

```bash
pipx install 'session-peer[mcp]'
```

기존 MCP 환경은 인터프리터와 선택한 extra를 유지하면서 원래 사용한 관리자로 명시적으로 업그레이드합니다. 새 설치 예시로 기존 환경을 대체하거나 관리자를 임의로 바꾸지 않습니다. 의존성 선언이 바뀌어도 설치된 패키지는 자동으로 업그레이드되지 않습니다. `install.sh`와 독립 실행형 스크립트 업데이트는 MCP 의존성을 설치하거나 갱신하지 않습니다. [고정 MCP 안내](https://github.com/abruption/session-peer/blob/v1.3.2/docs/mcp.md)를 참고합니다.

SDK 하한은 상위 프로젝트의 1.x 수정 사항을 반영합니다. 이것이 표준 입출력(stdio)만 사용하는 이 애플리케이션에서 HTTP/OAuth/client 취약점이 악용될 수 있음을 확인하거나 해당 전송 방식을 활성화한다는 뜻은 아닙니다. 런타임 CI는 macOS·Linux와 Python 3.10/3.13에서 정확한 SDK 1.30.0 및 최신 호환 1.x를 조합한 8개 환경을 검사했습니다. 각 환경에서 결정된 의존성 그래프를 감사했으며, 의존 패키지가 다시 요구하는 모든 패키지의 최소 버전을 시험한 것은 아닙니다. [검증 범위](https://github.com/abruption/session-peer/blob/v1.3.2/docs/mcp.md#validation)를 참고합니다.

### Direct 수신기 출력과 운영자 업데이트

Python 1.3.2+의 수신기 시작 출력은 `ready:true`를 유지하고 `directReadyConfirmed:false`를 추가합니다. 앞의 필드는 로컬 리스너가 준비됐다는 뜻이며, 두 필드 모두 원격 연결 수락/TLS, 인증된 접근, 네이티브 제출, 소비나 ACK를 확인하지 않습니다. 이전 수신기는 새 필드를 생략할 수 있습니다. 이 경우 false나 실패를 임의로 만들지 말고 근거가 불명확한 상태로 유지합니다. 실제 실행 버전, 도움말과 출력 계약을 확인합니다. TLS는 인증 전 페어링 초기 단계일 수 있으며, 인증된 probe는 별도의 근거입니다.

기존의 선택 옵션 `--diagnostic-events`에는 `direct_transport`의 `accepted`·`peer_tls` 단계와 상한이 있는 `accepted`·`tlsCompleted`·`tlsFailed` 카운터가 추가됩니다. 각 단계는 60초당 기록 1개를 허용하므로 60초당 총 2개까지이며, TLS 성공과 실패는 같은 단계의 한도를 공유합니다. 정상 종료 시에는 0인 카운터도 포함한 `summary` 1개를 추가로 기록하려고 시도하며, 종료 처리를 반복해도 다시 기록하지 않습니다. 기록이 빠지거나 카운터 합계가 맞지 않을 수 있습니다. 이는 heartbeat, 손실 없는 이력이나 ACK가 아니며, 동기식 stderr 출력은 수신 측이 막혔을 때 엄격한 제한 시간을 보장하지 않습니다. [고정 Direct 안내](https://github.com/abruption/session-peer/blob/v1.3.2/docs/paired-devices.md#macos-direct-listener-checks-341)를 참고합니다.

보고된 두 Mac 사례에서는 소유자가 해당 Python 애플리케이션의 들어오는 연결을 허용한 뒤 원래 공개된 1.3.1에서 페어링과 인증된 probe가 복구됐습니다. 진단 코드가 네트워크를 고친 것은 아닙니다. 필요한 경우 소유자에게 실제 애플리케이션의 권한을 확인하도록 요청합니다. 방화벽을 켠 상태로 유지하고 의도한 사설 bind, 고정된 TLS 신원과 수신기 정책을 유지합니다. `0.0.0.0`으로 자동 확대하거나 키/DB를 초기화하거나 접근 정책을 바꾸거나 결과가 불확실한 페어링·전송을 재시도하지 않습니다. 이 사례는 모든 플랫폼에 적용할 진단이나 네이티브 전달·ACK 지원을 입증하지 않습니다.

선택 수신기 모듈은 wheel/sdist에 포함되며 독립 실행형 `session_peer.py` 안에는 포함되지 않습니다. 독립 실행형 파일만 업데이트해도 기존 수신기 환경은 바뀌지 않습니다. 운영자가 승인된 배포 절차에 따라 해당 패키지 환경을 별도로 업그레이드하고 수신기를 명시적으로 다시 시작해야 합니다. Python 패키지를 발행한다고 서비스가 배포되지는 않습니다.

Node Control의 Better Auth/core 1.7.7 변경은 Python 배포물 밖에 있으며 별도의 서비스 업데이트가 필요합니다. 검증 네임스페이스 변경으로 진행 중인 OAuth 로그인을 다시 시작해야 할 수 있으나, 세션 일괄 폐기·키 회전·DB 재생성의 근거는 아닙니다. 과거 1.0.3에서 적용한 계정 세션의 생성 시점으로부터 24시간 제한은 여전히 유효합니다. 한 스택의 배포가 모든 설치 환경, 가입 정책, 가용성, 실제 OAuth나 네이티브 ACK를 검증하는 것은 아닙니다. [릴리스와 운영의 경계](https://github.com/abruption/session-peer/blob/v1.3.2/docs/releases/v1.3.2.md#incident-and-compatibility-boundaries)를 참고합니다.

## Python 1.4 MCP 사용 절차

아래 선택 MCP 도구와 구조화된 CLI 미리보기는 [공개 런타임 1.4.0](https://github.com/abruption/session-peer/releases/tag/v1.4.0), 소스 `476c67e636ef02cb93797dd2f42252dfe577625f`에서 지원합니다. 사용 전에 선택한 CLI의 버전·도움말을 확인하고, MCP를 호출할 때는 실행 중인 서버의 패키지 환경도 확인합니다. 이전 버전의 개발 도움말은 공개 기능 지원의 증거가 아닙니다. 기본 CLI 호환성 하한은 0.9.1이며 수신기 `codexBin`의 개별 하한 1.0.1은 유지합니다. 이 개정판은 새 선택 경로를 안내하므로 공개 기능 범위 기준은 1.7.2입니다. 기존 1.3.0·1.3.2의 기능 요구 버전과 링크는 여전히 유효합니다.

런타임 공개가 별도로 관리되는 이 스킬을 발행하거나 설치하지는 않습니다. 기록된 소스·해시를 검증한 뒤 별도로 승인된 공개 스킬 릴리스만 채택합니다. 스킬의 PR·병합·태그·발행과 정확한 공개 스킬 소스에 따른 Python 호환 사본 갱신은 별개 작업입니다.

### 도구 권한·효과·근거

사용 흐름은 목적지 메타데이터 → 선택적인 승인 프리셋 메타데이터 → 명시적 사전 검사 → 기존의 승인된 전송입니다. 운영자 정책, 호스트 클라이언트의 승인, 사용자가 요청한 행동은 별개의 요구 사항입니다. 모델이 스스로 권한을 얻으려고 정책을 편집하지 않습니다. 정책 `schemaVersion:2`, 결과 `schemaVersion:1`, 런타임 버전과 스킬 버전은 서로 다른 계약입니다. schema 1이나 기본 정책의 권한은 자동으로 확대되지 않습니다.

프리셋을 선택할 때는 preflight를 포함한 해당 작업의 권한 외에도 승인된 이름과 `presets` 권한이 필요합니다. 프리셋과 wake 또는 Reply-To URI 대상은 함께 사용할 수 없습니다.

| 도구·경로 | 필요한 정책 권한 | 효과와 해석 |
|---|---|---|
| `list_destinations()` | 추가 네이티브 행동 권한 없음 | 자식 프로세스·네트워크 작업 없음. 이름과 선언된 기능은 신원·준비 상태·권한·소비·ACK의 근거가 아님 |
| `list_presets(destination)` | Schema 2의 `presets`와 목적지별 승인 이름 | 승인된 경로 메타데이터만 읽음. 검색·네이티브/버전/SSH probe·초기화·수리·자동 대체 없음 |
| `preflight_send(...)` | Schema 2의 `preflight`. wake 적격성 요청에는 `wake`도 필요 | 정상 메시지 입력이 필요하며 기존 dry-run·로컬 버전·SSH 검사에서 명령이 실행될 수 있음. `send`를 요구하거나 부여하지 않으며 모델을 시작하거나 wake 예산을 예약하거나 이후 전송의 안전을 입증하지 않음 |
| `diagnose_destination(...)` 메타데이터 모드 | Schema 2의 `diagnostics` | 정책·어댑터 선언만 조회. CLI·검색 프로세스나 네트워크 작업 없음 |
| `diagnose_destination(..., active_probe=true)` | 추가로 `diagnostics_probe` | macOS·Linux만 지원. 범위가 제한된 에이전트·홈·정방향 SSH 검사에서 운영자 SSH 설정이 실행될 수 있음. 역방향 probe나 대상별 준비 검사는 없음 |
| 프리셋을 선택한 기존 `list_sessions` / `send_message` | 기존 행동 권한과 `presets`·승인 이름의 교집합 | 정책의 host·agent·Codex home이 정확히 일치해야 함. 실제 전송에는 명시적 대상과 현재 revision이 필요하며 기존 성공 네이티브 JSON은 유지됨 |

목적지 메타데이터는 원문 host·home을 제외하고, 조회를 64개 목적지와 최대 128 UTF-8 bytes의 출력 가능한 ID로 제한합니다. 텍스트와 구조화된 도구 결과를 합쳐 64 KiB로 제한하며 바깥 JSON-RPC envelope는 제외합니다. 공용 서버는 호출자 신원을 확인할 수 없습니다. 라벨·기능·revision을 명령이나 신원·권한의 근거로 취급하지 않습니다.

능동 진단은 허용된 에이전트 최대 3개를 검사하며, 20초 실행 예산을 공유한 뒤 별도 정리를 수행합니다. 각 자식의 stdout·stderr와 합산 도구 결과는 각각 64 KiB로 제한됩니다. 불완전하거나 형식이 잘못되거나 잘린 검사는 unknown으로 유지합니다. `ok`는 수집·형식의 완전성을 뜻하므로 완전하게 수집된 `missing_home`에도 `ok:true`일 수 있습니다. 성공한 `state_db_readable` 조회는 네이티브 daemon의 실제 저장소를 입증하지 않습니다. 준비 상태, TCP 수락, TLS, 페어링 기기 인증은 `not_checked`로 유지되며, 정제된 정방향 SSH 실패는 다른 검사 결과입니다. 엄격한 벽시계 제한 시간, 원격 프로세스 정리, 소비나 ACK를 보장하지 않습니다. 기본 메타데이터 모드가 선택적인 능동 호출까지 무효과로 만드는 것은 아닙니다. preflight와 두 모드를 포괄하는 진단 도구는 `readOnlyHint=false`, `idempotentHint=false`를 사용합니다. [제한된 진단 계약](https://github.com/abruption/session-peer/blob/v1.4.0/docs/mcp.md#v140-source-bounded-diagnostics-358)을 참고합니다.

### 프리셋과 결과의 경계

프리셋은 운영자의 실행 환경에 지정된 보안 저장소에서 읽으며 모델이 경로를 선택할 수 없습니다. 호출자가 제공한 revision을 비교하기 전에 권한과 정확한 host·agent·Codex home 일치를 확인하고, 호출 직전 정책을 다시 검사합니다. 기존 `dp1` 값 토큰은 동일한 이름·경로 값을 복원하면 재사용될 수 있으며 이후 저장소 변경으로 이미 경로가 펼쳐진 호출이 취소되지는 않습니다. 프리셋 관리와 권한 수리는 지원하지 않습니다. 프리셋 선택은 Windows/device/Antigravity/addressbook/handoff나 wake·Reply-To URI 대상과의 조합을 지원하지 않습니다. [MCP 프리셋 계약](https://github.com/abruption/session-peer/blob/v1.4.0/docs/mcp.md#v140-source-mcp-presets-359)을 참고합니다.

새 `list_presets` 메타데이터 결과에는 텍스트·구조화 결과 합산 64 KiB 제한이 적용됩니다. 기존 list/send의 성공 응답에 이 제한이나 새 projection을 적용하지 않습니다. 기존 네이티브 JSON과 전송 한도는 유지됩니다. 안전한 프리셋 메타데이터는 별도로 조회하거나 선택한 preflight에 포함합니다. 불명확한 I/O·디코드 결과로 자동 재시도하거나 독립적으로 확인된 queued/submitted 근거를 지우지 않습니다. 실제 전송의 불확실성은 `submitted:null`, `retryAllowed:false`로 보고될 수 있습니다. 제출·큐 등록은 여전히 소비나 ACK를 입증하지 않습니다.

[CLI `send --dry-run --explain-json`](https://github.com/abruption/session-peer/blob/v1.4.0/docs/cli-reference.md#v140-source-structured-send-preview-357)은 로컬·SSH의 한 목적지에 대한 projection이며 원문 host·home, 메시지·오류 내용을 의도적으로 제외합니다. `--json`과 함께 사용할 수 있지만 `--explain`, device/preset/address/handoff 조합은 거부합니다. MCP는 승인된 프리셋 경로를 검사·확장한 뒤 이 경로를 호출하며, 명시적 경로 옵션에 CLI `--preset`을 함께 전달하지 않습니다. 기존 `--explain`은 텍스트 전용이며 일반 list/send/doctor/update JSON은 기존 envelope를 유지합니다. 타입 오류, 거부, unknown 또는 상충하는 제출·소비 근거를 성공으로 승격하지 않습니다.

별도로 승인된 Python 호환 사본은 정확한 공개 스킬 태그·소스·해시를 사용합니다. 이 안내로 기존 런타임·스킬 릴리스 산출물, TypeScript 프로필, 전역 설치와 운영은 변경되지 않습니다.

## Python 1.5 MCP SDK 호환성

[공개 런타임 1.5.0](https://github.com/abruption/session-peer/releases/tag/v1.5.0), 소스 `9a0b23ff5e1f83e1cee4dc22bec7e3c0ca8063bb`는 안정판 MCP SDK 1.30 이상의 1.x와 2.3 이상의 2.x를 지원합니다. 선택 extra의 제약은 `mcp>=1.30,<3,!=2.0.*,!=2.1.*,!=2.2.*`입니다. SDK 2.0–2.2와 사전·개발 릴리스는 설치 도구가 허용했더라도 서버 시작 시 거부합니다. SDK import가 깨진 경우 다른 API로 조용히 전환하지 않습니다.

SDK 2를 사용하려면 실제 실행 중인 MCP 서버의 패키지 환경에 런타임 1.5.0 이상이 필요합니다. 관련 없는 standalone CLI의 버전 확인만으로는 충분하지 않습니다. 기존 안정판 SDK 1 환경은 계속 지원하므로 새 major가 나왔다는 이유만으로 옮길 필요는 없습니다. 요청된 업그레이드는 운영자가 쓰던 관리자·인터프리터·extra를 유지해야 합니다. manifest 변경, standalone 스크립트 업데이트나 서버 재시작만으로 설치된 SDK가 업그레이드되지는 않습니다. [고정 SDK 계약](https://github.com/abruption/session-peer/blob/v1.5.0/docs/mcp.md#sdk2-compatibility-candidate)을 참고합니다.

런타임 1.5.0에서는 기존 도구 6개, 프로젝트 결과 payload의 `schemaVersion:1`, 정책 버전 1/2, 권한, 호스트 승인과 unknown·자동 재시도 금지 동작은 그대로입니다. SDK 2에서도 subscriptions는 비활성화하며 subscription/listen, status, wait 인터페이스가 추가되지 않습니다. SDK major는 정책 schema나 스킬 버전과 별개입니다. 이 유지보수 프로필은 새 CLI·도구 경로를 추가하지 않으므로 스킬 0.5.2에서는 full coverage를 1.4.0으로 유지했고, SDK 2의 런타임 1.5.0 요구 조건을 따로 둡니다. 위의 1.3.2 SDK 제약과 날짜가 있는 CI 수치는 역사적 사실이며 SDK 2 수용 검증 기록이 아닙니다.

SDK 2의 Python 속성과 camelCase wire 별칭은 내부에서 맞춥니다. 협상한 프로토콜 버전마다 SDK가 생성하는 결과 envelope나 capability 필드의 바이트가 같다고 가정하지 마세요. 내부 프로젝트 결과 JSON은 바뀌지 않습니다. 크기 제한이 있는 metadata/preflight/diagnostic 결과에서 64 KiB는 상한이며, 그보다 작은 모든 payload의 수용을 보장하지 않습니다. SDK 2는 legacy 연결에서도 최신 서버 신원 metadata를 크기 계산에 포함하므로 SDK 1이 수용하는 경계 부근 결과를 보수적으로 거부할 수 있습니다. 이를 재시도 권한으로 해석하지 말고 거부·unknown 근거와 기존 재전송 금지 규칙을 유지합니다.

1.5.0 소스는 SDK 프로필 4개(최소 1.30.0, 최신 호환 1.x, 최소 2.3.0, 최신 호환 2.x)를 macOS·Linux와 Python 3.10/3.13/3.14에 조합한 CI 셀 24개를 정의합니다. 각 버전·감사 보고서와 프로토콜 fixture는 별도의 근거이며 이 스킬에서 실행한 테스트가 아닙니다. 모든 전이 의존성을 각각의 최소 버전으로 검사하거나 새 native/SSH/ACK/live OAuth 동작을 검증한 것도 아닙니다. [검증 범위](https://github.com/abruption/session-peer/blob/v1.5.0/docs/mcp.md#validation)를 참고합니다.

기본 런타임은 여전히 필수 외부 의존성 없이 Python 3.9를 지원하며, 선택 MCP에는 Python 3.10+, Relay에는 Python 3.11+가 필요합니다. 빌드 도구의 하한은 별개입니다. Hatchling 1.32.4와 1.33.0 모두 Python 3.10+ 빌드 인터프리터가 필요합니다. Python 3.9에서 기본 CLI를 사용할 때는 universal wheel이나 standalone 경로를 이용하며, 같은 인터프리터에서 sdist 직접 빌드도 된다고 추정하거나 운영자 환경을 임의로 교체하지 않습니다. [빌드·런타임 경계](https://github.com/abruption/session-peer/blob/v1.5.0/docs/releases/v1.5.0.md#compatibility-and-validation-boundaries)를 참고합니다. Node Control 의존성은 Python 배포물 밖에 있으며 별도로 승인된 서비스 업데이트가 필요합니다. 앞선 1.3.2 세션 정책 안내의 숫자를 기계적으로 바꾸지 않습니다.

## Python 1.6 세션 조회

페이지 단위로 조회하려면 실행 중인 MCP 서버가 1.6.0 이상이고 `tools/list`에 `list_sessions_page`가 나오는지 확인합니다. macOS/Linux에서 기존 정책의 `list` 권한이 있는 목적지와 에이전트를 하나씩 지정합니다. 수집 중 CLI와 운영자가 설정한 SSH가 실행될 수 있으므로 호스트 승인도 필요합니다. `include_inactive`는 불리언, `limit`는 1~50의 정수(기본값 50)를 사용합니다. 프리셋, 기기, 주소록이나 임의의 경로 재지정은 지원하지 않습니다.

`nextCursor`를 다음 호출의 `cursor`에 넣고 목적지, 에이전트, 비활성 세션 필터와 개수 제한을 그대로 유지합니다. null이면 종료합니다. 커서는 실행 중인 서버의 스냅샷에 묶인 불투명 값입니다. 30초 동안 사용하지 않으면 만료되며 스냅샷의 최대 수명은 10분입니다. 서버 재시작, 캐시 제거 또는 정책 변경으로 무효가 될 수 있습니다. 거부 결과가 새 조회를 시작하거나 자동 재시도를 허용하지는 않습니다. 인코딩된 결과의 상한은 64 KiB이므로 요청보다 적은 행이 반환될 수 있습니다.

- 일반 CLI 조회는 일부 Claude 레코드를 읽지 못해도 정상 행을 보존하고, 조회가 불완전하면 종료 코드 1을 반환합니다.
- 기존 MCP `list_sessions`는 일부 행을 `isError=true`와 함께 반환합니다.
- 유효한 `list_sessions_page` 결과는 `ok:true`, `complete:false`, `isError=false`일 수 있습니다. 불완전 사유를 확인하고 유효한 커서로만 이어갑니다. 거부 결과는 `ok:false`, `isError=true`, `retryAllowed=false`를 반환합니다. 조회는 대상 준비, 제출, 소비 또는 ACK의 근거가 아닙니다.

[MCP 페이지 조회 계약](https://github.com/abruption/session-peer/blob/v1.6.2/docs/mcp.md#bounded-session-listing-393)을 참고합니다. standalone 설치 검증기의 시작 단계 보호를 적용하려면 검증된 1.6.1 이상의 `install.sh` 자산을 사용합니다. 1.6.2 Control 핫픽스는 태그가 지정된 소스와 lockfile로 서비스를 별도 빌드·배포해야 적용됩니다. [설치 프로그램 릴리스](https://github.com/abruption/session-peer/releases/tag/v1.6.1) · [Control 릴리스](https://github.com/abruption/session-peer/releases/tag/v1.6.2)

## Python 1.6.3 Windows 회신과 Relay 가용성

Windows의 Claude 세션 간 직접 로컬 전송에서는 발신자 메타데이터와 회신을 활성화하고 발신 세션의 수신함을 확인할 수 있을 때 네이티브 회신 경로를 제공할 수 있습니다. SSH 전송은 발신 측에서 만든 회신 정보를 보존합니다. 호스트를 넘어 Windows 발신자에게 회신할 때도 목적지를 확인한 뒤 전체 `Reply-To` URI를 `send --to`에 전달합니다. PowerShell `Reply:` 명령은 호환성을 위해 표시됩니다. 회신 경로를 생략하려면 `--no-reply-to`를 사용합니다. [1.6.3 릴리스](https://github.com/abruption/session-peer/releases/tag/v1.6.3)를 참고합니다.

Abruption의 호스팅 Relay는 2026-11-27에 종료됐습니다. Direct 페어링과 운영자가 구성한 자체 호스팅 Relay는 계속 사용할 수 있습니다. `--relay-login`을 쓰기 전에 해당 배포 환경에 호환되는 Control이 있는지 확인합니다. 1.6.3의 Control 의존성 갱신은 태그가 가리키는 소스와 잠금 파일로 서비스를 별도 빌드하고 배포해야 적용됩니다. [종료 공지](https://github.com/abruption/session-peer/issues/413)를 참고합니다.

## Python 1.7 로컬 Codex 활성 턴 입력

사용자가 실행 중인 특정 Codex 턴에 입력을 보내 달라고 명시한 경우에 `steer`를 사용합니다. 일반 `send`의 입력은 계속 큐에 들어갑니다. 1.7.0에서는 Python 3.11 이상, 선택한 CLI 환경에 설치된 `session-peer[steering]` 추가 패키지, 이미 실행 중인 네이티브 Codex 0.174.0 App Server가 필요합니다. 두 `steer` 하위 명령의 도움말을 확인합니다. Linux/macOS에서는 비공개 Unix 소켓을 사용하고, Windows에서는 기능 토큰으로 인증하는 IPv4 루프백 연결을 사용합니다. Windows 서버 토큰은 비공개로 유지합니다.

정확한 `codex:UUID`와 신뢰할 수 있는 Codex 실행 파일 및 예상 Codex 홈의 절대 경로를 지정해 `steer inspect`를 실행합니다. 대상, 엔드포인트, 실행 파일과 홈을 그대로 유지하고 반환된 `targetToken`을 60초 안에 `steer submit --target-token`에 전달합니다. 토큰은 재사용할 수 있으며 중복 제출을 막지 않습니다. Dry-run은 연결과 메타데이터를 검사하며 입력을 보내지 않습니다. 승인된 제출에는 최대 64 KiB의 UTF-8 메시지 하나를 사용합니다. Linux/macOS에서는 `--stdin`, 지원되는 모든 플랫폼에서는 `--message-file`을 쓸 수 있습니다.

`--json`으로 `status`와 `submitted`를 확인합니다. `accepted`는 관측한 턴에 대한 제출을 App Server가 수락했다는 뜻입니다. 종료 코드가 0이 아니라는 사실만으로는 미제출을 확인할 수 없습니다. 메시지 소비, ACK, 작업 완료는 별도 근거로 확인합니다. `unknown`이면 원래 시도와 결과를 보존하고 자동 재시도나 `send` 전환을 하지 않습니다. 명령 예시와 Windows 토큰 설정은 [CLI 레퍼런스](https://github.com/abruption/session-peer/blob/v1.7.0/docs/cli-reference.md#local-codex-steering)를 참고합니다.

## Python 1.7.2 MCP 출력과 로컬 Codex 조회 한도

일반 MCP 호출 전에 실행 중인 서버의 버전을 확인합니다. 1.7.2에서 MCP가 CLI 출력을 수집하는 한도는 stdout 4 MiB, stderr 64 KiB이며, MCP 페이지 및 메타데이터 결과 한도와는 별개입니다. 어느 한쪽이라도 초과하면 앞부분이 유효한 JSON이더라도 `cli_output_limit`으로 수집 결과 전체를 거부합니다. 전송 중 이 오류가 발생하면 원래 시도를 보존하고 제출 결과를 미확정으로 보고합니다. 자동 재전송이나 경로 전환을 하지 않습니다. [MCP 레퍼런스](https://github.com/abruption/session-peer/blob/v1.7.2/docs/mcp.md)를 참고합니다.

로컬 Codex 조회의 원본 행 수를 제한하려면 선택한 Python CLI가 1.7.2 이상이고 `list --help`에 `--codex-source-limit`이 표시되는지 확인합니다. `list --agent codex --codex-source-limit N`에서 N은 1부터 20,000까지의 정수입니다. 이 옵션은 로컬에서만 사용할 수 있습니다. 종료 코드가 0이어도 JSON의 `discovery.codex.truncated`를 확인합니다. 값이 true이면 처음 N개 행이 요청한 범위에 속하며, 마지막 추가 행은 한도 초과 표식이므로 대상 선택에서 제외합니다. [CLI 레퍼런스](https://github.com/abruption/session-peer/blob/v1.7.2/docs/cli-reference.md#quick-start)를 참고합니다.

1.7.2 MCP 서버는 로컬 Codex 페이지 조회에서 요청한 페이지 크기와 별개로 기존 스냅샷 한도인 20,000행을 원본 수집 단계부터 적용합니다. 행이 초과되면 `collection_row_limit`으로 거부하며 출력 수집 한도에 먼저 걸리면 `collection_output_limit`으로 거부할 수 있습니다. 두 경우 모두 새 스냅샷이나 커서를 만들지 않습니다. 페이지 크기를 바꿔도 원본 행 한도는 달라지지 않습니다. 승인된 경로를 유지하고 거부 결과를 보고합니다. SSH에서는 이전 원격 CLI와의 호환을 위해 이 옵션을 전달하지 않습니다. [MCP 레퍼런스](https://github.com/abruption/session-peer/blob/v1.7.2/docs/mcp.md)를 참고합니다.

## 스킬 설치

```bash
npx -y skills@latest add abruption/session-peer-skill \
  --skill session-peer --global \
  --agent claude-code --agent codex --agent antigravity \
  --copy --yes
```

Skills CLI는 Claude Code용 사본과 Codex·Antigravity가 사용하는 공용 agents 디렉터리의 사본을 설치합니다. 현재 세션이 스킬 목록을 자동으로 갱신하지 않으면 에이전트를 다시 시작하거나 새 에이전트 세션을 시작합니다.

설치 결과는 다음 명령으로 확인합니다.

```bash
npx -y skills@latest list --global --json
```

## 업데이트

```bash
npx -y skills@latest update session-peer --global --yes
```

업데이트 명령은 설치할 때 기록한 소스 ref를 확인합니다. 태그에 고정했다면 최신이라는 결과는 그 태그의 내용이 바뀌지 않았다는 뜻이며, GitHub의 최신 릴리스로 이동한다는 뜻은 아닙니다. `skills@latest`는 스킬 버전이 아니라 Skills CLI 버전을 선택합니다. 더 새로운 공개 스킬을 채택하려면 기존 관리자·에이전트·복사/링크 방식을 유지해 승인된 새 태그를 명시적으로 다시 추가합니다. lock 파일을 직접 편집하거나 개발 `main`으로 바꾸어 고정을 우회하지 않습니다. [Skills CLI 고정 ref 업데이트 구현](https://github.com/vercel-labs/skills/blob/e781cb4d07433dfe1d19e924ed45cc61738c55ec/src/update.ts#L701)을 참고합니다.

버전을 고정해 설치하려면 공개된 스킬 릴리스의 태그를 사용합니다. 아래 명령은 `v0.7.0` 공개 이후에 사용할 수 있습니다.

```bash
npx -y skills@latest add \
  https://github.com/abruption/session-peer-skill/tree/v0.7.0/session-peer \
  --skill session-peer --global \
  --agent claude-code --agent codex --agent antigravity \
  --copy --yes
```

## 버전 메타데이터

[session-peer/SKILL.md](../session-peer/SKILL.md)는 [Agent Skills 명세](https://agentskills.io/specification)에 따라 frontmatter(문서 맨 앞의 설정 영역)의 `metadata` 맵에 기계가 읽을 수 있는 버전 정보를 기록합니다. 맵은 키와 값으로 정보를 나타내는 형식입니다.

| 키 | 의미 |
|---|---|
| `version` | 스킬 릴리스 버전이며 `vX.Y.Z` 태그와 일치합니다 |
| `runtime-min-version` | 명시된 기본 명령 경로의 CLI 호환성 하한입니다. 보안 권장 버전이나 선택 기능의 요구 버전과 별개입니다 |
| `runtime-full-version` | 스킬이 사용을 안내하는 공개 CLI 명령 경로의 기능 범위 기준입니다. 별도로 구분한 실험적 절차와 이후 보호 조치 안내는 포함하지 않으며, 최신 버전이나 보안 수준을 보증하지 않습니다 |

도구는 이 값을 읽어 스킬이나 런타임이 오래되었음을 알릴 수 있습니다. 런타임 1.0.1 이상은 `skillUpdates`로 오래된 스킬을, `session-peer doctor`로 호환되지 않는 스킬을 알릴 수 있습니다. 스킬은 처음 설치할 때 사용한 관리자로 업데이트합니다. 런타임을 업그레이드해도 별도로 관리되는 스킬 파일은 업데이트되지 않습니다.

## Codex 회신 대기

일반 `send`로 Codex에 보낸 입력은 진행 중인 턴이 끝날 때까지 큐에서 대기합니다. 따라서 스킬은 작업 중인 Codex 세션에서 회신이 오지 않는 것을 정상으로 보고, 요청을 다시 보내거나 회신을 재촉하지 않습니다. 다음 단계를 진행하려면 회신이 필요한 경우, 에이전트는 요청과 회신을 연결하는 식별자(correlation token)와 재개할 단계를 기록한 뒤 턴을 종료하여 작업을 일시 중지합니다. 같은 식별자의 회신이 도착하면 기록한 단계부터 재개합니다. Codex 송신자도 자신의 큐로 회신을 받으므로 다른 작업을 계속하면 회신을 받는 시점이 늦어집니다.

## 정본과 호환 사본

이 저장소의 [session-peer/SKILL.md](../session-peer/SKILL.md)가 배포되는 스킬의 정본입니다. session-peer 런타임 저장소에 남아 있는 사본은 전환 기간용 호환 스냅샷입니다. 런타임 명령과 전송 동작은 계속 [session-peer 저장소](https://github.com/abruption/session-peer)에서 관리합니다.
