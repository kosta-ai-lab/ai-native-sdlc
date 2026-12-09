# grid-agent — 격자 세계 드론 에이전트 실습

격자 지도 위에서 드론(`D`)을 목표(`G`)까지 옮기고, 배터리가 있으면 집(`H`)으로 돌아오게 하는 실습 코드입니다.
같은 게임을 **사람 → 단순 규칙 → Jev(TypeSafe SDK)** 순서로 풀어 보고, 마지막에 결과를 비교합니다.

```
관측(state) → 판단(agent) → 안전 감시(safety) → 행동(step) → 반복
```

## 파일 구성

| 파일 | 역할 |
|---|---|
| `maps.py` | 실습에 쓰는 지도(문자열 격자) 모음 |
| `grid.py` | 게임 규칙: 격자 세계, 이동, 배터리, 최단 거리, 화면 출력 |
| `agents.py` | 다음 행동을 고르는 에이전트 3종 (사람 / 규칙 / Jev) |
| `safety.py` | 에이전트가 무엇을 고르든 위험한 행동을 코드로 막는 안전 감시 |
| `runner.py` | 한 판(에피소드)을 진행하는 결정 루프, 결과 출력, 로그 저장 |
| `00_play_manual.py` ~ `05_compare.py` | 단계별 실습 스크립트 |

모듈 간 의존 관계는 단순합니다.

```
maps.py ──┐
          ├─> 실습 스크립트 ──> runner.run_episode(world, agent, safety)
grid.py ──┤                        │
agents.py ┤  (agents.py는 grid.MOVES 사용)
safety.py ┘
```

---

## maps.py — 지도

`MAPS` 딕셔너리 하나만 있습니다. 각 지도는 같은 길이의 문자열 리스트입니다.

| 기호 | 의미 |
|---|---|
| `H` | 집(출발점) |
| `G` | 목표 |
| `#` | 벽 |
| `.` | 빈칸 |

좌표는 `(x, y)`이고 왼쪽 위가 `(0, 0)`, x는 오른쪽으로, y는 **아래쪽으로** 커집니다.

| 이름 | 크기 | 용도 |
|---|---|---|
| `empty` | 5×5 | 벽 없는 기본 격자 |
| `walls` | 6×6 | 벽이 조금 있지만 단순 규칙으로도 풀리는 지도 |
| `trap` | 6×6 | 목표 쪽으로만 가면 막다른 길에 갇히는 함정 지도. 목표가 왼쪽 아래에 있지만 오른쪽 끝 통로로 돌아가야 함 |
| `delivery` | 6×6 | 목표에 들렀다가 집으로 돌아오는 배달 임무 (배터리 실습용) |

새 지도를 추가하려면 `H`와 `G`를 하나씩 포함한 직사각형 문자열 리스트를 `MAPS`에 넣으면 됩니다.

---

## grid.py — 격자 세계(게임 규칙)

Jev와 무관한 순수 Python 코드입니다.

### `MOVES`
행동 이름 → 좌표 변화. `up=(0,-1)`, `down=(0,1)`, `left=(-1,0)`, `right=(1,0)`.

### `GridWorld(rows, battery=None, wind=0.0, seed=None)`
지도 문자열을 읽어 벽 집합, 집/목표 위치를 만들고 드론을 집에 놓습니다.

| 인자 | 설명 |
|---|---|
| `rows` | `MAPS`의 지도 |
| `battery` | 시작 배터리. `None`이면 배터리 규칙을 쓰지 않음 |
| `wind` | 한 걸음에 배터리를 1이 아니라 **2** 쓰게 될 확률(맞바람) |
| `seed` | 바람의 난수를 재현하기 위한 시드 |

주요 상태: `pos`, `battery`, `goal_visited`, `steps`, `moves`(고른 행동 기록), `path`(지나온 좌표).

| 메서드 | 설명 |
|---|---|
| `cell(p)` | 칸 종류를 `"edge"`(격자 밖) / `"wall"` / `"free"`로 반환 |
| `neighbors(p=None)` | 상하좌우 각 방향의 칸 종류. 예: `{"up": "edge", "right": "free", ...}` |
| `legal_moves(p=None)` | 이동 가능한(`free`) 방향 목록 |
| `step(move)` | 한 칸 이동. 막혀 있으면 **움직이지 않고 `False`** 반환. 성공하면 걸음 수·기록을 갱신하고, 배터리 모드면 배터리를 1(바람이 불면 2) 깎고, 목표에 닿으면 `goal_visited=True` |
| `distance(a, b)` | BFS로 계산한, 벽을 돌아가는 최단 걸음 수. 갈 수 없으면 `None` |
| `map_rows()` | 현재 상태를 글자 그림으로 (`D`=드론, 방문한 목표는 `G` 대신 `.`) |
| `render()` | 좌표 눈금이 붙은 출력용 문자열 |

---

## agents.py — 에이전트

모든 에이전트는 같은 인터페이스를 가집니다.

```python
agent.decide(world, target_name, target, ask_return) -> Decision
```

- `target_name` / `target`: 지금 향하는 곳 (`"goal"` 또는 `"home"`, 좌표)
- `ask_return`: "지금 복귀해야 하는가?"도 함께 판단해야 하는지 (배터리 모드에서 아직 목표로 가는 중일 때 `True`)

### `Decision` (dataclass)

| 필드 | 설명 |
|---|---|
| `move` | 고른 행동 (`up`/`down`/`left`/`right`) |
| `probabilities` | 행동별 확률 (Jev만) |
| `return_home` | "지금 복귀해야 한다"가 참일 확률 0~1 |
| `latency_ms` | Jev 응답 시간 |
| `state` | Jev에게 보낸 state (로그용) |

### 보조 함수
- `manhattan(a, b)`: 맨해튼 거리 (벽 무시).
- `needs_return(world)`: 남은 배터리가 `현재→목표 + 목표→집` 최단 거리보다 작으면 `True`. 바람은 고려하지 않습니다.

### `ManualAgent`
키보드 입력(`w/a/s/d`, `q`=종료)으로 행동을 고릅니다. `q`는 `KeyboardInterrupt`를 일으켜 러너가 `"quit"`으로 끝냅니다.

### `RuleAgent` (비교 기준)
갈 수 있는 방향 중 목표와의 **맨해튼 거리**가 줄어드는 첫 번째 방향을 고르고, 없으면 갈 수 있는 아무 방향(`legal[0]`)으로 갑니다.
`ask_return`이면 `needs_return()` 결과에 따라 `return_home`을 1.0 또는 0.0으로 줍니다.
벽을 우회하는 계획이 없어서 `trap` 지도에서는 같은 곳을 맴돌다 시간 초과가 납니다.

### `JevAgent(show_neighbors=False, show_map=False, model="jev-latest")`
`typesafe_sdk`의 `TypeSafeClient`로 Jev에게 state를 보내고 답을 받습니다. SDK는 이 클래스를 만들 때만 import하므로 1~3단계는 API 키 없이 실행됩니다. 키는 환경 변수 `TYPESAFE_API_KEY`에서 자동으로 읽습니다.

질문은 두 가지입니다.
- `move_question` (`Choice`): 네 방향 중 목표에 가까워지고 벽/격자 밖을 피하는 한 수.
- `return_question` (`Noul`): "남은 배터리로 목표 갔다가 집까지 못 가니 지금 복귀해야 한다"가 참일 확률.

**`build_state()` — 이 모듈의 핵심.** Jev가 보는 정보는 오직 state뿐이므로, 여기에 무엇을 넣느냐가 성능을 좌우합니다.

| 키 | 언제 포함 |
|---|---|
| `grid_size`, `coordinate_system`, `drone`, `target`, `recent_moves`(최근 4수) | 항상 |
| `neighbors` | `show_neighbors=True` |
| `map`, `map_legend` | `show_map=True` |
| `battery`, `goal_visited`, `steps_to_home`, `headwind_chance` | 배터리 모드 |
| `steps_to_goal`, `steps_goal_to_home` | 배터리 모드 + `ask_return` |

`decide()`는 `client.system_one(state=..., questions=...)`를 호출하고 응답 시간을 재서 `Decision`으로 돌려줍니다. 다 쓴 뒤에는 `close()`로 클라이언트를 닫아야 합니다.

---

## safety.py — 안전 감시

드론의 지오펜스(비행 금지 구역)와 배터리 부족 시 자동 복귀(RTL)에 해당합니다. 에이전트가 무엇을 고르든 **절대 하면 안 되는 일**을 코드로 막습니다.

### `SafetyFilter(battery_margin=2)`
`overrides`에 개입 횟수를 셉니다.

| 메서드 | 동작 |
|---|---|
| `check_move(world, decision)` | 고른 행동이 이동 가능하면 그대로 통과 → `(move, None)`. 막힌 방향이면 이동 가능한 방향 중 **Jev 확률이 가장 높은 것**(확률이 없으면 첫 번째)으로 바꾸고 `(새 행동, 사유)` 반환. 갈 곳이 전혀 없으면 `(None, "no legal move")` |
| `must_return(world)` | 배터리 모드이고 집이 아닐 때, `배터리 ≤ 집까지 최단 거리 + battery_margin`이면 `True` (강제 복귀) |

안전 감시가 없으면 막힌 방향으로 가려는 순간 러너가 `collision`으로 끝냅니다.

---

## runner.py — 결정 루프

### `run_episode(world, agent, safety=None, max_steps=None, render=True, delay=0.0, log_name=None)`
한 판을 끝까지 진행하고 결과 딕셔너리를 반환합니다. `max_steps` 기본값은 `가로 × 세로 × 2`입니다.

매 걸음 다음 순서로 진행합니다.

1. **종료 확인**
   - 배터리 없음: 목표 도착 → `success`
   - 배터리 있음: 목표 방문 후 집 도착 → `success` / 복귀 중 집 도착 → `returned_safe` / 배터리 0 → `crash_battery`
   - 걸음 수 초과 → `timeout`
2. **배터리 강제 복귀**: 아직 목표 전이고 `safety.must_return()`이면 `returning=True`.
3. **판단**: 목표 방문 후이거나 복귀 중이면 목적지는 집, 아니면 목표. 배터리 모드에서 목표로 가는 중이면 `ask_return=True`로 복귀 여부도 묻습니다.
   에이전트의 `return_home ≥ RETURN_THRESHOLD(0.7)`이면 복귀로 전환하고, 목적지를 집으로 바꿔 **한 번 더** `decide()`를 호출합니다. (이미 집이면 그 자리에서 다음 루프로 넘어가 `returned_safe`로 끝남)
4. **막힌 칸 감시**: `safety.check_move()`로 행동을 보정. 갈 곳이 없으면 `stuck`.
5. **행동**: `world.step(move)`. 실패하면(안전 감시 없이 벽/격자 밖) `collision`.

`Ctrl+C`나 `ManualAgent`의 `q`는 `quit`으로 끝납니다.

반환값:

```python
{
  "agent": "jev", "outcome": "success", "steps": 20, "battery_left": 10,
  "jev_calls": 21, "avg_latency_ms": 350, "safety_overrides": 0,
  "log": "logs/04_jev_battery_20261210_101500.jsonl"   # log_name을 준 경우
}
```

### `save_log(name, log, result)`
`logs/<name>_<날짜_시각>.jsonl`에 걸음마다 한 줄(위치, 목적지, 에이전트가 고른 행동, 최종 행동, 안전 감시 사유, 확률, 복귀 확률, 지연, 보낸 state)을 쓰고 마지막 줄에 결과를 씁니다. `logs/`는 `.gitignore`에 들어 있습니다.

### `print_result(result)` / `OUTCOME_NAMES`
결과를 한국어로 정리해 출력합니다. 결과 코드: `success`(성공), `returned_safe`(안전 복귀, 목표 포기), `collision`(충돌), `crash_battery`(배터리 방전), `timeout`(시간 초과), `stuck`(갇힘), `quit`(중단).

---

## 실습 스크립트

| 스크립트 | 단계 | API 키 | 내용 |
|---|---|---|---|
| `00_play_manual.py [--map]` | 2단계 | 불필요 | 사람이 직접 조종 |
| `01_rule_agent.py [--map] [--delay]` | 3단계 | 불필요 | 규칙 에이전트. `--map trap`에서 실패하는 것 확인 |
| `02_jev_empty.py` | 4단계 | 필요 | Jev 첫 실행. state는 위치만, 안전 감시 없음 |
| `03_jev_walls.py [--map] [--no-safety] [--no-neighbors] [--no-map]` | 5단계 | 필요 | 벽 지도. state 구성과 안전 감시 유무에 따른 차이 실험 |
| `04_jev_battery.py [--battery] [--wind] [--seed] [--agent jev\|rule]` | 6단계 | jev일 때 필요 | 배달 임무와 복귀 판단 |
| `05_compare.py [--rule-only]` | 7단계 | `--rule-only`면 불필요 | 8개 시나리오에서 규칙/Jev 비교표 |

## 실행 방법

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt          # typesafe-sdk (Jev 단계에서만 필요)
export TYPESAFE_API_KEY=...              # 02~05 단계 (Jev 사용 시)

python 01_rule_agent.py --map trap
python 05_compare.py --rule-only
```

참고로 `05_compare.py --rule-only` 결과는 다음과 같습니다.

```
시나리오     에이전트 결과                 걸음 배터리 안전개입
빈 격자      rule   성공                   8     -      0
벽           rule   성공                  10     -      0
함정         rule   시간 초과             72     -      0
배달-충분    rule   성공                  20    10      0
배달-부족    rule   안전 복귀 (목표 포기)  0    18      0
배달-바람1~3 rule   배터리 방전        17~19     0    0~1
```

바람 시나리오에서 규칙 에이전트가 방전되는 이유: `needs_return()`이 바람을 고려하지 않고, `SafetyFilter.must_return()`은 **목표에 들르기 전에만** 강제 복귀를 걸기 때문에 목표를 찍고 돌아오는 길에 배터리가 떨어지면 막아 주는 장치가 없습니다. Jev가 `headwind_chance`를 보고 더 일찍 복귀를 판단하는지 비교해 보는 것이 이 단계의 관전 포인트입니다.
