# PyGui Visual Scripting — 프로그램 작동 과정 상세 문서

이 문서는 `README.md`(사용법 중심)를 보완해, **코드 레벨에서 실제로 무슨 일이 일어나는지**를 프로세스 시작부터 로봇 하드웨어 명령 전송까지 추적한 기술 문서입니다. 모든 파일 경로는 프로젝트 루트(`c:\Users\user\Desktop\khw\PyGui-Visual-Scripting`) 기준입니다.

---

## 목차

1. [전체 그림](#1-전체-그림)
2. [프로세스 시작 흐름 (main.py)](#2-프로세스-시작-흐름-mainpy)
3. [노드 실행 엔진 (core/engine.py)](#3-노드-실행-엔진-coreenginepy)
4. [노드 시스템의 기반 (nodes/base.py, core/factory.py)](#4-노드-시스템의-기반)
5. [UI 계층 (ui/dpg_manager.py)](#5-ui-계층-uidpg_managerpy)
6. [그래프 저장/로드 (core/serializer.py)](#6-그래프-저장로드-coreserializerpy)
7. [공통 노드 (nodes/common.py)](#7-공통-노드-nodescommonpy)
8. [MT4 로봇암 서브시스템](#8-mt4-로봇암-서브시스템)
9. [Unitree Go1 서브시스템](#9-unitree-go1-서브시스템)
10. [RoboMaster EP 서브시스템 (멀티프로세스)](#10-robomaster-ep-서브시스템-멀티프로세스)
11. [DJI Tello 서브시스템 (README 미기재 부가 기능)](#11-dji-tello-서브시스템)
12. [설정(config) 시스템](#12-설정config-시스템)
13. [미션(자율 임무) 아키텍처 공통 패턴](#13-미션자율-임무-아키텍처-공통-패턴)
14. [프로세스/스레드 지도 총정리](#14-프로세스스레드-지도-총정리)
15. [알려진 특이사항 · 레거시 코드 노트](#15-알려진-특이사항--레거시-코드-노트)

---

## 1. 전체 그림

이 프로그램은 **DearPyGui(DPG) 기반 노드 에디터** 위에서 로봇 제어 그래프를 그리고, 그 그래프를 초당 약 50회(20ms) 주기로 재실행하는 구조입니다. 크게 3개 레이어로 분리되어 있습니다.

```
main.py                     ← 진입점. Go1 모듈 선택, GUI 기동
core/                       ← 로봇 종류에 무관한 "엔진" (노드 실행기, 팩토리, 직렬화, 설정 로더)
nodes/                      ← 노드 구현체 (공통 노드 + 로봇별 드라이버/액션/비전 노드)
  ├─ base.py                ← BaseNode / BaseRobotDriver 추상 클래스
  ├─ common.py               ← START/IF/LOOP/CONSTANT/PRINT/LOGGER
  └─ robots/
      ├─ mt4.py              ← MT4 로봇암 (시리얼)
      ├─ go1.py              ← Unitree Go1 (SDK/UDP, 비전 파이프라인 포함, 5000줄+)
      ├─ ep01.py             ← RoboMaster EP (워커 프로세스 IPC)
      ├─ ep01_worker.py      ← EP SDK를 실제로 로드하는 별도 서브프로세스
      └─ tello.py            ← DJI Tello 드론 (README 미기재)
ui/dpg_manager.py           ← DPG 위젯 렌더링, 대시보드, 메인 렌더 루프
```

핵심 개념은 **"Flow 핀"과 "Data 핀"의 분리**입니다.

- **Flow 핀**: 실행 순서를 정의(파란 실을 따라가듯 노드에서 노드로 실행이 전파됨). `START` 노드에서 시작.
- **Data 핀**: 값 전달(그래프의 각 프레임마다 소스 노드의 `output_data`를 그대로 읽어감, 실행 전파와 무관).

로봇 하드웨어와의 실제 통신은 노드의 `execute()` 안에서 직접 이루어지지 않는 경우가 많습니다. 대부분의 로봇 드라이버 노드는 **전역 딕셔너리(`go1_node_intent`, `ep_node_intent`, `mt4_target_goal` 등)에 "의도(intent)"만 기록**하고, 실제 시리얼/UDP/SDK 송신은 **별도의 백그라운드 스레드(또는 별도 프로세스)** 가 자신만의 주기로 수행합니다. 즉 "그래프 실행 주기(20ms)"와 "하드웨어 통신 주기"가 분리되어 있습니다.

---

## 2. 프로세스 시작 흐름 (main.py)

`main.py`는 다음 순서로 동작합니다.

1. `sys.path`에 프로젝트 루트를 추가(서브모듈 import를 위해).
2. `select_go1_module()` 호출: `nodes/robots/go1*.py` 패턴으로 파일을 스캔합니다.
   - 파일이 1개(현재는 `go1.py` 하나)면 자동으로 선택하고, **`core/config.py`를 매번 덮어써서** `GO1_MODULE_NAME = 'go1'`을 기록합니다.
   - 여러 개면 터미널에서 번호 입력을 받습니다.
   - ⚠️ `core/config.py`는 2줄짜리 파일이지만 **사람이 직접 편집하는 설정 파일이 아니라, 실행할 때마다 자동 재생성되는 캐시성 파일**입니다.
3. `nodes.robots.mt4`에서 `init_mt4_serial`, `auto_reconnect_mt4_thread`, `mt4_background_logger_thread`를 import(단, 실제 호출은 GUI의 "Connect" 버튼이 트리거 — 프로세스 시작 시 자동 연결되지 않음).
4. `core.ep_manager`만 import하고 **`nodes.robots.ep01`은 여기서 import하지 않습니다.** 주석에 명시되어 있듯, RoboMaster SDK/cv2 같은 네이티브 라이브러리가 GUI 프로세스를 크래시시킬 위험이 있기 때문에, EP 제어는 완전히 분리된 서브프로세스(워커)에서만 이루어지도록 설계되어 있습니다(§10 참조).
5. `ui.dpg_manager.start_gui()` 호출 → 이후 프로그램의 나머지 생애주기는 전부 DPG 렌더 루프 안에서 진행됩니다.

---

## 3. 노드 실행 엔진 (core/engine.py)

### 3.1 전역 레지스트리

- `node_registry: dict[str, BaseNode]` — 그래프에 존재하는 모든 노드 인스턴스.
- `link_registry: dict[str, dict]` — 모든 데이터/플로우 링크. 각 항목은 `{'source': 출력핀id, 'target': 입력핀id, 'src_node_id':.., 'dst_node_id':..}`.
- `is_running: bool` — "RUN SCRIPT" 토글 상태.
- `run_generation: int` — RUN 버튼을 누를 때마다 증가하는 세대 번호. Go1/EP01 미션 수신 노드가 "그래프가 재시작됐다"를 감지해 중복 실행/오래된 시퀀스를 리셋하는 데 사용됩니다.
- `SAVE_DIR = "Node_Files"` — 그래프 저장 폴더(README에는 `Node_File_MT4`로 적혀 있으나 실제 코드 상수는 `Node_Files`입니다).

### 3.2 `execute_graph_once()` — 그래프 1틱 실행

이 함수가 프로그램의 심장부입니다. 매 실행마다 다음 단계를 거칩니다.

**1단계 — Pre-exec (Flow 그래프와 무관하게 항상 실행)**

`node_registry`의 모든 노드를 순회하며, 타입별로 특별 취급합니다.

- `LOGIC_LOOP`: `is_active`(현재 반복 진행 중)일 때만 매 틱 폴링(`execute()`) — Flow로 트리거되기 전까지는 건드리지 않음.
- `GO1_MISSION_RECV` / `EP01_MISSION_RECV`: 미션 서버 폴링은 그래프의 Flow 연결 여부와 무관하게 **항상 매 틱 실행**되어야 하므로(새 미션 도착 시 결과를 흘려보내야 함), `LOGIC_LOOP`와 동일하게 특별 취급됩니다.
- 그 외 아래 타입 목록은 **결과를 큐에 넣지 않고 그냥 실행만** 됩니다(주로 "센서/입력 갱신" 성격의 노드로, 매 프레임 상태를 최신화해두면 이후 Flow 체인에서 데이터 핀으로 읽어갈 수 있음):
  `COND_KEY, MT4_DRIVER, GO1_DRIVER, EP_DRIVER, TELLO_DRIVER, VIDEO_SRC, VIS_FISHEYE, VIS_DEPTH_DA2, VIS_ARUCO, VIS_FLASK, MT4_UNITY, GO1_UNITY, GO1_UNITY_KEYBOARD, GO1_UNITY_AUTO, GO1_SERVER_JSON_RECV, EP_SERVER_JSON_RECV, UDP_RECV, LOGGER, CONSTANT, MT4_SAG, MT4_CALIB, MT4_TOOLTIP, MT4_BACKLASH, MT4_KEYBOARD, GO1_KEYBOARD, EP_KEYBOARD, TELLO_KEYBOARD, TELLO_ACTION, EP_CAM_SRC, EP_CAM_STREAM`

이 목록에 없는 노드(예: `LOGIC_IF`, `PRINT`, `MT4_ACTION`, `GO1_ACTION` 등)는 Pre-exec 단계에서 전혀 건드리지 않고, **오직 Flow 체인을 통해 도달했을 때만** 실행됩니다.

**2단계 — Flow 체인 실행**

- `START` 타입 노드를 하나 찾아 `execute()`(항상 자신의 Flow 출력 핀 id를 반환)하고, 그 출력에 연결된 다음 노드들을 큐에 넣습니다.
- 1단계에서 폴링된 `LOGIC_LOOP`/미션 수신 노드가 Flow 펄스를 반환했다면 그 타깃들도 큐에 추가합니다(즉 START가 없어도 LOGIC_LOOP나 미션 노드 단독으로 그래프를 굴릴 수 있음).
- 큐를 BFS(선입선출) 방식으로 소비: 노드를 `execute()`하고, 반환값에서 Flow 출력 핀 id를 추출(`_parse_flow_out` — int/str이면 그대로, dict면 값이 `PortType.FLOW`인 키를 찾음)해 그 핀에 연결된 다음 노드들을 큐에 넣습니다.
- 무한 루프 방지를 위해 `MAX_STEPS = 300`으로 한 틱당 실행 노드 수를 제한합니다.
- 개별 노드에서 예외가 발생해도 `try/except`로 격리되어 로그만 남기고 나머지 그래프 실행은 계속됩니다.

### 3.3 실행 주기를 결정하는 곳

`execute_graph_once()` 자체는 주기를 갖지 않는 단발 함수입니다. 이를 **얼마나 자주 호출할지는 `ui/dpg_manager.py`의 렌더 루프**가 결정합니다(§5.1).

---

## 4. 노드 시스템의 기반

### 4.1 `nodes/base.py`

- `BaseNode(ABC)`: 모든 노드의 부모 클래스. `node_id`, `label`, `type_str`, `inputs`/`outputs`(핀 id → `PortType`), `output_data`(핀 id → 값), `state`(설정/UI 값 저장소)를 가집니다. `execute()`는 하위 클래스가 구현해야 하는 추상 메서드.
  - `fetch_input_data(input_attr_id)`: `link_registry`에서 이 입력 핀으로 들어오는 링크를 찾아, 소스 노드의 `output_data`를 읽어옵니다. 링크가 없으면 `None`.
  - `get_settings()`/`load_settings()`: 저장/로드 시 `state` 딕셔너리를 그대로 직렬화/역직렬화.
- `BaseRobotDriver(ABC)`: `get_ui_schema()`, `get_settings_schema()`, `execute_command(inputs, settings)` 3개의 추상 메서드만 정의합니다. 이 인터페이스를 구현하는 것만으로 새 로봇을 노드 그래프에 통합할 수 있는 **다형성 기반 확장점**입니다.

### 4.2 `UniversalRobotNode` (실제 정의 위치: `nodes/robots/mt4.py`)

이름과 달리 MT4 전용이 아니라 **MT4/Go1/EP/Tello 4종 로봇 드라이버가 모두 공유하는 범용 노드 셸**입니다.

- 생성자에서 `driver.get_ui_schema()`를 순회하며 `(key, label, default)` 항목마다 데이터 입력 핀을 동적으로 생성(`self.in_pins[key] = 핀id`), `driver.get_settings_schema()`도 동일하게 `self.setting_pins`에 저장.
- `execute()`: 각 in_pin에 연결된 값을 `fetch_input_data`로 읽어(연결이 없으면 `None`을 유지 — 과거엔 기본값으로 채워서 GO1_DRIVER가 매 프레임 속도를 0으로 덮어쓰는 버그가 있었기 때문에 지금은 `None=무시`로 처리), setting_pin은 연결이 없으면 `state`의 기본값으로 채운 뒤 `driver.execute_command(inputs, settings)`를 호출합니다.
- 반환된 `new_state`를 `self.state`에 병합(UI 표시/그래프 저장용).
- `core/factory.py`가 `MT4_DRIVER`/`GO1_DRIVER`/`EP_DRIVER`/`TELLO_DRIVER` 노드 타입을 각각 `UniversalRobotNode(node_id, XxxRobotDriver(), ...)`로 생성합니다. 즉 **새 로봇 추가 = 새 `BaseRobotDriver` 구현 클래스 작성**만으로 UI 핀 생성과 실행 경로를 전부 재사용할 수 있습니다.

### 4.3 `core/factory.py` — `NodeFactory`

- `create_node(node_type, node_id=None)`가 문자열 타입명을 실제 클래스 인스턴스로 매핑하는 거대한 if/elif 체인입니다.
- Go1 노드 클래스들은 `core.config.GO1_MODULE_NAME`을 기준으로 `importlib.import_module(f'nodes.robots.{GO1_MODULE_NAME}')`로 **동적 로딩**됩니다(위 §2에서 언급한 모듈 변형 선택 기능과 연결). 로드 실패 시 `HAS_GO1=False`가 되어 Go1 관련 노드 타입은 조용히 무시됩니다.
- Tello도 동일하게 `try/except` optional import(`HAS_TELLO`).
- EP는 다른 방식입니다 — 모듈 최상단에서 import하지 않고, `node_type.startswith("EP_")` 또는 `"EP01_"`일 때 **그 시점에** `importlib.import_module('nodes.robots.ep01')`을 지연 로딩합니다. 즉 그래프에 EP 노드를 하나도 추가하지 않으면 `robomaster`/`cv2` import 자체가 지연되어 크래시 위험이 최소화됩니다.
- 생성된 노드는 `node_registry[node_id] = node`로 즉시 등록됩니다.

---

## 5. UI 계층 (ui/dpg_manager.py)

`ui/dpg_manager.py`(2397줄)는 노드 그래프를 그리고, 로봇 상태 대시보드를 표시하고, 실제 렌더 루프 안에서 엔진을 구동하는 코드입니다.

### 5.1 `start_gui()` — 메인 루프

- DPG context/viewport 생성(`create_context`, `create_viewport(title=..., width=1280, height=800)`), 전체 UI 트리 구성(`__init_ui__()`), `setup_dearpygui()`, `show_viewport()`.
- **메인 루프는 별도 스레드가 아니라 동기 렌더 루프**입니다: `while dpg.is_dearpygui_running(): ... dpg.render_dearpygui_frame()`. 매 반복(=매 프레임)마다:
  - `LOGIC_RATE = 0.02`(20ms, ≈50Hz)로 스로틀링해 `is_running`이 True이고 마지막 실행 이후 20ms가 지났을 때만 `NodeUIRenderer.sync_ui_to_state()` → `core.engine.execute_graph_once()`를 순서대로 호출합니다. 즉 **그래프 실행은 렌더 프레임 중 조건부로만 발생**하고, 화면 렌더링 자체(`render_dearpygui_frame()`)는 매번 무조건 수행됩니다.
  - EP 워커 목록 갱신, Performance 탭 FPS 샘플링(0.2초 간격), 각 로봇 대시보드 텍스트 갱신, MT4 Unity 피드백 UDP 송신(0.05초 간격) 등도 매 프레임 처리.
- "RUN SCRIPT" 버튼(`toggle_exec` 콜백)이 `engine_module.is_running`을 반전시키며, 정지 시 카메라 큐/저장 노드 카운터/EP 정지 의도 등 대량의 정리 로직이 함께 실행됩니다.
- 루프 종료 시 `ep_manager.stop_all_workers()`로 모든 EP 워커 프로세스를 정리하고 `destroy_context()`.

### 5.2 노드 추가/링크 관리

- 노드 팔레트(Core/MT4/Go1&Vision/Tello/EP01 섹션별 버튼)의 `add_node_cb`가 `NodeFactory.create_node(type_str)` → `NodeUIRenderer.render(node)` 순서로 노드를 만들고 그립니다.
- `dpg.node_editor(tag="node_editor", callback=link_cb, delink_callback=del_link_cb)`가 사용자의 드래그 연결을 자동 감지합니다.
  - `link_cb`: 두 포트 중 어느 쪽이 output인지 판별해 `dpg.add_node_link`로 시각적 링크 생성 + `link_registry`에 엔진용 메타데이터 등록.
  - `del_link_cb`: `link_registry.pop` + `dpg.delete_item`.
  - `add_dpg_link(...)`: 코드(주로 그래프 로더)가 프로그래밍적으로 링크를 재생성할 때 쓰는 안전 래퍼(태그 존재 여부를 먼저 확인).
- `delete_selection`(Delete 키 글로벌 핸들러): 현재 선택된 노드/링크를 양쪽 레지스트리와 DPG에서 함께 삭제.

### 5.3 `NodeUIRenderer` — 노드별 위젯 생성/동기화

- 약 40개의 `_render_XXX` 전용 함수로 노드 타입별 UI를 **하드코딩**해서 그립니다(제네릭 스키마 자동 생성이 아님). 유일하게 제네릭 경로를 쓰는 것은 `_render_universal`로, `MT4_DRIVER`/`GO1_DRIVER`/`EP_DRIVER`/`TELLO_DRIVER` 4종의 드라이버 노드만 `driver.get_ui_schema()`/`get_settings_schema()`를 실제로 읽어 위젯을 반복 생성합니다.
- `sync_ui_to_state()`(매 로직 틱마다 호출): 텍스트 입력 포커스 여부를 판정해 `input_manager.set_focused(...)`에 반영하고, 각 노드 타입에 맞게 DPG 위젯 값 → `node.state`로 반영합니다. 로봇 조종용 키보드 노드들(`MT4_KEYBOARD`/`GO1_KEYBOARD`/`EP_KEYBOARD`/`TELLO_KEYBOARD`)은 여기서 **직접 `dpg.is_key_down(...)`를 폴링**해 `node.state['W']` 등에 기록합니다(키 이벤트 콜백 방식이 아니라 매 틱 폴링 방식).
- `sync_state_to_ui(node)`: 그래프 로드 직후 `node.state` → 위젯 값으로 역방향 반영.

### 5.4 대시보드 6탭

MT4 / Go1 / EP / Tello / Files & System / Performance 탭으로 구성되며, 전부 매 프레임 폴링 방식으로 `dpg.set_value`를 갱신합니다(이벤트 기반 아님).

- **MT4**: HW 상태(Online/Simulation/Offline), Latency, 좌표(X/Y/Z/Gripper/Roll), USB/Raspi 연결 버튼, 경로 Record & Play.
- **Go1**: 연결 패널(IP 입력/AP모드/mDNS Discover 버튼 — 백그라운드 스레드로 `resolve_go1_ip()` 실행), 상태·오도메트리·명령 속도, **Network Info**(호스트 IP, Go1/Unity 타깃 IP), 특수동작 버튼, Emergency Stop.
- **EP**: Worker 선택 리스트(New/Refresh → `ep_manager.spawn_worker`/`list_workers`), STA 로봇 스캔/연결, Odometry/Commands. 메인 루프가 매 프레임 `ep_manager.list_workers()`를 순회해 `get_state(worker_id, timeout=0.2)`로 각 워커 상태를 캐시(`ep_worker_states`)하고 현재 선택된 워커만 화면에 표시.
- **Files & System**: File Manager(저장/로드) + **Network Info**(Linux `ip -o -4 addr show` 명령을 서브프로세스로 2초마다 실행해 파싱 — Windows 등 비-Linux 환경에서는 예외를 조용히 무시하고 갱신되지 않음).
- **Performance**: `dpg.plot`으로 FPS 실시간 라인차트.

### 5.5 카메라 프레임 표시 방식

`ui/dpg_manager.py`는 **DPG 텍스처/이미지 위젯(`add_dynamic_texture`, `add_image` 등)을 전혀 사용하지 않습니다.** 비전 노드들(`VIDEO_SRC`, `VIS_FISHEYE`, `VIS_DEPTH_DA2`, `VIS_ARUCO`, `EP_CAM_SRC` 등)은 프레임을 그래프의 데이터 핀으로만 전달하고, 이 UI 파일에서는 파라미터 입력 위젯만 그립니다. 실제 영상 확인은 `VIS_FLASK`/`EP_CAM_STREAM` 노드가 여는 **Flask MJPEG 웹 서버를 브라우저로 접속**해서 봐야 합니다(DPG 창 안에는 스트림 상태 텍스트만 표시).

### 5.6 이 파일이 직접 띄우는 백그라운드 스레드

1. `network_monitor_thread()` — 2초 간격으로 `ip -o -4 addr show` 실행, `sys_net_str` 전역 갱신(Linux 전용).
2. Go1 "Discover IP" 버튼의 1회성 워커 스레드 — `go1_module.resolve_go1_ip()`(mDNS 검색)를 UI를 막지 않고 실행.

그 외 로봇 통신 스레드는 각 `nodes/robots/*.py`에 있습니다.

---

## 6. 그래프 저장/로드 (core/serializer.py)

- **저장(`save_graph`)**: 저장 전 `NodeUIRenderer.sync_ui_to_state()`를 호출해 현재 UI 값을 `state`에 강제 반영(실행 중이 아니어도 저장 정합성 보장). `Node_Files/<파일명>.json`에 `{"nodes":[...], "links":[...]}` 구조로 기록.
  - 노드: `type`, `id`, `pos`(DPG 위치), `settings`(`node.get_settings()` = `state` 딕셔너리).
  - 링크: 하위호환을 위한 **인덱스**(`src_idx`/`dst_idx`, 핀 목록에서의 순서)와 **이름 기반 메타데이터**(`src_name`/`dst_name`, `in_pins:`/`setting_pins:` 접두사 포함)를 동시에 저장.
- **로드(`load_graph`)**: `clear_editor()`로 기존 그래프 삭제 후,
  - 노드마다 `NodeFactory.create_node(type)`로 **항상 새 id를 발급**(저장된 id를 재사용하면 DPG 태그 충돌 위험).
  - ⚠️ **과거 버그 자동 보정**: 저장 파일의 노드 타입이 `MT4_DRIVER`인데 settings에 `vx`/`vy`/`vyaw`/`body_height` 키가 있으면 실제로는 `GO1_DRIVER`였던 것으로 판단해 자동으로 타입을 교정합니다(README에도 언급된 레거시 호환 로직).
  - 개별 노드 복원 실패는 `try/except`로 격리해 전체 로드가 중단되지 않게 합니다.
  - 링크는 `_resolve_port_with_fallback()`이 **이름 → 인덱스 → 원본 raw id** 순서로 폴백하며 포트를 재결합합니다(노드 구조가 버전 간 바뀌어도 최대한 호환 시도).

---

## 7. 공통 노드 (nodes/common.py)

- `StartNode`(`START`): Flow 출력 핀 하나만 있고, `execute()`가 항상 그 핀 id를 반환 — 매 틱 그래프의 시작점.
- `ConditionKeyNode`(`COND_KEY`): `state['is_down']`의 rising-edge(눌리는 순간)만 `True`로 출력하는 Data 노드.
- `LogicIfNode`(`LOGIC_IF`): Data 입력 조건에 따라 `True`/`False` 두 Flow 출력 중 하나만 반환.
- `LogicLoopNode`(`LOGIC_LOOP`): `state['count']`(반복 횟수), `state['interval']`(반복 간격)을 가진 상태머신. Flow로 처음 트리거되면 `is_active=True`가 되고, 이후 `execute_graph_once`의 Pre-exec 단계에서 매 틱 폴링되며 `interval`이 지날 때마다 `Loop Body` Flow를 재발화, `count`에 도달하면 `Finished` Flow를 한 번 발화하고 비활성화됩니다.
- `ConstantNode`(`CONSTANT`): `state['val']`을 그대로 Data 출력.
- `PrintNode`(`PRINT`): Data 입력값을 `write_log()`로 시스템 로그에 출력 후 Flow 통과.
- `LoggerNode`(`LOGGER`), `Go1StateChangeLoggerNode`(`GO1_SC_LOGGER`): 로그 버퍼를 UI에 표시하는 것 외에 별도 로직 없음(`execute()`가 `None` 반환).

---

## 8. MT4 로봇암 서브시스템

관련 파일: `nodes/robots/mt4.py`(690줄), `core/mt4_config.py`(206줄), `nodes/mt4_config/*.yaml`.

### 8.1 연결/통신

- 기본 설정: 시리얼 포트 `/dev/ttyUSB0`, baudrate `115200`, timeout `0.05s`(`core/mt4_config.py`의 `MT4_NETWORK_CONFIG`, `nodes/mt4_config/network_config.yaml`로 오버라이드 가능).
- `init_mt4_serial()`: 포트를 열고(`serial.Serial`) 성공하면 `mt4_dashboard["hw_link"]=ONLINE`, 이어서 홈잉(`$H`) → `setup_commands`(`M20`, `G90`, `G1 F2000`) → 홈 포지션(x=200, y=0, z=120, roll=0, gripper=40)으로 초기 자세를 잡습니다. 포트가 없으면 예외를 잡아 `SIMULATION` 모드로 전환.
- `auto_reconnect_mt4_thread()`: 3초 간격으로 `ser is None`이고 디바이스 파일이 실재할 때만 재연결 시도.
- `mt4_background_logger_thread()`: `result_log/mt4_log_*.csv`에 0.05초마다 목표/현재 좌표를 기록하고, 같은 루프 안에서 `mt4_mode["recording"]`이 True면 `path_record/`에도 경로를 기록(하나의 스레드가 상태 로그와 경로 녹화를 동시 처리).
- 위 3개 함수는 GUI의 "USB 연결" 버튼(`connect_mt4_local()`)이 호출할 때 비로소 스레드로 기동됩니다(프로세스 시작 시 자동 연결 아님). 라즈베리파이 브릿지를 통한 원격 연결은 별도 경로(TCP JSON, `192.168.50.50:12020`)로 처리됩니다.

### 8.2 `MT4RobotDriver` (execute_command 핵심 로직)

- 입력: x, y, z, roll, gripper / 설정: smooth, grip_spd, roll_spd.
- **수동 오버라이드 우선권**: `mt4_manual_override_until` 타임스탬프가 유효한 동안은 (키보드나 Action 노드가 방금 조작했다는 뜻) 드라이버의 입력값이 목표를 덮어쓰지 않습니다.
- **보간 방식이 축마다 다릅니다**: X/Y/Z는 `current + (target-current)*smooth`의 지수 감쇠(exponential smoothing), gripper/roll은 `grip_spd`/`roll_spd`를 초당 최대 변화량으로 쓰는 **선형(등속) 램프**입니다.
- 최종 값을 `MT4_LIMITS`/`MT4_GRIPPER_MIN/MAX`로 클램프한 뒤 `f"G0 X{x} Y{y} Z{z} A{roll}\nM3 S{gripper}\n"` 형태의 G-code 유사 문자열을 시리얼로 전송(이전과 동일 명령이면 재전송 생략).

### 8.3 주요 보조 노드

- **`MT4CommandActionNode`(`MT4_ACTION`)**: Move Relative/Absolute, Set/Grip Relative, Homing 5가지 모드. 실행 시 1초간 오버라이드를 걸고 시리얼로 **드라이버 노드를 거치지 않고 직접** 명령 전송.
- **`MT4KeyboardNode`**: WASD 또는 화살표 모드로 X/Y 이동, Q/E로 Z, J/U로 그리퍼, Z/X로 roll 조절. 0.2초 쿨다운, 오버라이드 0.5초.
- **`MT4UnityNode`**: Unity JSON의 `type`이 `CMD`(충돌/녹화/재생/로그 이벤트 제어)면 제어 명령으로, `MOVE`면 좌표 변환 대상으로 처리합니다. **좌표 변환 공식**:
  - `x_out = z_unity * 1000` (Unity Z(전후) → MT4 X)
  - `y_out = -x_unity * 1000` (Unity X(좌우) → MT4 Y, **부호 반전**)
  - `z_out = y_unity * 1000 + 90.0` (Unity Y(상하) → MT4 Z, `MT4_Z_OFFSET` 가산)
  - git 로그의 "유니티 부호 반전"/"부호 반전 롤백" 커밋은 실제로는 `go1.py`만 수정한 것이고 MT4의 이 변환식은 안정적으로 유지되고 있습니다.
- **`UDPReceiverNode`**: 포트 6000(기본)에서 UDP 텍스트를 non-blocking 수신, 파싱 없이 JSON 문자열 그대로 출력(파싱은 `MT4UnityNode`가 담당). 수신 시 `mt4_dashboard`의 latency/status 갱신.
- **보정 체인 4종(`MT4_SAG`/`MT4_CALIB`/`MT4_TOOLTIP`/`MT4_BACKLASH`)**: `Calib_data/*.npy`와는 무관한 순수 수치 변환 노드들입니다.
  - `MT4GravitySagNode`: `z_out = z + x*sag_factor`(중력 처짐 보정).
  - `MT4CalibrationNode`: 각 축에 `out = in*scale + offset` 선형 보정.
  - `MT4TooltipNode`: 툴팁 길이/각도로 XZ 평면 오프셋 이동.
  - `MT4BacklashNode`: 목표까지 거리 기반 감속 필터(관성/백래시 시뮬레이션).
  - 이 4개는 보통 `MT4_UNITY`/`MT4_KEYBOARD` → 보정 체인 → `MT4_DRIVER` 순서로 연결해 쓰는 시뮬레이터-실물 보정용 신호처리 체인입니다.

### 8.4 경로(Path) 녹화/재생

- `toggle_mt4_record()`가 `path_record/path_*.csv`(x,y,z,roll,gripper)를 열고, `mt4_background_logger_thread`가 매 틱 현재 위치를 append합니다.
- `play_mt4_path_thread()`가 CSV를 0.05초 간격으로 재생하며 재생 중에는 오버라이드를 하루(86400초) 걸어 다른 입력을 완전히 차단합니다.

---

## 9. Unitree Go1 서브시스템

관련 파일: `nodes/robots/go1.py`(약 5125줄, 최대 파일), `core/go1_config.py`(297줄), `nodes/go1_config/*.yaml`.

### 9.1 SDK 유무와 시뮬레이션 폴백

모듈 로드 시 `unitree_legged_sdk/lib/python/<arch>` 경로를 `sys.path`에 추가하고 `import robot_interface as sdk`를 시도합니다. 실패하면 `HAS_UNITREE_SDK=False`가 되어, 이후 모든 통신은 UDP 텍스트 프로토콜(`cmd_vel vx vy wz body_height`)로 폴백하고 대시보드에 `Simulation` 상태가 표시됩니다.

### 9.2 `Go1RobotDriver` — "의도 게이트웨이"

- 입력(vx, vy, vyaw, body_height)을 받아 로봇과 직접 통신하지 않고 **전역 딕셔너리 `go1_node_intent`에만 기록**합니다(`body_height`는 즉시 `BODY_HEIGHT_MIN/MAX`로 클램프). 값이 바뀌면 `trigger_time`을 찍어 "방금 명령이 왔다"는 신호를 줍니다.
- 실제 로봇 제어는 전역 스레드 `go1_keepalive_thread`가 전담합니다.

### 9.3 `go1_keepalive_thread` — 실질적인 제어 메인 루프 (DT=0.02s, 50Hz)

한 스레드 안에서 다음을 모두 처리하는, 이 서브시스템의 핵심입니다.

1. **SDK 수신**: IMU yaw, 배터리, 실제 속도를 읽어 `go1_state`에 반영. 1초 이내 수신 성공 여부로 `hw_link` 상태(Online (Active)/Online (Listen)/Offline)를 판정.
2. **Yaw0 자동 보정**: 시작 후 1.5초간 원시 yaw를 원형평균 내어 기준각(`yaw0`) 자동 설정. C 키로 언제든 재설정 가능.
3. **Unity 원격 명령 수신**: UDP 포트 `UNITY_RX_PORT=15100`에서 `"vx vy wz estop"` 텍스트 수신. `unity_timeout_sec`(0.15s) 동안 수신이 없으면 자동으로 비활성 처리(데드맨 타임아웃).
4. **E-STOP**: 트리거 시 `ESTOP_HOLD_SEC=2.0s` 동안 다른 모든 입력을 무시.
5. **주행 상태머신**: `estop > yaw_align > unity_active > active_walk > brake/stand` 우선순위로 최종 `target_mode`(1=stand, 2=walk)와 vx/vy/wz를 결정, `V_MAX=0.4/S_MAX=0.4/W_MAX=2.0`로 클램프.
6. **특수동작 상태머신**(§9.4).
7. **SDK 송신**: `cmd.mode/velocity/yawSpeed/bodyHeight`를 채워 `udp.SetSend`+`udp.Send()`(SDK 없으면 `cmd_vel` UDP 텍스트로 대체). 그래프가 실행 중이 아니고 Go1 관련 노드도 없으면 송신 자체를 억제.
8. **오도메트리 적산**: vx/vy와 yaw를 적분해 `world_x/world_z` 갱신 — 경로 추종 노드(§9.6)의 좌표계 기준.
9. **Unity 브로드캐스트**: 상태(포트 15101)와 명령(포트 15102)을 매 틱 UDP로 송신.

GUI 메인 스레드와는 명시적 락 없이 모듈 전역 dict/deque 공유(GIL 의존)로 통신하며, 노드의 `execute()`들은 이 전역 상태를 읽거나 `go1_node_intent`/`go1_special_queue`에 값을 씁니다.

### 9.4 `Go1ActionNode` — 특수동작

`Stand`/`Reset Yaw0`/`Walk Fwd·Back`/`Walk Strafe`/`Turn`/`Sit Down`/`Stand Tall`/`Set Body Height`/`Backflip`/`Jump Yaw`/`Straight Hand`/`Dance 1`/`Dance 2` 지원. 특수동작은 SDK 모드번호(`backflip→9`, `jumpyaw→10`, `straighthand→11`, `dance1→12`, `dance2→13`)로 매핑되고, 실제 진행은 `go1_keepalive_thread`의 `special_runtime` 상태머신(`prep_stand→trigger→wait_done→post_wait→recover8/0→recover1`)이 담당합니다. 미션 디스패치 노드가 만든 시퀀스(`in_mission_action`)는 별도 데몬 스레드로 순차 실행됩니다.

### 9.5 키보드/Unity 텔레옵

- `Go1KeyboardNode`: WASD(또는 화살표) + Q/E(회전) + X(자세 낮춤) + SPACE(정지) + R(요 정렬) + C(요 리셋). 텍스트 입력 포커스 중이거나 자동회피가 MOVE/BACK/STOP 중이면 무시.
- `Go1UnityNode`: 텔레옵 on/off 스위치(`enable_teleop_rx`) + 임의 JSON 릴레이 통로. 실제 vx/vy/vyaw 값 자체는 출력하지 않습니다(주석: "no longer exposes target velocity outputs").
- **좌표계 부호 관례**: `Go1UnityAutonomyNode`에서 `yaw_control = -yaw_unity`로 Unity 표시 yaw와 실제 제어 yaw의 부호가 반대임이 코드 주석에 명시되어 있습니다. git 로그의 "유니티 전송 좌우 좌표 반전 기능 추가"/"부호 반전 롤백" 커밋들이 이 영역을 다룹니다.

### 9.6 `Go1UnityAutonomyNode` — 경로 추종 자율주행

Unity가 UDP(포트 15110, 큰 페이로드는 `CHUNK` 분할 전송)로 보내는 로컬 좌표 경로를 월드 좌표로 변환(`_local_to_world`, 로봇의 현재 `world_x/world_z`와 부호 반전된 yaw를 anchor로 사용)한 뒤, P제어(`vx=kp_dist*dist`, `wz=-kp_yaw*ye`)로 웨이포인트를 순차 추종합니다. 헤딩 오차가 크면 제자리 회전만 수행하고, 목표 반경(`wp_reach_radius≈0.12m`) 진입 시 다음 지점으로 넘어갑니다. 추종 중에는 `use_unity_cmd=False`로 강제해 오래된 텔레옵 패킷이 끼어들지 못하게 합니다. `PATH_CANCEL` 패킷 수신 시 즉시 E-STOP.

### 9.7 비전 파이프라인

`VIDEO_SRC → VIS_FISHEYE → VIS_ARUCO → VIS_FLASK` (+ 필요시 `VIS_SAVE`, `VIS_DEPTH_DA2`, `GO1_SERVER_SENDER`)

- **`VideoSourceNode`(`VIDEO_SRC`)**: 직접 캡처하지 않고 `camera_command_queue`로 `camera_worker_thread`(라즈베리파이/나노에 SSH로 접속해 GStreamer 송신 스크립트 실행 + 로컬에서 `gst-launch-1.0`으로 수신 저장)를 제어. 저장된 `front_%06d.jpg` 중 가장 최근의 "안정된" 프레임을 읽어 출력.
- **`FisheyeUndistortNode`(`VIS_FISHEYE`)**: `Calib_data/K1.npy`, `Calib_data/D1.npy`(카메라 매트릭스/왜곡계수)를 이용해 `cv2.fisheye.undistortImage()`로 어안렌즈 보정, 좌우 분할 카메라의 절반만 크롭하는 옵션 포함.
- **`DepthAnythingV2Node`(`VIS_DEPTH_DA2`)**: `official`(로컬 체크포인트) 또는 `transformers`(HuggingFace pipeline) 백엔드로 깊이 추정. ROI 사각형의 90퍼센타일 깊이값을 `near_score`로 삼아 임계값(`risk_threshold=0.65`) 초과 + 연속 프레임 조건 충족 시 `stop_recommended=True`, `use_stop_signal` 옵션이 켜져 있으면 직접 `go1_node_intent['stop']=True`를 세팅해 로봇을 정지시킵니다. ⚠️ 이 노드의 출력은 `Go1AutoAvoidanceNode`가 쓰는 `detections` 리스트와는 별개의 독립적인 근접경보 기능입니다.
- **`ArUcoDetectNode`(`VIS_ARUCO`)**: `DICT_4X4_50` 사전으로 마커 검출 + `solvePnP`로 3D 위치 추정, 결과를 UDP(포트 5008)로 Unity에 전송 가능.
- **`FlaskStreamNode`(`VIS_FLASK`)**: `/video_feed` 엔드포인트로 MJPEG 스트리밍(포트 5000 기본).
- **`VideoFrameSaveNode`(`VIS_SAVE`)**: `Captured_Images/go1_saved`에 프레임 저장. 타이머 모드면 첫 저장 시점부터 `duration`초 후 자동 정지(카메라 스트리밍까지 연쇄 종료), 아니면 `max_frames` 초과분을 오래된 순으로 삭제.

### 9.8 원격 서버 왕복 (업로드 ↔ 명령 수신)

- **업로드**: `GO1_SERVER_SENDER`(`ServerSenderNode`)는 스위치 역할만 하고, 실제 업로드는 전역 `sender_manager_thread`+`camera_async_worker`(aiohttp 비동기, Linux는 inotify로 즉시 감지, 그 외 폴링)가 `VIS_SAVE` 폴더를 감시해 새 프레임을 서버(`server_url`)에 POST합니다. 추가로 로봇 모션 상태 변화를 감지해 별도 `state_change_url`에도 JSON POST하는 기능(`_go1_motion_snapshot`)이 있습니다.
- **명령 수신**: `Go1ServerJsonRecvNode`(`GO1_SERVER_JSON_RECV`)가 HTTP 또는 로컬 FILE을 폴링(0.05초 간격)해 `direction`(left/right/front/back/stop) 또는 vx/vy/wz/stop 필드, 그리고 `detections`(근접 객체/사람 감지 결과) 리스트를 파싱합니다. 모든 수신 패킷은 `jsonbackup/`에 백업 저장(최대 300개 유지)됩니다.
- **자동 회피**: `Go1AutoAvoidanceNode`(`GO1_AUTO_AVOIDANCE`)가 `detections`를 그룹(AGENT/VEHICLE/HARD_OBSTACLE/SOFT_PUSHABLE/... — `class_to_group` 설정)별 정책(`stop`/`avoid`/`stop_then_back`)에 따라 처리합니다. bbox 크기와 보정된 거리(cm)를 곱한 "정규화 높이"로 원근 때문에 과대평가된 소형/원거리 물체를 걸러내고(`SMALL_BBOX_SKIPPED_*`), 최종적으로 `Go1ServerJsonRecvNode`의 방향 트리거 함수를 직접 호출해 좌/우 회피 이동, 정지, 또는 후진을 실행합니다.

### 9.9 Go1 미션(자율 임무) 파이프라인

`Go1MissionReceiverNode → Go1MissionDecisionNode → Go1MissionDispatchNode` 3단 구조(§13에서 EP01과 공통 패턴을 정리). 특이점: 결정 노드가 **EP01(RoboMaster) 로봇의 연결/배터리 상태까지 교차 확인**해 미션 수락 조건으로 사용할 수 있습니다(`sys.modules`에서 `nodes.robots.ep01`의 전역 상태를 동적으로 조회).

### 9.10 안전장치 요약

- 속도 클램프(V_MAX/S_MAX/W_MAX, body_height 범위)는 드라이버/키보드/JSON수신/자동회피/Unity 등 모든 입력 경로에서 공통 적용됩니다.
- 데드맨 타임아웃(`hold_timeout_sec`, `unity_timeout_sec` 등)으로 명령이 끊기면 자동 정지.
- E-STOP hold(2초) 동안 모든 입력 소스 무시.
- 자동회피가 활성 중일 때 키보드 조작 무시(안전 우선).
- SDK 미탑재 시 자동 시뮬레이션 폴백.

---

## 10. RoboMaster EP 서브시스템 (멀티프로세스)

관련 파일: `nodes/robots/ep01.py`(2066줄), `nodes/robots/ep01_worker.py`(202줄), `core/ep_manager.py`(137줄), `core/ep01_config.py`(111줄).

### 10.1 왜 별도 프로세스인가

RoboMaster SDK(`robomaster` 패키지)가 사용하는 네이티브 소켓/코덱(`libmedia_codec`)이 GUI 메인 프로세스를 함께 크래시시킬 위험이 있습니다. 그래서 실제 로봇 연결과 명령 실행은 `nodes/robots/ep01_worker.py`를 **완전히 별도의 OS 프로세스**로 띄워 그 안에서만 수행하고, GUI 프로세스와는 `127.0.0.1:<WORKER_PORT>` TCP 소켓으로 개행 구분 JSON 라인 프로토콜을 주고받습니다. 워커가 죽어도 GUI는 영향받지 않고 재기동으로 복구할 수 있습니다.

단, `ui/dpg_manager.py`는 `nodes.robots.ep01` 모듈을 GUI 프로세스에도 한 번 import합니다(EP 노드를 그래프에 추가하는 순간). 결과적으로 **동일한 `ep01.py` 코드가 GUI 프로세스와 워커 프로세스에 각각 독립적으로 로드되어 두 개의 분리된 전역 상태 사본**을 가지며, GUI 쪽 상태는 하드웨어에 실제로 연결되지 않는 "dry" 상태로 남고 명령은 IPC 콜백을 통해 워커로 전달됩니다.

### 10.2 `core/ep_manager.py` — 프로세스 관리자

- `WORKERS: dict[instance_id -> {proc, port, ep_ip, ep_port}]` — 다중 EP 로봇을 지원하는 핵심 레지스트리.
- `spawn_worker(instance_id, worker_port, ep_ip, ep_port, flask_port=None)`: 환경변수(`EP_INSTANCE`, `WORKER_PORT`, `EP_IP`, `EP_PORT`, `FLASK_PORT`)를 설정해 `subprocess.Popen`으로 워커 실행.
- `send_cmd(instance_id, cmd, args, req_id, timeout)` / `get_state(instance_id)`: 지정 워커에게 TCP JSON 명령 전송/상태 조회.
- `stop_worker`/`stop_all_workers`: `disconnect` 명령 전송 후 `terminate()`(실패 시 `kill()`).
- `scan_network(subnet_prefix, ...)`: UDP 브로드캐스트 프로브로 서브넷 내 EP 로봇 탐색.

⚠️ 실제로 `ep01_worker.py`는 `EP_IP`/`EP_PORT`/`FLASK_PORT` 환경변수를 **읽지 않습니다.** 대신 `nodes/robots/ep01.py` 모듈 최상단의 `core.ep01_config.EP01_NETWORK_CONFIG` 값을 그대로 씁니다 — 즉 여러 워커를 띄워도 기본 IP 설정은 모두 동일하며, 로봇별 구분은 `connect` 명령의 `sn`/`robot_ip` 인자(STA 스캔으로 얻은 개별 시리얼/IP)로 이루어집니다.

### 10.3 `ep01_worker.py` — 워커 프로세스 내부

- `WorkerServer(threading.Thread)`가 `127.0.0.1:<WORKER_PORT>`에서 TCP 요청(`{'type':'cmd','req_id':,'cmd':,'args':}`)을 수신, 접속마다 핸들러 스레드를 생성합니다.
- 지원 명령: `connect`(백그라운드 스레드로 `robot.Robot().initialize(...)` 실행 — 비동기, 즉시 응답), `scan_sta`(UDP 브로드캐스트로 SN/IP 탐색), `disconnect`(`cleanup_ep_runtime()`), `action`(LED/블래스터/팔/그리퍼 등 커맨드 문자열 실행), `drive_wheels`(`ep_node_intent`에 vx/vy/wz 반영), `get_state`(대시보드용 상태 스냅샷 반환 — GUI는 이를 폴링).
- 연결 성공 후 `chassis.sub_position/sub_velocity`, `battery.sub_battery_info`, `chassis.sub_imu` 콜백을 구독해 상태를 지속 갱신하고, `ep_comm_thread`(0.05초 주기)가 팔/그리퍼 액션 큐 처리, chattering 방지가 적용된 주행 명령 전송(변경 시 즉시, 유지 시 0.3초 keepalive), UDP 텍스트 프로토콜 폴링(`battery ?;`, `chassis position ?;`)을 수행합니다.

### 10.4 `EPRobotDriver` / `EPKeyboardNode` / `EPActionNode`

- **`EPRobotDriver`**: 입력(vx, vy, wz, arm_dx, arm_dy, grip_open, grip_close)을 GUI 프로세스의 전역 `ep_node_intent`와 팔/그리퍼 로컬 큐에 반영할 뿐, IPC 콜백을 직접 호출하지 않습니다. 실질적인 조종 입력 전달은 주로 `EPKeyboardNode` 경로를 통해 이루어집니다.
- **`EPKeyboardNode`**: WASD/화살표(v_max=0.5m/s) + Q/E(회전, w_max=60deg/s) + SPACE(정지) + Z/X/C/V(팔 상하좌우, 엣지 트리거) + U/J(그리퍼 열기/닫기). 매 프레임 `ep_drive_wheels_sender` 콜백(`_ep_send_worker_drive_wheels` → `ep_manager.send_cmd(worker_id, 'drive_wheels', ...)`)을 직접 호출해 워커에 실시간 주행 명령을 전달합니다. 이 콜백은 `ui/dpg_manager.py`가 모듈 로드 시점에 `ep01_module.set_ep_drive_wheels_sender(...)`로 등록해둡니다.
- **`EPActionNode`**: LED Red/Blue, Blaster Fire, Arm Center, Grip Open/Close 지원. `send_ep_command()`가 ① IPC 콜백(워커 전달, 최우선) → ② 로컬 `ep_robot_inst`(워커 프로세스 자기 자신 안에서 실행될 때) → ③ EP 로우레벨 텍스트 프로토콜 UDP 직접 전송, 3단계 폴백을 시도합니다.

### 10.5 카메라 (워커를 거치지 않는 별도 경로)

- **`EPCameraSourceNode`(`EP_CAM_SRC`)**: SDK 경유(`prefer_sdk`)를 시도하지만 GUI 프로세스는 보통 `ep_robot_inst=None`이라 사실상 비활성. 대신 `cv2.VideoCapture(rtsp://192.168.42.2/live)`로 **RTSP 스트림에 직접 접속**해 프레임을 읽습니다(워커 IPC 불필요).
- **`EPCameraStreamNode`(`EP_CAM_STREAM`)**: 프레임을 JPEG 인코딩해 Flask 앱(`/ep_video_feed`, 기본 포트 5050)으로 MJPEG 스트리밍.
- **`EPVideoFrameSaveNode`(`EP_VIS_SAVE`)**: `Captured_Images/ep01_saved`에 `front_*.jpg`로 저장, `max_frames`(기본 100) 초과분 자동 정리.
- **`EPServerSenderNode`/`EPServerJsonRecvNode`**: Go1과 유사하게 저장 폴더를 감시해 원격 서버(`http://210.110.250.33:5002/upload`)에 업로드하거나, 로컬 파일(`test_payloads/sample.json`)을 폴링해 JSON을 수신하는 노드.

### 10.6 EP01 미션 파이프라인

`EP01MissionReceiverNode → EP01MissionDecisionNode → EP01MissionDispatchNode → EP01MissionActionNode` 4단 구조(Go1의 3단과 달리 액션 노드가 분리되어 있음). 시퀀스 액션은 `drive`/`grip`/`led`/`stop` 채널을 20ms(주행) 틱으로 실행하며, 최종적으로 `EPKeyboardNode`/`EPActionNode`와 동일한 `ep_node_intent` + `send_ep_command` + `ep_drive_wheels_sender` 경로를 재사용합니다.

### 10.7 다중 EP 인스턴스

`ui/dpg_manager.py`의 `_ensure_default_ep_worker`(워커가 없으면 `ep01_default`/포트 12000 자동 기동), `_ep_start_new_worker`(버튼 클릭 시 `ep01_N`/포트 `12000+N-1`/Flask 포트 자동 계산)로 여러 로봇을 관리할 수 있습니다. 단, 조종 콜백은 항상 "현재 UI에서 선택된 워커"에게만 명령을 보내므로, 노드 그래프 자체가 로봇별로 분리되는 구조는 아니고 UI에서 대상 로봇을 전환하며 조작하는 방식입니다.

---

## 11. DJI Tello 서브시스템

관련 파일: `nodes/robots/tello.py`(416줄). **README.md에는 전혀 언급되지 않지만**, `core/factory.py`에 `TELLO_DRIVER`/`TELLO_KEYBOARD`/`TELLO_ACTION` 노드 타입이 정식으로 등록되어 있고(`HAS_TELLO` optional import 가드), `Go1`/`EP`처럼 Driver/Keyboard/Action 3종 노드 패턴을 완비하고 있어 단순 미완성 스텁이 아니라 **문서화가 누락된 완성된 부가 기능**입니다.

- `djitellopy.Tello` SDK 래퍼를 사용(내부적으로 Tello SDK 표준 UDP 포트: 커맨드 8889, 상태 8890, 비디오 11111).
- `send_rc_control(lr, fb, ud, yaw)`로 실시간 조종(동일 명령·짧은 간격 내 중복 전송은 스로틀링), `takeoff()`/`land()`는 rising-edge 검출로 1회만 트리거.
- `TelloActionNode`: Takeoff, Land, Flip Left/Right/Forward/Back, Emergency Stop.
- `TelloKeyboardNode`: WASD/화살표 + R/F(상승/하강) + Q/E(요) + T/L(이착륙 토글).
- `TelloRobotDriver` + `UniversalRobotNode` 조합(속도 4축 + `max_vx/vy/vz/vyaw` 설정 스키마)으로 Go1/MT4와 동일한 범용 드라이버 패턴을 따릅니다.
- 5초 주기 `tello_keepalive_thread`가 배터리/높이/자세/ToF 거리를 폴링.

---

## 12. 설정(config) 시스템

이 프로젝트의 모든 로봇 서브시스템은 동일한 설정 로딩 패턴을 씁니다: **`core/*_config.py`에 Python 기본값 딕셔너리(`*_DEFAULT`)를 정의 → `nodes/*_config/*.yaml`(실제로는 JSON 포맷, 확장자만 `.yaml`)이 있으면 `_deep_merge()`로 오버라이드 → 실패/부재 시 기본값 사용.**

| 로봇 | 기본값 정의 | 실 설정 오버라이드 위치 |
|---|---|---|
| MT4 | `core/mt4_config.py` | `nodes/mt4_config/*.yaml` |
| Go1 | `core/go1_config.py` | `nodes/go1_config/*.yaml` |
| EP01 | `core/ep01_config.py` | `nodes/ep01_config/*.yaml` |

- **Go1 설정 그룹(7개)**: `NETWORK_CONFIG`(IP/포트, Unity 연동 포트 5종, 서버 URL), `ROBOT_CONTROL_CONFIG`(dt, 속도 상한, body_height, 타이밍, yaw 게인), `AUTO_AVOIDANCE_CONFIG`(클래스→그룹 매핑, 그룹별 정책, 우선순위), `SPECIAL_ACTIONS_CONFIG`(특수동작 모드번호/타이밍), `CAMERA_CONFIG`(나노 호스트, GStreamer 포트), `MISSION_CONFIG`(미션 서버 URL/스키마), `MODEL_CONFIG`(DA2/ArUco 파라미터).
- **MT4 설정 그룹(4개)**: `NETWORK_CONFIG`(시리얼/라즈파이브릿지/Unity), `HARDWARE_CONFIG`(축 limits, gripper, z_offset), `GCODE_CONFIG`(홈잉/셋업 커맨드, 홈 포지션, 타이밍), `KEYBOARD_CONFIG`.
- **EP01 설정 그룹(4개)**: `NETWORK_CONFIG`(EP IP/포트, Flask/센더 설정), `HARDWARE_CONFIG`(팔/그리퍼/키보드/카메라), `CAMERA_CONFIG`, `MISSION_CONFIG`.
- `core/config.py`(2줄): `GO1_MODULE_NAME`만 저장 — §2에서 설명했듯 **매 실행마다 자동 재생성**되는 파일입니다.
- `save_go1_ip(ip)`: GUI에서 Go1 IP를 입력하면 `network_config.yaml`에 즉시 영속 저장(재시작 후에도 유지). AP 모드 고정 IP는 별도 키라 저장되지 않습니다.
- `nodes/go1_sp/`: `go1_old.py`, `go1_quiz.py`/`go1_answer.py` — `nodes/robots/`가 아닌 별도 폴더에 있는 대형 레거시/교육용 변형(각 3600~3800줄). `select_go1_module()`의 스캔 대상(`nodes/robots/go1*.py`)에는 포함되지 않으므로 실제로 로드되지 않습니다.

---

## 13. 미션(자율 임무) 아키텍처 공통 패턴

Go1과 EP01은 `core/mission_utils.py`의 공용 헬퍼(`_coerce_bool/float/int`, `_mission_signature`, `_normalize_mission_container`, `_extract_mission_id/type/post_action`, `_post_json_payload`)를 재사용하는 동일한 파이프라인 구조를 가집니다.

```
[원격 미션 서버] --(HTTP GET 폴링 또는 로컬 FILE)-->
  MissionReceiverNode   ── 새 미션 시그니처 감지 시 1회 Flow 펄스, engine.run_generation 변화 시 리셋
        │ raw_json
        ▼
  MissionDecisionNode   ── allowed_mission_types / conditions(로봇 연결·배터리, 심지어 다른 로봇 상태까지) 검사
        │ accept/reject  --(HTTP POST)--> [원격 미션 서버에 결정 통보]
        ▼
  MissionDispatchNode   ── accept 시 path_json / action_json(단일 또는 sequence) 생성
        │
        ├─ out_path_json ──> (Go1UnityAutonomyNode.in_mission_path) 경로 자율주행
        └─ out_action_json ─> (Go1ActionNode.in_mission_action / EP01MissionActionNode) 로봇 동작 실행
```

- 수신 노드는 `core/engine.py`의 Pre-exec 단계에서 `LOGIC_LOOP`와 동일하게 특별 취급되어, Flow로 연결되어 있지 않아도 매 틱 폴링됩니다.
- 결정 노드의 조건 검사(`conditions`)는 실시간 로봇 상태(`go1_dashboard`/`ep_dashboard` 등)를 `sys.modules`에서 동적으로 조회하므로, **Go1 미션이 EP01의 연결 상태를 조건으로 걸 수 있는 등 로봇 간 교차 조건부 자동화**가 가능합니다.
- 시퀀스 액션(`type=='sequence'`)은 별도 데몬 스레드로 스텝별(`drive`/`grip`/`led`/`stop`) 실행되며, `run_generation`/전용 run_id 카운터로 그래프 재시작 시 이전 시퀀스를 안전하게 중단시킵니다.

---

## 14. 프로세스/스레드 지도 총정리

```
[메인 프로세스 (GUI)]
 ├─ 렌더 루프(동기, dpg.render_dearpygui_frame 매 프레임)
 │    └─ 20ms마다 sync_ui_to_state() → execute_graph_once()
 ├─ network_monitor_thread()                — 2s, ip 명령 파싱 (Linux 전용)
 ├─ [MT4] auto_reconnect_mt4_thread()        — 3s, 재연결 감시
 ├─ [MT4] mt4_background_logger_thread()     — 0.05s, 상태/경로 CSV 기록
 ├─ [Go1] go1_keepalive_thread()             — 0.02s(50Hz), SDK 송수신 + 상태머신 전부
 ├─ [Go1] camera_worker_thread()             — SSH+GStreamer 카메라 스트림 제어
 ├─ [Go1] sender_manager_thread()            — 저장 폴더 감시 + 비동기 업로드
 ├─ [EP]  Flask 스레드(EP_CAM_STREAM)         — MJPEG 서버 (포트 5050)
 ├─ [EP]  ep_sender_manager_thread()         — 저장 폴더 감시 + 비동기 업로드
 └─ (EP 워커와는 TCP 소켓으로만 통신, 스레드 아님)

[EP 워커 서브프로세스] (로봇 대수만큼 spawn, subprocess.Popen)
 ├─ WorkerServer(TCP JSON 명령 서버, 127.0.0.1:WORKER_PORT)
 ├─ ep_comm_thread()                          — 0.05s, 팔/그리퍼 큐 + 주행 명령 전송
 └─ (SDK 콜백 구독: position/velocity/battery/imu)
```

---

## 15. 알려진 특이사항 · 레거시 코드 노트

문서의 정확성을 위해, 코드를 분석하는 과정에서 발견된 실제 동작과 "의도"가 다르거나 죽어있는(dead) 코드 경로를 기록해둡니다.

1. **`InputManager.set_key_down`은 사실상 미사용**: `core/input_manager.py`에 `set_key_down`/`is_key_down` 메서드가 정의되어 있지만, 저장소 전체에서 이를 **호출하는 코드가 없습니다.** 실제 키 입력은 `ui/dpg_manager.py`의 `sync_ui_to_state()`가 매 틱 `dpg.is_key_down(...)`을 직접 폴링해 각 노드의 `state`에 기록하는 방식입니다. `InputManager`가 실제로 쓰이는 것은 텍스트 입력 포커스 여부(`set_focused`/`get_focused`)뿐입니다.
2. **`Go1UnityKeyboardNode`(`GO1_UNITY_KEYBOARD`)는 배선 누락 가능성**: 로직 자체는 `Go1KeyboardNode`와 동일(`_apply_go1_keyboard_intent` 공유)하지만, `ui/dpg_manager.py`의 렌더러가 이 타입에는 콤보박스 값만 갱신하고 개별 키(W/A/S/D 등) 상태를 채워주는 코드가 보이지 않습니다. 즉 현재 UI 배선상 이 노드는 항상 vx=vy=wz=0을 출력할 가능성이 있는 레거시/미완성 노드로 보입니다.
3. **EP 워커의 `EP_IP`/`EP_PORT`/`FLASK_PORT` 환경변수 미사용**: `core/ep_manager.spawn_worker`가 이 값들을 환경변수로 전달하지만 `ep01_worker.py`는 읽지 않고, `core/ep01_config.py`의 전역 기본값을 그대로 씁니다. 다중 워커를 띄워도 기본 접속 대상은 모두 같은 IP이며, 실제 로봇 구분은 `connect` 명령의 `sn`/`robot_ip` 인자로만 이루어집니다.
4. **`README.md`의 저장 경로 표기 불일치**: README는 저장 폴더를 `Node_File_MT4/*.json`으로 설명하지만, 실제 코드(`core/engine.py`의 `SAVE_DIR`)는 `Node_Files`입니다.
5. **DJI Tello 기능이 README에 전혀 언급되지 않음**: `nodes/robots/tello.py`는 완성도 있는 Driver/Keyboard/Action 3종 노드를 갖추고 `core/factory.py`에도 정식 등록되어 있으나, 사용자 문서(README)에는 존재 자체가 기재되어 있지 않습니다.
6. **`VIS_DEPTH_DA2`와 `GO1_AUTO_AVOIDANCE`는 서로 다른 데이터 소스**: 이름이 비슷해 보이지만, `DepthAnythingV2Node`는 로컬에서 독립적으로 도는 근접경보용 깊이 추정기이고, `Go1AutoAvoidanceNode`가 쓰는 `detections`(사람/사물 인식 결과) 리스트는 원격 서버가 이미지 분석 후 되돌려주는 JSON(`Go1ServerJsonRecvNode`가 수신)에서 옵니다. 둘을 같은 파이프라인으로 착각하지 않아야 합니다.
7. **`nodes/go1_sp/` 폴더의 레거시 변형들은 로드되지 않음**: `go1_old.py`, `go1_quiz.py`, `go1_answer.py`(각 3600~3800줄)는 `nodes/robots/` 밖에 있어 `main.py`의 `select_go1_module()` 스캔 대상이 아니며, 교육/실습 또는 보관 목적의 파일로 추정됩니다.
8. **`core/config.py`는 수동 편집 대상이 아님**: git에 커밋된 `GO1_MODULE_NAME = 'go1'` 값은 `main.py` 실행 시마다 자동으로 다시 쓰여지는 캐시성 값입니다.

---

*이 문서는 2026-07-15 기준 코드베이스(`main` 브랜치, 최근 커밋: "부호 반전 롤백")를 정적 분석하여 작성되었습니다. 실제 로봇 하드웨어와의 통신 결과(SDK 응답, 네트워크 상태 등)는 검증하지 않았으며, 코드 구조와 로직 흐름만을 기준으로 서술했습니다.*
