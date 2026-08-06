# Task Tree UI 리모델링 계획서 (초안)

- 브랜치: `task-tree-ui`
- 기준 커밋: `8628090` (main, "부호 반전 롤백")
- 이 문서 작성 시점까지 **소스 코드는 한 줄도 수정하지 않았음** — 정적 분석 + 기존 `ARCHITECTURE.md`(레포 루트, 코드베이스 정적 분석 문서, 미커밋 상태) 교차 검증으로 작성.
- 목적: 4단계 리모델링(Task Tree UI → 통합 대시보드 → 연동 → Fleet Dashboard 연동)의 설계를 코드 작성 전에 확정하기 위한 문서. **여기까지는 계획만 다루며, 사용자 승인 후 1단계부터 별도로 착수한다.**

---

## 목차

0. [전제와 확인 사항](#0-전제와-확인-사항)
1. [현행 구조 요약](#1-현행-구조-요약)
2. [세 대시보드 탭의 공통점/차이점과 통합 가능성](#2-세-대시보드-탭의-공통점차이점과-통합-가능성)
3. [Task / SubTask 데이터 모델](#3-task--subtask-데이터-모델)
4. [로봇 프로파일 스키마](#4-로봇-프로파일-스키마)
5. [제어 프로토콜 JSON 스키마 초안](#5-제어-프로토콜-json-스키마-초안)
6. [단계별 변경 지점](#6-단계별-변경-지점)
7. [노드 그래프를 Sub Task 컨텍스트에 바인딩하는 방법](#7-노드-그래프를-sub-task-컨텍스트에-바인딩하는-방법)
8. [단계별 완료 판정 기준](#8-단계별-완료-판정-기준)
9. [리스크 / 회귀 위험](#9-리스크--회귀-위험)
10. [열린 질문](#10-열린-질문)

---

## 0. 전제와 확인 사항

- `main` 브랜치에서 `task-tree-ui` 브랜치를 새로 생성함 (완료).
- 이 대화 턴에서는 계획서 작성 외 어떤 소스 파일도 수정하지 않음.
- `ARCHITECTURE.md`는 이미 레포에 존재하지만 git에는 커밋되어 있지 않은 상태(untracked)이며, 최근 커밋(`8628090`, 2026-06-25)과 코드가 정확히 일치함을 직접 대조 확인했다. 이 계획서는 그 문서의 세부 서술을 코드 재확인을 통해 검증한 뒤 기반으로 삼았다.
- `refactoring_requirements.md`(레포 루트, 커밋됨)에 이전에 "교수님"이 제시한 리팩토링 방향(파일 분할, DPG 의존성 제거, List 기반 UI 스키마, Data-flow 지향 엔진, Enum 상태, `InputManager` 비동기화, MQTT/ZeroMQ 미들웨어 제안)이 이미 존재한다. 이번 Task Tree 리모델링 방향("PyGui는 로봇 무관 범용 관리자 + 제어 프로토콜 JSON까지만 생성, SDK 호출은 온디바이스로 이관")은 이 기존 방향과 같은 축(UI/로직 분리, 로봇별 코드 분기 제거)에 있다. 다만 이번 계획서는 사용자가 지시한 4단계 범위로 한정한다.

---

## 1. 현행 구조 요약

### 1.1 레이어 구조

```
main.py                 진입점 — Go1 모듈 선택(core/config.py 자동 재생성), MT4/EP 초기화 함수 import, start_gui() 호출
core/
  engine.py              전역 node_registry / link_registry / is_running / run_generation, execute_graph_once() — 실행 엔진의 심장부
  factory.py             NodeFactory.create_node(type_str) — 타입 문자열 → 노드 인스턴스, 거대한 if/elif 체인
  input_manager.py       텍스트 입력 포커스 상태만 실제로 쓰임(키 상태 추적 기능은 죽은 코드)
  serializer.py          save_graph/load_graph — Node_Files/*.json, 인덱스+이름 이중 저장으로 하위호환
  mission_utils.py       Go1/EP01 미션 파이프라인 공용 헬퍼(페이로드 정규화, HTTP POST)
  mt4_config.py / go1_config.py / ep01_config.py / ep_manager.py / config.py   로봇별 설정 로더 + EP 워커 프로세스 관리자
nodes/
  base.py                BaseNode(ABC), BaseRobotDriver(ABC) — 확장점
  common.py              START/COND_KEY/LOGIC_IF/LOGIC_LOOP/CONSTANT/PRINT/LOGGER
  robots/
    mt4.py (690줄)        MT4RobotDriver, UniversalRobotNode(실제 정의 위치), MT4Action/Keyboard/Unity/보정체인 4종
    go1.py (약 5125줄)    Go1RobotDriver, keepalive 스레드, 비전 파이프라인, 미션 3단, 자동회피
    ep01.py (2066줄)      EPRobotDriver, EP 키보드/액션/카메라, 미션 4단(액션 노드 분리)
    ep01_worker.py (202줄) EP SDK를 실제로 로드하는 별도 OS 프로세스(WorkerServer, TCP JSON 라인 프로토콜)
    tello.py (416줄)      TelloRobotDriver 등 — README 미기재, 완성된 부가 기능
  go1_sp/                 go1_old.py / go1_quiz.py / go1_answer.py — select_go1_module() 스캔 대상 밖, 로드되지 않는 레거시/교육용 변형
ui/
  dpg_manager.py (2397줄) DPG 렌더 루프, 노드 팔레트/링크 콜백, NodeUIRenderer(약 40개 _render_XXX), 대시보드 6탭, 백그라운드 스레드 2종
```

### 1.2 노드 정의/등록 방식

- 모든 노드는 `nodes/base.py`의 `BaseNode(ABC)`를 상속하고, `NodeFactory.create_node(node_type, node_id)`가 문자열 타입명을 실제 클래스로 매핑한다(`core/factory.py:72-178`, 거대한 if/elif). 생성된 노드는 즉시 `node_registry[node_id] = node`로 등록된다.
- **로봇 드라이버 노드는 예외적으로 다형성 확장점을 갖는다.** `nodes/base.py`의 `BaseRobotDriver(ABC)`는 `get_ui_schema()` / `get_settings_schema()` / `execute_command(inputs, settings)` 3개만 구현하면 되고, `UniversalRobotNode`(정의 위치는 `nodes/robots/mt4.py:370`, 이름과 달리 범용 셸)가 그 스키마를 읽어 입력 핀·설정 핀을 자동 생성한다. `MT4_DRIVER`/`GO1_DRIVER`/`EP_DRIVER`/`TELLO_DRIVER` 4개 노드 타입이 전부 `UniversalRobotNode(node_id, XxxRobotDriver(), ...)` 형태로 생성된다(`core/factory.py:92,107,118,152`).
- Go1 노드 클래스들은 `core.config.GO1_MODULE_NAME`(실행마다 자동 재생성되는 캐시 파일) 기준으로 `importlib.import_module`을 통해 동적 로딩된다(`core/factory.py:16`). EP 노드는 `node_type.startswith("EP_"/"EP01_")`일 때만 지연 로딩된다(네이티브 SDK 크래시 위험 격리 목적, `core/factory.py:121-174`).
- **새 로봇 종류 추가는 이 확장점 하나로 충분**하다는 것이 현재 구조의 핵심 강점이며, 이번 리모델링의 "로봇 프로파일" 설계도 이 지점 위에 얹는다.

### 1.3 노드 간 데이터 전달 구조

- `nodes/base.py`의 `PortType.FLOW`/`PortType.DATA` 두 종류 핀이 있고, Flow 핀은 실행 순서를, Data 핀은 값 전달을 담당한다(값은 매 프레임 소스 노드의 `output_data`를 그대로 읽어감, 실행 전파와 무관).
- `BaseNode.fetch_input_data(input_attr_id)`가 `link_registry`(전역 dict, `{'source', 'target', 'src_node_id', 'dst_node_id'}` 형태)를 조회해 상류 노드의 `output_data`를 읽어온다.
- **하드웨어 통신은 대부분 `execute()` 안에서 직접 일어나지 않는다.** 로봇 드라이버 노드는 전역 딕셔너리(`go1_node_intent`, `ep_node_intent`, `mt4_target_goal` 등)에 "의도"만 기록하고, 실제 시리얼/UDP/SDK 송신은 별도 백그라운드 스레드(또는 별도 프로세스)가 자신만의 주기로 수행한다. 그래프 실행 주기(20ms)와 하드웨어 통신 주기가 분리되어 있다.

### 1.4 탭·레이아웃 구성 코드

- `ui/dpg_manager.py:1871`의 `__init_ui__()`가 UI 전체를 구성한다. 구조는 단일 `dpg.window(tag="PrimaryWindow")` 안에:
  1. `dpg.tab_bar()` — MT4 Dashboard / Go1 Dashboard / EP Dashboard / **Tello Dashboard**(README 미기재) / Files & System / Performance, 6개 탭(`ui/dpg_manager.py:1881-2078`). 전부 매 프레임 폴링 방식으로 `dpg.set_value` 갱신(이벤트 기반 아님).
  2. 구분선 아래 **노드 팔레트**(Core/MT4/Go1&Vision/Tello/EP01 섹션별 버튼 + `RUN SCRIPT` 버튼, `:2082-2146`).
  3. **단일 전역 노드 그래프 캔버스**: `dpg.node_editor(tag="node_editor", callback=link_cb, delink_callback=del_link_cb)` (`:2148`). 탭 바와 별개로 항상 화면 하단에 존재 — 탭을 전환해도 그래프 캔버스는 그대로 유지된다.
- 즉 현재는 "대시보드 탭 여러 개 + 캔버스 1개"가 하나의 창에 함께 떠 있는 구조이며, `node_registry`/`link_registry`도 모듈 전역 싱글턴이다. 이 두 가지(단일 캔버스, 전역 레지스트리)가 3단계(Task Tree ↔ 그래프 연동)의 핵심 제약 조건이 된다(§7 참조).

### 1.5 스크립트 실행(RUN SCRIPT) 경로

- `toggle_exec` 콜백(`RUN SCRIPT` 버튼)이 `core.engine.is_running`을 반전시킨다.
- 메인 루프는 별도 스레드가 아니라 **동기 렌더 루프**: `while dpg.is_dearpygui_running(): ... dpg.render_dearpygui_frame()`. `LOGIC_RATE=0.02`(20ms)로 스로틀링해 `is_running`이 True이고 마지막 실행 이후 20ms가 지났을 때만 `NodeUIRenderer.sync_ui_to_state()` → `core.engine.execute_graph_once()`를 호출한다.
- `execute_graph_once()`(`core/engine.py:57-145`)는 ①Pre-exec(Flow와 무관하게 매 틱 폴링되는 노드 타입 화이트리스트, `LOGIC_LOOP`/`GO1_MISSION_RECV`/`EP01_MISSION_RECV`는 Flow 펄스까지 캡처) → ②`START` 노드부터 BFS로 Flow 체인 실행(`MAX_STEPS=300`) 순으로 동작하는 무상태 단발 함수다.

### 1.6 제어 명령이 실제로 SDK/네트워크로 나가는 지점 (현재 "경계" 위치)

이번 리모델링의 방향("SDK 호출은 온디바이스 뒤로 물러나야 한다")과 직결되는, 현재 코드에서 실제로 하드웨어/네트워크를 건드리는 지점들이다.

| 로봇 | 나가는 지점 | 방식 |
|---|---|---|
| MT4 | `MT4RobotDriver.execute_command()` 안, `ser.write(cmd.encode())` (`nodes/robots/mt4.py:361`) | G-code 유사 문자열, 시리얼 직접 write |
| MT4 | `MT4CommandActionNode` — 드라이버를 거치지 않고 **직접** 시리얼 전송 | 시리얼 |
| Go1 | 전역 스레드 `go1_keepalive_thread` (DT=0.02s) 안, `udp.SetSend`+`udp.Send()` (SDK 있을 때) 또는 `cmd_vel` UDP 텍스트(SDK 없을 때) | Unitree SDK 또는 UDP 폴백 |
| EP | `ep01_worker.py`의 `ep_comm_thread`(0.05s 주기) — **GUI 프로세스가 아니라 별도 OS 프로세스** 안에서 `robomaster` SDK 호출 | TCP JSON IPC → 워커 프로세스 → SDK |
| Tello | `tello_keepalive_thread` + `send_rc_control()` | `djitellopy` SDK, UDP |

- 공통적으로 **드라이버 노드(`execute_command`)는 "의도"만 전역 상태에 기록하고, 실제 송신은 별도 스레드/프로세스**가 담당한다는 점은 이미 이번 리모델링이 요구하는 "생성(의도/프로토콜)과 전송(SDK)의 분리"와 구조적으로 유사하다. 단, EP만 프로세스 경계로 실제 격리되어 있고 MT4/Go1/Tello는 같은 프로세스 내 스레드 경계에 그친다 — 즉 "온디바이스로 물러난다"는 목표에 가장 가까운 선례는 **EP 워커 아키텍처**다(§7, §10-Q1에서 재언급).

---

## 2. 세 대시보드 탭의 공통점/차이점과 통합 가능성

### 2.1 공통점

- 6탭 모두 **매 프레임 폴링 + `dpg.set_value` 갱신** 방식(이벤트 기반 아님).
- MT4/Go1/EP/Tello 4개 로봇 탭 모두 아래 요소를 어떤 형태로든 갖는다: **연결 상태 표시**, **좌표/오도메트리 표시**, **명령 속도/자세 표시**, **연결 버튼 또는 검색 기능**, **정지(Emergency/Stop) 기능**.
- 4개 로봇 드라이버 모두 `BaseRobotDriver` + `UniversalRobotNode` 조합으로 이미 "스키마 기반 범용 셸"을 공유한다(§1.2). 대시보드만 아직 이 패턴을 따르지 않고 로봇별로 하드코딩되어 있다.

### 2.2 차이점

| 항목 | MT4 | Go1 | EP | Tello(참고) |
|---|---|---|---|---|
| 연결 방식 | 시리얼(로컬) 또는 라즈파이 브릿지(TCP JSON) | SDK(UDP) 또는 텍스트 UDP 폴백, mDNS 자동탐색 | **별도 OS 프로세스**(워커) + TCP JSON IPC, 다중 인스턴스 | UDP(djitellopy) |
| 축/파라미터 | x,y,z,roll,gripper (포즈) | vx,vy,vyaw,body_height (속도) | vx,vy,wz,arm_dx,arm_dy,grip (속도+팔) | vx,vy,vz,vyaw (속도) |
| 기종 전용 기능 | 경로 Record&Play, 중력처짐/캘리브레이션/툴팁/백래시 보정 체인 | 특수동작(백플립/댄스 등), 비전 파이프라인, 자동회피, 원격 미션 3단 | LED, 블래스터, 팔/그리퍼, 다중 워커 관리, 원격 미션 4단 | 이착륙, 플립 |
| 프로세스 모델 | GUI 프로세스 내 스레드 | GUI 프로세스 내 스레드 | **별도 프로세스**(다중 가능) | GUI 프로세스 내 스레드 |
| 안전장치 | 클램프(MT4_LIMITS), 충돌 락(`mt4_collision_lock_until`) | 속도 클램프, 데드맨 타임아웃, E-STOP 홀드, 자동회피 우선순위 | (문서상 명시적 기술 없음 — §9 리스크 항목) | Emergency Stop 액션 |

### 2.3 통합 가능성 판정

**통합 가능.** 이미 `BaseRobotDriver`/`UniversalRobotNode`가 "드라이버 로직 ↔ UI 스키마"를 분리해 둔 선례가 있으므로, 대시보드도 같은 방향(스키마+프로파일 기반)으로 통합할 수 있다. 다만 다음 두 가지는 **코드 분기가 아니라 프로파일 데이터로 표현**해야 통합의 의미가 있다(§4):

1. **파라미터 축 차이**(포즈형 vs 속도형): 대시보드 표시 필드 목록을 프로파일의 `dashboard_fields`로 선언.
2. **기종 전용 기능**(Special Motions, 보정 체인, LED/블래스터 등): 프로파일의 `capabilities`에 존재 여부만 선언하고, UI는 `capabilities.xxx`가 있을 때만 해당 패널을 렌더링(§4.3).

**EP의 "별도 프로세스" 모델은 통합 대시보드의 예외로 남긴다.** 워커 목록 조회(`ep_manager.list_workers()`)와 다중 인스턴스 선택 UI는 프로파일로 흡수하기보다, 통합 대시보드 상단에 "로봇 인스턴스 선택기"(EP뿐 아니라 향후 다중 로봇 전체에 적용 가능하게 일반화)로 승격시키는 편이 자연스럽다 — 이는 §3의 SubTask "담당 로봇 ID" 개념과도 맞닿아 있다.

### 2.4 온디바이스 이관 vs 관리자 UI 잔류 분류표

| 기능 범주 | 현재 위치(로봇별) | 이관 대상 | 근거 |
|---|---|---|---|
| SDK/시리얼 연결·초기화(홈잉, keepalive, 재연결) | `init_mt4_serial`, `auto_reconnect_mt4_thread`, `go1_keepalive_thread`, `ep01_worker.py` 전체 | **온디바이스** | "로봇 종류별 세부 제어는 온디바이스가 담당"의 핵심 대상. EP는 이미 프로세스 경계로 분리되어 있어 선례로 삼기 가장 쉬움. |
| 좌표계/보정 변환(MT4 SAG/CALIB/TOOLTIP/BACKLASH, Go1 오도메트리 적산) | `nodes/robots/mt4.py` 4종 노드, `go1_keepalive_thread` 내부 | **온디바이스** | 로봇 기구학에 종속된 로직. |
| 특수동작 상태머신(Go1 백플립/댄스 등 모드번호·타이밍) | `go1_keepalive_thread`의 `special_runtime` | **온디바이스** | SDK 모드 번호 매핑 자체가 로봇 종속적. |
| 안전 클램프/데드맨 타임아웃/E-STOP 판정 로직 | 각 로봇 스레드 내부에 하드코딩 | **온디바이스(단, 트리거는 관리자 UI에 잔류)** | 통신 두절 시에도 로봇이 자율적으로 안전정지해야 하므로 로직 자체는 온디바이스에 있어야 한다. 관리자 UI는 "정지 명령을 보낼 수 있는 버튼"만 가지면 된다(§9 리스크 참고). |
| 연결 상태/오도메트리/배터리/네트워크 표시 | 6개 대시보드 탭 | **관리자 UI 잔류(read-only)** | 통합 대시보드가 흡수할 핵심 대상. |
| 로봇 선택/IP·SN 등록/탐색(mDNS, STA 스캔) | Go1 Discover, EP STA 스캔 | **관리자 UI 잔류** | "어떤 로봇을 관리할지"는 관리자의 책임. |
| 조종 입력(키보드 텔레옵, Unity 릴레이) | `MT4/GO1/EP/TELLO_KEYBOARD`, `*_UNITY` | **관리자 UI에서 프로토콜 JSON 생성까지만, 실행은 온디바이스** | §5 스키마의 핵심 대상. |
| 경로 Record & Play(원시 로깅) | MT4 백그라운드 로거 | **온디바이스 로깅 + 관리자는 트리거만** | |
| 비전 파이프라인(어안 보정/ArUco/Depth) | Go1 비전 5종 노드 | **온디바이스(카메라가 로봇에 물려있으므로)** | 단, 결과 스트리밍(Flask MJPEG)은 당분간 관리자 확인용으로 잔류 가능. |
| 원격 미션 3~4단 파이프라인(수신→결정→디스패치→액션) | `core/mission_utils.py` + Go1/EP01 미션 노드 | **결정 로직은 관리자(Task Tree)로 흡수, 디스패치 이후는 온디바이스** | 이 파이프라인이 사실상 지금 계획하는 Task/SubTask 모델의 원형이다(§3). |
| EP 워커 프로세스 관리(spawn/list/scan) | `core/ep_manager.py` | **관리자 UI 잔류(로봇이 실제 온디바이스로 이관되기 전까지 과도기 계층)** | 장기적으로는 온디바이스 에이전트가 이 역할을 대체할 수 있으나, 이번 4단계 범위에서는 유지. |

---

## 3. Task / SubTask 데이터 모델

### 3.1 설계 배경

기존 `core/mission_utils.py` + Go1/EP01 미션 파이프라인(§1.6, §2.4)이 이미 "원격에서 미션을 받아 수락/거절하고 경로·액션 JSON을 만들어 디스패치"하는 흐름을 갖고 있다. Task/SubTask 모델은 이 흐름을 로봇 종류에 무관하게 일반화하고, **포인트 기반 분해**와 **자연어 분해** 두 가지 입력 방식을 모두 흡수할 수 있는 상위 구조로 설계한다.

### 3.2 엔티티

```
MissionRun (= "뿌리 세대")
 ├─ mission_run_id
 ├─ mission_id            (사용자가 인지하는 상위 미션. 재계획해도 유지되는 값)
 ├─ generation             (0부터 증가, 재계획마다 +1)
 ├─ parent_branch          (nullable) { mission_run_id, subtask_id }  ← 어느 뿌리의 어느 SubTask에서 분기됐는지
 ├─ status                 ACTIVE | SUPERSEDED   (SUPERSEDED = 이력으로만 남음)
 ├─ root_subtask_id
 ├─ created_at
 └─ superseded_at          (nullable)

SubTask
 ├─ subtask_id
 ├─ mission_run_id          (소속 MissionRun)
 ├─ parent_subtask_id       (nullable = 이 MissionRun의 루트)
 ├─ order_index             (같은 부모 아래 실행 순서, 세로 트리의 세로 위치)
 ├─ label                   (표시용 이름, 예: "1m 전진")
 ├─ origin
 │   ├─ mode                POINT | NL_DECOMPOSITION
 │   ├─ raw_input            원본(좌표 목록 또는 자연어 문장)
 │   └─ decomposer_id         이 SubTask를 만든 분해기 식별자(§3.4)
 ├─ assigned_robot_id       (nullable — 미배정 상태 허용)
 ├─ required_docker_image   (string 또는 list[string])
 ├─ status                  PENDING | IN_PROGRESS | DONE | FAILED | SUPERSEDED
 ├─ control_mode            선택된 제어 방식 식별자 (예: "node_graph:<저장된 그래프 파일명>")
 ├─ control_protocol        (nullable) 확정된 제어 프로토콜 JSON(§5) 또는 그 참조 경로
 ├─ created_at / updated_at
 └─ replanned_to            (nullable) 이 SubTask에서 재계획이 트리거됐다면 새로 생긴 MissionRun.mission_run_id
```

- **재계획 표현**: 사용자가 명시한 "해당 Sub Task 아래에 새 뿌리가 분기되고 기존 뿌리는 이력으로 남음"을 `MissionRun.parent_branch`로 표현한다. 즉 하나의 SubTask 트리 안에 자식으로 다시 매달리는 것이 아니라, **완전히 새로운 MissionRun(새 Main 노드)이 생성되고 그 `parent_branch`가 이전 SubTask를 가리킨다.** 기존 MissionRun은 `status=SUPERSEDED`로 바뀔 뿐 삭제되지 않는다 — Task Tree UI는 `status=ACTIVE`인 MissionRun만 "현재 트리"로 그리고, 나머지는 히스토리 뷰(예: 접힌 타임라인)로 보여준다.
- 같은 `mission_id`를 공유하는 MissionRun들을 시간순으로 나열하면 전체 재계획 이력이 복원된다.

### 3.3 직렬화 포맷

기존 `core/serializer.py`가 `Node_Files/*.json`을 사용하는 것과 동일한 스타일(단순 JSON, 필드명 그대로)을 따른다.

```json
{
  "mission_id": "mission_2026_08_06_01",
  "mission_runs": [
    {
      "mission_run_id": "run_0",
      "generation": 0,
      "parent_branch": null,
      "status": "SUPERSEDED",
      "root_subtask_id": "st_001",
      "created_at": "2026-08-06T09:00:00",
      "superseded_at": "2026-08-06T09:40:00",
      "subtasks": [
        {
          "subtask_id": "st_001",
          "parent_subtask_id": null,
          "order_index": 0,
          "label": "1m 전진",
          "origin": {"mode": "NL_DECOMPOSITION", "raw_input": "1m 전진 후 45도 좌회전해서 거울 탐지까지 주행", "decomposer_id": "dummy_v0"},
          "assigned_robot_id": "go1_01",
          "required_docker_image": "go1-onboard:latest",
          "status": "SUPERSEDED",
          "control_mode": "node_graph:go1_forward_1m.json",
          "control_protocol": null,
          "replanned_to": "run_1"
        }
      ]
    },
    {
      "mission_run_id": "run_1",
      "generation": 1,
      "parent_branch": {"mission_run_id": "run_0", "subtask_id": "st_001"},
      "status": "ACTIVE",
      "root_subtask_id": "st_101",
      "subtasks": ["... 이하 동일 구조 ..."]
    }
  ]
}
```

- `mission_runs`를 리스트로 두고 `status`/`parent_branch`로 계보를 표현하는 이유: 트리를 다중 트리(forest) 대신 "세대(generation) 목록 + 분기점 포인터"로 저장하면, 기존 `serializer.py`가 이미 쓰는 "평면 리스트 + id 참조" 패턴(§1, `core/serializer.py`의 노드/링크 저장 방식)과 스타일이 맞고, 로드 시 `_resolve_port_with_fallback()`류의 폴백 로직을 그대로 본떠 만들기 쉽다.

### 3.4 분해기(Decomposer) 인터페이스 — 지금은 껍데기만

```python
class SubtaskDecomposer(ABC):
    @abstractmethod
    def decompose(self, raw_input, context: dict) -> list[SubtaskDraft]:
        """raw_input(좌표 목록 또는 자연어 문장)을 SubtaskDraft 목록으로 변환."""

@dataclass
class SubtaskDraft:
    label: str
    origin_mode: str          # "POINT" | "NL_DECOMPOSITION"
    origin_payload: dict      # 좌표 또는 분해 근거(문장 조각, 신뢰도 등 자유 형식)
    suggested_robot_hint: str | None = None
    suggested_docker_image: str | None = None
```

- **1단계에서 실제로 구현하는 것은 `PointListDecomposer`(더미)뿐**이다. 좌표 리스트를 받아 SubtaskDraft를 1:1로 생성하는 가장 단순한 구현이며, 지금 방식(포인트 단위)과 100% 동일하게 동작하도록 만든다.
- `NLCommandDecomposer`("1m 전진 후 45도 좌회전해서 거울 탐지까지 주행" → 3개 SubTask)는 **인터페이스 문서화만 하고 구현하지 않는다.** 나중에 규칙 기반이든 LLM 기반이든 이 인터페이스만 만족하면 Task Tree UI/데이터 모델 변경 없이 꽂을 수 있다.
- 이 인터페이스는 `dearpygui`를 import하지 않는 순수 파이썬 모듈에 둔다(§10-Q1과 직결).

---

## 4. 로봇 프로파일 스키마

### 4.1 목적

§2.3에서 판정한 대로, 기종별 차이(파라미터 축, 기종 전용 기능, 안전 한계값)를 **코드 분기가 아니라 데이터**로 표현하기 위한 스키마.

### 4.2 스키마 초안

```json
{
  "profile_version": "1.0",
  "robot_type": "GO1",
  "display_name": "Unitree Go1",
  "driver_node_type": "GO1_DRIVER",
  "control_axes": {
    "kind": "velocity",
    "fields": [
      {"key": "vx", "label": "Vx (m/s)", "min": -0.4, "max": 0.4},
      {"key": "vy", "label": "Vy (m/s)", "min": -0.4, "max": 0.4},
      {"key": "wz", "label": "Wz (rad/s)", "min": -2.0, "max": 2.0},
      {"key": "body_height", "label": "Body Height (m)", "min": -0.1, "max": 0.1}
    ]
  },
  "capabilities": {
    "special_motions": ["Backflip", "JumpYaw", "StraightHand", "Dance1", "Dance2"],
    "vision_pipeline": true,
    "auto_avoidance": true,
    "gripper": false,
    "arm": false,
    "led": false,
    "blaster": false
  },
  "dashboard_fields": [
    {"key": "hw_link", "label": "HW Link", "type": "enum", "source": "go1_state.hw_link"},
    {"key": "battery", "label": "Battery", "type": "percent", "source": "go1_state.battery"},
    {"key": "world_x", "label": "Odom X", "type": "float", "source": "go1_state.world_x"}
  ],
  "safety": {
    "deadman_timeout_sec": 0.15,
    "estop_hold_sec": 2.0
  },
  "docker_images": {
    "onboard_default": "go1-onboard:latest",
    "vision": "go1-vision-da2:latest"
  },
  "network": {
    "protocol": "unitree_sdk_or_udp_fallback",
    "ports": {"unity_rx": 15100, "state_bcast": 15101, "cmd_bcast": 15102}
  }
}
```

- `robot_type`은 기존 `driver_node_type`(`MT4_DRIVER`/`GO1_DRIVER`/`EP_DRIVER`/`TELLO_DRIVER`)과 1:1 매핑되도록 둬서, 통합 대시보드가 로봇을 선택하면 곧바로 해당 `BaseRobotDriver` 구현체를 찾을 수 있게 한다.
- 저장 위치는 기존 설정 로딩 패턴(§1의 `core/*_config.py` → `nodes/*_config/*.yaml` 오버라이드)과 구분되는 새 위치, 예: `nodes/robot_profiles/*.json`을 제안한다(`core/config.py`처럼 "자동 재생성 캐시 파일"과 혼동되지 않도록 별도 디렉터리).

### 4.3 기종 전용 기능의 조건부 노출 방안

- 통합 대시보드는 `capabilities` 딕셔너리를 순회하며 `true`이거나 비어있지 않은 항목에 대해서만 해당 패널(예: `special_motions`가 비어있지 않으면 "Special Motions" 버튼 그룹 렌더링)을 그린다.
- 렌더링 함수는 `if capabilities.get("special_motions"): render_special_motions_panel(profile)` 형태의 **얇은 조건문 1단계**만 허용하고, 그 안에서 로봇별 세부 분기(`if robot_type == "GO1": ...`)는 두지 않는다 — 세부 값(모드 이름, 버튼 라벨)은 전부 프로파일 안에서 리스트로 온다.
- MT4의 보정 체인(SAG/CALIB/TOOLTIP/BACKLASH)처럼 "노드 그래프에만 존재하고 대시보드에는 없는" 기능은 `capabilities`가 아니라 **노드 팔레트 쪽의 프로파일 필터링**(어떤 로봇이 선택됐을 때 어떤 노드 버튼을 활성화할지)로 별도 다뤄야 한다 — 이 부분은 3단계(그래프 바인딩) 설계와 맞물린다(§7).

---

## 5. 제어 프로토콜 JSON 스키마 초안

### 5.1 설계 원칙

- 최종 목표(§0)는 "PyGui는 제어 프로토콜(JSON)까지만 생성, SDK 호출/명령 번역은 온디바이스"다. 그러나 **이번 4단계 범위 안에서 기존 전송 경로(§1.6)를 걷어내지는 않는다** — 그렇게 하면 실제 로봇 제어가 즉시 끊어지는 회귀가 발생한다. 대신 3단계에서 "기존 경로는 그대로 둔 채, 같은 입력으로부터 별도로 프로토콜 JSON을 조립해 SubTask에 확정 기록하는" 비침습적 어댑터를 추가하는 것을 제안한다(§6 Stage 3, §9 리스크).
- 스키마는 로봇마다 다른 축(MT4=포즈, Go1/EP/Tello=속도)을 하나의 봉투(envelope)로 감싸되, `command.type`으로 종류를 구분하는 판별 유니온(discriminated union) 형태로 만든다.

### 5.2 스키마

```json
{
  "protocol_version": "1.0",
  "subtask_id": "st_101",
  "robot_id": "go1_01",
  "robot_type": "GO1",
  "issued_at": "2026-08-06T09:41:12.345Z",
  "source": "node_graph",
  "command": {
    "type": "velocity",
    "velocity": {"vx": 0.2, "vy": 0.0, "wz": 0.0},
    "body_height": 0.0
  }
}
```

`command.type`별 형태:

| type | 대상 예시 | payload |
|---|---|---|
| `velocity` | Go1/EP/Tello 드라이버 | `{vx, vy, wz, body_height?}` — 현재 `Go1RobotDriver.get_ui_schema()`의 `vx/vy/vyaw/body_height`(`nodes/robots/go1.py:1986`)를 그대로 감싼 형태 |
| `pose` | MT4 드라이버 | `{x, y, z, roll, gripper}` — 현재 `MT4RobotDriver.get_ui_schema()`(`nodes/robots/mt4.py:305`)와 1:1 |
| `action` | Go1 특수동작, EP LED/블래스터 등 | `{mode, value?, note?}` — 이미 존재하는 `_build_go1_post_action_json()`(`nodes/robots/go1.py:515`) 출력 형태를 그대로 승계 |
| `path` | Go1 경로 자율주행 | `{start_pose, points:[{index,x,z,yaw_deg,use_yaw}]}` — 이미 존재하는 `_build_go1_path_json()`(`nodes/robots/go1.py:472`) 출력 형태를 그대로 승계 |
| `estop` | 모든 로봇 공통 | `{}` (안전 경로는 페이로드 없이 최우선 처리) |

- `velocity`/`pose`/`action`/`path` 4종은 **이미 코드에 존재하는 형태를 재포장한 것**이지, 새로 발명한 것이 아니다. 특히 `action`/`path`는 `core/mission_utils.py` 기반 미션 파이프라인이 이미 만들어 쓰고 있는 형태를 그대로 승격시킨 것이라 리스크가 낮다.
- `robot_type`은 §4의 로봇 프로파일 `robot_type`과 동일 값을 쓴다.

### 5.3 Go1 Core Driver(Vx/Vy/Wz/Body H) 매핑 예시

현재:
```python
# UniversalRobotNode.execute() → Go1RobotDriver.execute_command(inputs, settings)
# inputs = {'vx': ..., 'vy': ..., 'vyaw': ..., 'body_height': ...}
# → go1_node_intent 전역 dict에 기록 (nodes/robots/go1.py:1997-2015)
```

3단계에서 추가할 어댑터(개념도, 아직 미구현):
```python
def build_velocity_command(subtask_id, robot_id, inputs):
    return {
        "protocol_version": "1.0",
        "subtask_id": subtask_id,
        "robot_id": robot_id,
        "robot_type": "GO1",
        "issued_at": now_iso(),
        "source": "node_graph",
        "command": {
            "type": "velocity",
            "velocity": {"vx": inputs.get("vx", 0.0), "vy": inputs.get("vy", 0.0), "wz": inputs.get("vyaw", 0.0)},
            "body_height": inputs.get("body_height", 0.0),
        },
    }
```
이 함수는 `Go1RobotDriver.execute_command()`가 받는 것과 **동일한 `inputs` dict**를 입력으로 받으므로, 기존 `execute_command` 호출부를 수정하지 않고 `UniversalRobotNode.execute()` 바깥에서 병행 호출하는 방식으로 끼워 넣을 수 있다(§6 Stage 3, §9).

---

## 6. 단계별 변경 지점

### Stage 1 — Task Tree UI 초안

**신규 파일만 추가, 기존 파일 변경은 탭 등록 한 줄 수준으로 최소화.**

| 파일 | 변경 |
|---|---|
| `core/task_tree/models.py` (신규) | `MissionRun`/`SubTask`/`SubtaskDraft` 데이터클래스, 더미 데이터 생성기 |
| `core/task_tree/decomposer.py` (신규) | `SubtaskDecomposer` ABC + `PointListDecomposer`(더미 구현). `NLCommandDecomposer`는 클래스 시그니처 + docstring만, 구현 없음 |
| `core/task_tree/store.py` (신규) | 더미 트리 저장/로드 (`Task_Trees/*.json`, §3.3 포맷) |
| `ui/task_tree_tab.py` (신규) | 세로 트리 렌더러(Main → SubTask 세로 배치), 재계획 버튼(더미로 새 MissionRun 생성) |
| `ui/dpg_manager.py` | `__init_ui__()`의 `dpg.tab_bar()` 블록에 `with dpg.tab(label="Task Tree"): ...` 한 블록 추가만. 기존 6탭·노드 팔레트·`node_editor` 순서/내용 불변 |

건드리지 않는 것: `core/engine.py`, `core/factory.py`, `nodes/**`(모든 로봇 서브시스템), `core/serializer.py`.

### Stage 2 — 로봇별 대시보드 탭 통합

| 파일 | 변경 |
|---|---|
| `nodes/robot_profiles/*.json` (신규) | MT4/Go1/EP/Tello 4종 프로파일(§4) |
| `core/robot_profile_loader.py` (신규) | 프로파일 로드 + `_deep_merge` 스타일 검증(기존 `core/*_config.py` 패턴 재사용) |
| `core/dashboard_adapter.py` (신규) | 기존 전역 상태(`mt4_dashboard`, `go1_state`, `ep_dashboard`/`ep_worker_states` 등)를 **읽기만** 하는 어댑터. 기존 로봇 서브시스템 파일은 import만 하고 수정하지 않음 |
| `ui/unified_dashboard_tab.py` (신규) | 로봇 선택기 + 프로파일 기반 조건부 렌더링(§4.3) |
| `ui/dpg_manager.py` | 새 탭 추가. 기존 MT4/Go1/EP/Tello 4탭은 §10-Q2의 사용자 결정에 따라 유지 또는 제거(제거 시 별도 커밋으로 분리해 롤백 가능하게) |

건드리지 않는 것(제거 결정 전까지): `nodes/robots/*.py` 전부, `core/engine.py`, `core/ep_manager.py`.

### Stage 3 — Task Tree와 대시보드 연동

| 파일 | 변경 |
|---|---|
| `core/task_tree/context.py` (신규) | "현재 활성 SubTask" 전역 컨텍스트, 전환 시 그래프 저장/로드 트리거 |
| `core/control_protocol.py` (신규) | §5 스키마 dataclass + `build_velocity_command`류 어댑터 함수(로봇별 4종) |
| `ui/task_tree_tab.py` | SubTask 노드 클릭 콜백 → 컨텍스트 전환 |
| `ui/unified_dashboard_tab.py` | 활성 SubTask의 `assigned_robot_id`와 로봇 선택기 동기화 |
| `ui/dpg_manager.py` | 컨텍스트 전환 이벤트 구독 → `node_editor` 그래프 스왑(기존 `serializer.save_graph`/`load_graph` 재사용, §7 Option A) |
| `core/engine.py` | **유일하게 실행 엔진 자체를 건드릴 가능성이 있는 지점.** `execute_graph_once()` 완료/정지 시점을 관찰할 수 있는 최소 훅(콜백 리스트 또는 옵저버 1개) 추가 — 기존 로직 순서·타이밍은 변경하지 않음, 순수 추가(append-only) |

### Stage 4 — Fleet Dashboard 연동(인터페이스 수준만)

| 산출물 | 내용 |
|---|---|
| `docs/fleet-dashboard-interface.md` (신규, 코드 아님) | 무엇을 주고받는지: SubTask 상태 upsert, 로봇 프로파일 조회, 제어 프로토콜 JSON 송수신 메시지 형태 초안. 실제 REST/WS 구현은 3단계 산출물을 보고 재설계 |

---

## 7. 노드 그래프를 Sub Task 컨텍스트에 바인딩하는 방법

### Option A — 전역 캔버스 재사용 (SubTask 전환 시 그래프 파일 스왑)

- 지금처럼 `core/engine.py`의 `node_registry`/`link_registry`/`is_running`/`run_generation`을 전역 싱글턴으로 유지하고, `dpg.node_editor(tag="node_editor")`도 하나만 유지한다.
- SubTask 클릭 시: 현재 그래프를 `serializer.save_graph()`로 그 SubTask 전용 파일에 저장 → `clear_editor()` → 새 SubTask에 연결된 그래프 파일을 `serializer.load_graph()`로 로드.
- **장점**: 기존 `core/engine.py`/`core/serializer.py`/`NodeFactory`를 거의 그대로 재사용. 구현 범위가 작고 회귀 위험이 낮음. DPG의 태그 기반 위젯 시스템과 충돌 없음(에디터 인스턴스가 하나뿐이므로 tag 충돌 우려 없음).
- **단점**: 전환마다 clear+load 비용(현재도 그래프 로드 시 겪는 비용과 동일 수준), 두 SubTask를 동시에 열어 비교하거나 **동시 실행은 불가**. 실행 중(`is_running=True`)에 SubTask를 전환하면 실행 중이던 그래프가 강제 중단되므로, 전환 가드(확인 다이얼로그 또는 자동 정지) 필요.

### Option B — SubTask마다 별도 그래프 인스턴스

- `core/engine.py`의 전역 변수/함수를 `GraphInstance` 클래스로 묶어 SubTask마다 독립된 `node_registry`/`link_registry`/실행 상태를 갖게 한다.
- **장점**: 여러 SubTask(여러 로봇)를 동시에 열어두거나 병렬 실행 가능 — 다중 로봇 동시 미션에 유리. 전환 시에도 이전 편집 상태가 메모리에 보존됨.
- **단점**: `execute_graph_once()`를 비롯해 지금 모듈 전역으로 짜인 실행 엔진 전체를 인스턴스화하는 대규모 리팩터가 필요(300여 곳에서 참조되는 `fetch_input_data`, `write_log`, `generate_uuid` 등도 인스턴스 컨텍스트가 필요해짐). DPG는 위젯을 문자열 `tag`로 식별하므로 여러 `node_editor`를 동시에 유지하려면 SubTask별 tag 네임스페이스 설계가 추가로 필요. 리스크가 크고 "기존 코드를 최대한 건드리지 않는다"는 이번 리모델링의 전제와 충돌.

### 추천: **Option A**

- 이유 1: §1.4에서 확인했듯 현재도 캔버스는 하나뿐이고 `RUN SCRIPT`는 그래프 전체 단위 실행이라, 애초에 "여러 SubTask 동시 실행"이 현재 구조로는 지원되지 않는다 — Option B의 이점(병렬 실행)을 살리려면 실행 엔진 리팩터가 선행돼야 하는데, 이는 이번 4단계 범위를 넘어선다.
- 이유 2: 최종 방향이 "SDK 호출은 온디바이스로 이관"이라는 점을 고려하면, 장기적으로 PyGui 쪽 그래프는 "실행"이 아니라 "설계/프리뷰" 역할로 축소될 가능성이 높다 — 그 경우 여러 인스턴스를 유지할 필요성 자체가 낮아진다.
- 이유 3: `core/serializer.py`가 이미 저장/로드 인프라를 갖추고 있어 Option A는 사실상 "그래프 파일을 SubTask에 연결"하는 매핑 계층만 추가하면 된다.
- 다중 로봇이 한 SubTask 안에서 동시에 협업해야 하는 시나리오가 실제로 필요해지면(§10-Q7), 그때 Option B로의 전환을 재검토한다.

---

## 8. 단계별 완료 판정 기준

### Stage 1
- [ ] 새 "Task Tree" 탭에서 더미 Main(MissionRun) + SubTask가 세로로 렌더링됨.
- [ ] SubTask 노드에 담당 로봇 ID / 필요 Docker 이미지 / 상태(완료·진행·대기) / 선택된 제어 방식이 표시됨.
- [ ] 더미 "재계획" 액션 트리거 시, 새 MissionRun(새 뿌리)이 해당 SubTask 아래에 생기고 기존 MissionRun은 히스토리로 남는 것을 화면에서 확인 가능.
- [ ] `PointListDecomposer` 더미와 `NLCommandDecomposer` 인터페이스 스텁이 존재(후자는 미구현이어도 무방).
- [ ] **회귀 없음 확인**: 기존 5개 대시보드 탭 + 노드 팔레트 + `node_editor` 캔버스가 기존과 동일하게 동작. 기존 `Node_Files/*.json` 저장 그래프를 로드해 `RUN SCRIPT`가 정상 동작.

### Stage 2
- [ ] 통합 대시보드에서 로봇 선택기로 MT4/Go1/EP(+Tello)를 전환하면, 같은 레이아웃에 해당 로봇 프로파일 기반 필드가 채워짐.
- [ ] 프로파일에 없는 기종 전용 기능(예: EP 선택 시 Special Motions)이 자동으로 비노출됨.
- [ ] 레거시 3~4탭을 병존시키기로 했다면 그 탭들도 기존과 동일하게 동작(회귀 없음). 제거하기로 했다면 제거는 별도 커밋으로 분리되어 있어 되돌리기 가능.

### Stage 3
- [ ] Task Tree에서 SubTask 노드 클릭 → 통합 대시보드 + 노드 그래프 캔버스가 해당 SubTask 컨텍스트로 전환됨(그래프 파일 스왑 확인).
- [ ] 그 컨텍스트에서 그래프를 구성/실행하면 SubTask에 §5 형태의 제어 프로토콜 JSON이 확정·기록됨.
- [ ] 그래프 실행 상태(진행/완료)가 Task Tree의 SubTask 상태 필드에 반영됨.
- [ ] 재계획 트리거 시 실제로 새 MissionRun이 생성되고 활성 컨텍스트가 그리로 전환됨.
- [ ] **회귀 없음 확인**: `core/engine.py`에 추가한 훅이 기존 실행 타이밍(20ms 주기, Pre-exec 화이트리스트, BFS 순서)에 영향을 주지 않음.

### Stage 4 (인터페이스 수준)
- [ ] `docs/fleet-dashboard-interface.md`에 정의된 메시지 스키마로 Stage 3 산출물(SubTask 상태, 제어 프로토콜 JSON)이 손실 없이 매핑됨을 문서상으로 검증.
- [ ] 실제 네트워크 연동 코드는 포함하지 않음 — 있다면 범위 초과.

---

## 9. 리스크 / 회귀 위험

1. **입력 None=무시 규약의 재발 위험**: `UniversalRobotNode`는 과거 "GO1_DRIVER가 매 프레임 속도를 0으로 덮어쓰는 버그"를 `None=무시`로 고친 이력이 있다(`nodes/robots/mt4.py:123` 부근, ARCHITECTURE.md §4.2). 통합 대시보드에서 로봇을 전환할 때 이전 로봇의 잔여 입력/상태가 새로 선택된 로봇에 새어 들어가지 않도록, `dashboard_adapter`가 로봇 전환 시 표시 상태를 명확히 격리해야 한다.
2. **폴링 주기/조건 불일치**: EP는 워커 프로세스 상태를 `timeout=0.2s`로 폴링하고(§1.6), MT4/Go1은 같은 프로세스 내 전역 dict를 즉시 읽는다. 통합 루프에 EP를 끼워 넣을 때 이 타임아웃이 다른 로봇의 표시 프레임까지 지연시키지 않는지 확인 필요(현재 `ep_worker_states` 캐시로 이미 완화되어 있는지 Stage 2 구현 시 재확인).
3. **안전 크리티컬 로직이 조건부 UI 뒤로 숨는 위험**: E-STOP, 데드맨 타임아웃, 속도 클램프(§9.10, ARCHITECTURE.md)는 로봇별로 하드코딩돼 있다. 프로파일 기반 조건부 렌더링(§4.3)을 적용할 때 이 로직들을 "선택적 기능"처럼 다루면 안 되며, 항상 적용되는 공통 계층으로 명시적으로 분리해야 한다 — 이번 계획서 §2.4에서 "안전 로직은 온디바이스 + 트리거는 관리자 UI 잔류"로 분류한 이유가 여기 있다.
4. **`go1_sp/` 레거시 변형과 `select_go1_module()` 동적 로딩 경로**: 이번 리모델링과 무관하지만, 실수로 `nodes/robots/` 스캔 범위나 `core/config.py` 자동 재생성 로직을 건드리면 기존 Go1 모듈 선택 메커니즘이 깨진다. Stage 1~3 어느 파일도 이 경로를 수정하지 않도록 명시적으로 배제.
5. **레거시 탭 즉시 제거 시 참조 누락 위험**: 저장된 그래프 파일이나 README가 구탭 이름/구조를 전제하고 있을 수 있다 — 즉시 제거보다 병존 기간을 두는 편이 회귀 확인에 안전하다(§10-Q2에서 사용자 결정 요청).
6. **`core/engine.py` 훅 추가의 파급力**: Stage 3에서 유일하게 실행 엔진에 손을 대는 지점이다. Pre-exec 화이트리스트나 BFS 순서를 조금이라도 바꾸면 `LOGIC_LOOP`/미션 수신 노드의 "매 틱 폴링" 특별 취급이 깨질 수 있다 — 반드시 순수 추가(append-only, 기존 분기 미변경)로 제한.
7. **EP 워커 아키텍처와 "SDK는 온디바이스로" 방향의 관계 정리 필요**: EP는 이미 프로세스 경계로 SDK를 격리했지만, 그 프로세스는 여전히 관리자 PC(GUI와 같은 머신) 위에서 돈다 — "온디바이스"(로봇에 물린 컴퓨트)로의 실제 이관과는 다른 개념이다. 이번 4단계에서 이 둘을 혼동하지 않도록 문서(§1.6, §2.4)에서 구분해 뒀다.

---

## 10. 열린 질문

사용자가 미리 알려준 4가지를 포함해, 계획 검토 시 결정이 필요한 항목을 정리한다. **가정으로 박아 넣지 않고 여기 남긴다.**

1. **(사용자 지정) UI/로직 분리 수준** — 4단계 fleet dashboard가 웹 기반이면 Dear PyGui는 이식 불가. 의견: `core/task_tree/*`, `core/control_protocol.py`, `core/robot_profiles/*`는 처음부터 `dearpygui`를 import하지 않는 순수 파이썬 계층으로 두고, SubTask 상태/제어 프로토콜은 항상 JSON 직렬화 가능한 dict/dataclass로만 유지하며, 그래프 실행 상태 전달도 `ui/*.py`가 `core/engine.py`의 훅을 구독하는 방향(§6 Stage 3)으로 제한하면, 4단계에서 이 core 계층을 REST/WS API로 감싸기만 해도 재사용 가능할 것으로 본다. 다만 "fleet dashboard에서도 실시간 다중 로봇 그래프 편집을 지원할지"에 따라 필요한 분리 수준이 달라질 수 있어 — **fleet dashboard가 조회/모니터링 중심인지, 편집까지 지원해야 하는지** 확인이 필요하다.
2. **(사용자 지정) 레거시 3탭 즉시 제거 vs 병존** — Stage 2에서 결정 필요(§9-5 참고). 병존을 권장하되 최종 결정은 사용자 몫.
3. **(사용자 지정) 재계획 시 담당 로봇 재배정 허용 여부** — §3.2의 `assigned_robot_id`를 재계획된 새 SubTask에서 자유롭게 바꿀 수 있게 할지, 아니면 원칙적으로 동일 로봇을 유지하고 예외적 사유가 있을 때만 재배정하게 할지.
4. **(사용자 지정) Docker 이미지 prefetch 시점** — 미션 시작 시 일괄 prefetch vs SubTask 진입 시마다 교체. 이는 §3.2 `required_docker_image`를 온디바이스 에이전트가 언제 소비하느냐의 문제라 이번 PyGui 쪽 설계에는 필드 존재 여부만 영향을 주지만, 4단계 인터페이스 문서(§6 Stage 4 산출물)에 어느 쪽이든 반영돼야 한다.
5. **재계획 히스토리 탐색 UX** — MissionRun이 여러 세대로 쌓일 때 히스토리를 어떻게 보여줄지(타임라인, 접기/펼치기 등) 구체적 요구가 없다. Stage 1 더미 구현에서 최소한의 형태(예: 접힌 리스트)로 시작해도 괜찮은지, 아니면 이번에 UX까지 정해야 하는지.
6. **자연어 분해기의 실행 모델** — `NLCommandDecomposer`가 최종적으로 동기 함수로 충분한지, 아니면 LLM 스트리밍/비동기 신뢰도 재조정을 염두에 두고 인터페이스를 비동기(`async def decompose` 또는 콜백 기반)로 미리 설계해야 하는지.
7. **SubTask 하나에 로봇 여러 대가 동시에 관여하는 시나리오 지원 여부** — §7에서 Option A(전역 캔버스 재사용, 사실상 SubTask=로봇 1대 실행 단위)를 추천했는데, 이는 "SubTask당 로봇 1대"를 전제한다. Go1이 이동하며 EP가 촬영하는 등 한 SubTask 안에 여러 로봇이 동시에 관여해야 한다면 데이터 모델(§3.2 `assigned_robot_id`를 단일 값에서 배열로)과 §7의 추천이 함께 바뀌어야 한다.
