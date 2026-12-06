# CP-Gen: Constraint-Preserving Data Generation for Visuomotor Policy Learning

## 0. Paper Information

- **Title (arXiv v1)**: Constraint-Preserving Data Generation for Visuomotor Policy Learning
- **Title (CoRL proceedings)**: Constraint-Preserving Data Generation for One-Shot Visuomotor Policy Generalization
- **Authors**: Kevin Lin, Varun Ragunath, Andrew McAlinden, Aaditya Prasad, Jimmy Wu, Yuke Zhu, Jeannette Bohg
- **Year / Venue**: 2025 · Conference on Robot Learning (CoRL 2025)
- **Paper**: [arXiv v1](https://arxiv.org/abs/2508.03944v1) · [PMLR Proceedings](https://proceedings.mlr.press/v305/lin25b.html)
- **Code / Project**: [GitHub](https://github.com/kevin-thankyou-lin/cpgen) · [Project Page](https://cp-gen.github.io/)
- **Review 기준**: 읽은 PDF에 맞춰 제목·절 번호·실험표는 arXiv v1을 기준으로 정리했다. 논문을 인용할 때는 PMLR의 최종 제목을 사용한다.

## 1. One-line Summary

> CP-Gen은 전문가 시연 하나에서 **그리퍼 또는 파지한 물체의 어느 점이, 어떤 물체를 기준으로, 어떤 경로를 따라야 하는지** 추출하고, 이 관계를 새 형상과 배치에 맞춰 재현한 시연으로 visuomotor policy를 학습한다.

## 2. Why this Paper?

### Problem

- MimicGen처럼 물체의 위치·자세 변화에 맞춰 end-effector 궤적을 이동·회전하면, 같은 물체가 다른 위치에 놓인 장면에 시연을 재사용할 수 있다.
- 물체의 **길이·폭·종횡비**가 달라지면 같은 강체 변환만으로는 조작에 중요한 지점이 맞지 않을 수 있다. 예를 들어 바늘이 길어지면 그리퍼가 같은 상대 자세에 도달해도 바늘 끝은 구멍을 빗나갈 수 있다.

### Motivation

- Threading에 필요한 정보는 **구멍을 기준으로 바늘 끝이 지나간 경로**다. 이 관계를 시연에서 추출하면 바늘의 길이나 파지 위치가 달라졌을 때 필요한 로봇 자세를 다시 계산할 수 있다.
- 형상에 대한 지식을 **데이터 생성 단계**에 사용하면, 생성한 데이터로 일반적인 시각 정책을 학습할 수 있다.

### Main Contribution

1. 전문가 시연 하나를 **keypoint-trajectory constraint**로 변환하고, 새 물체 형상과 배치에 맞는 조작 궤적을 생성했다.
2. MimicGen의 8개 시뮬레이션 과제에 형상 변화 조건을 추가해, **배치 일반화와 형상 일반화**를 구분해 평가했다.
3. 시뮬레이션에서 생성한 데이터로 학습한 정책을 실제 로봇의 4개 과제에 zero-shot으로 배포했다.

## 3. Key Concepts

| 개념 | 의미 |
| --- | --- |
| **Pose generalization** | 물체의 형상을 유지하면서 위치와 방향을 바꾼 장면에서 과제를 수행하는 능력. |
| **Geometry generalization** | 물체의 길이·폭·종횡비 등이 달라진 장면에서 과제를 수행하는 능력. 논문의 시뮬레이션 조건은 기존 pose 변화 범위에 형상 변화를 추가한다. |
| **Actor keypoint** | 스킬 중 움직임을 추적할 3차원 점. 그리퍼 끝이나 파지한 바늘 끝처럼 **움직이는 주체**의 로컬 좌표계에 지정한다. |
| **Target keypoint trajectory** | 원본 시연에서 actor keypoint가 지나간 위치를 **과제 관련 기준 물체의 좌표계**로 기록한 시계열. |
| **Keypoint-trajectory constraint** | 각 시점에서 actor keypoint가 대응하는 target 위치를 따라야 한다는 조건. 구현에서는 두 점 사이의 거리 오차를 최소화한다. |
| **Constraint-preserving transformation** | 기준 물체가 변하면 target 궤적을, 파지한 물체가 변하면 그 위의 actor keypoint를 해당 형상 변환에 맞춰 갱신하는 과정. |
| **Joint configuration optimization** | 변환된 키포인트들이 목표 경로를 따라가도록 각 시점의 관절 자세를 구하는 과정. 직전 자세와의 차이도 목적함수에 포함한다. |

## 4. Method

### 4.1 Overall Pipeline

1. 과제당 전문가 성공 시연 하나를 수집한다.
2. 시연을 자유 공간 이동 구간과 조작 스킬 구간으로 나누고, 각 스킬의 actor keypoint와 기준 물체를 지정한다.
3. 원본 시연에서 actor keypoint의 움직임을 기준 물체 좌표계로 변환해 target 궤적을 추출한다.
4. 새 장면의 물체 배치와 형상을 샘플링하고, actor keypoint와 target 궤적을 갱신한다.
5. 스킬을 수행할 관절 자세열을 최적화하고, 현재 자세에서 스킬 시작 자세까지의 이동 경로를 계획한다.
6. 시뮬레이터에서 전체 궤적을 실행한 뒤 성공 시연을 모아 Diffusion Policy를 학습한다.

### 4.2 Source Demonstration & Skill Segmentation

구간을 나누는 기준은 **그 구간을 시작점과 끝점 사이의 충돌 없는 경로로 대체해도 과제가 성공하는가**다.

| 구간 | 예시 | 새 장면에서의 처리 |
| --- | --- | --- |
| Free-space motion | 그리퍼를 와인잔 근처까지 이동 | 현재 관절 자세에서 다음 스킬 시작 자세까지 다시 계획 |
| Skill | 와인잔을 잡거나 잔의 기둥을 나선형 거치대에 끼우기 | 원본 시연에서 추출한 키포인트 궤적을 변환해 재현 |

**One-shot의 단위는 원본 시연 수다.** 사람은 스킬 경계와 키포인트를 지정하고, 각 궤적을 어느 물체 기준으로 표현할지 정한다. 키포인트가 매 시점 지나야 할 위치는 원본 시연에서 계산한다. 데이터 생성에는 시뮬레이션 환경과 과제별 성공 판정기도 사용한다.

### 4.3 Keypoint-Trajectory Constraint Extraction

$A$를 actor 좌표계, $O$를 기준 물체 좌표계, $W$를 세계 좌표계라고 하자. ${}^{B}T_C$는 $C$ 좌표를 $B$ 좌표로 변환한다. 원본 시연의 시점 $t$에서 actor의 $i$번째 점을 기준 물체 좌표로 표현하면 다음과 같다.

$$
{}^{O}k_i(t)
=
{}^{O}T_W(t)\,{}^{W}T_A(t)\,{}^{A}k_i
$$

이를 스킬 전체 시점에 적용하면 각 키포인트의 target 궤적을 얻는다. **같은 과제에서도 스킬에 따라 actor와 기준 물체가 달라진다.**

| Wine Glass Spiral Hanging | Actor keypoint | 기준 물체 | 추출되는 관계 |
| --- | --- | --- | --- |
| 잔 잡기 | 그리퍼 끝의 점 | 와인잔 | 잔을 기준으로 그리퍼가 접근하는 경로 |
| 잔 끼우기 | 파지한 잔의 기둥 위 점 | 나선형 거치대 | 거치대를 기준으로 잔의 기둥이 통과하는 경로 |

### 4.4 Object Pose & Geometry Transformation

- **기준 물체의 형상 변화**: 기준 물체의 로컬 형상 변환 $X_O$를 해당 물체에 기록된 target 궤적 전체에 적용한다.
- **파지 물체의 형상 변화**: actor가 파지 물체 위의 점이면, 그 물체의 형상 변환 $X_A$를 actor keypoint에도 적용한다.
- **기준 물체의 배치 변화**: 변환된 target 궤적에 새 물체의 pose를 적용해 세계 좌표계의 목표 위치를 얻는다.

예를 들어 **바늘만 길어지면** 바늘 좌표계에서 바늘 끝의 위치가 바뀐다. **구멍을 지지하는 구조물만 이동하면** 세계 좌표계에서 목표 경로의 위치가 바뀐다. 두 변화가 함께 발생하면 양쪽을 각각 갱신한 뒤 로봇 자세를 계산한다.

### 4.5 Robot Joint Configuration Optimization

각 시점의 최적화 변수는 로봇의 관절 자세 $q$다. 변환한 actor keypoint를 $k'_{A,i}$, 세계 좌표계의 목표점을 $p^{W}_{i,t}$라고 쓰면 논문의 Eq. (2)는 다음과 같다.

$$
q_t^* =
\arg\min_q
\sum_{i=1}^{N}
\left\|f_{\mathrm{FK}}(q,k'_{A,i})-p^{W}_{i,t}\right\|_2^2
+
\lambda\left\|q-q_{t-1}^*\right\|_2^2
$$

| 항목 | 역할 |
| --- | --- |
| $f_{\mathrm{FK}}(q,k'_{A,i})$ | 순기구학으로 계산한 actor keypoint의 세계 좌표. 파지 중에는 그리퍼와 파지 물체 사이의 상대 변환이 고정되어 있다고 가정한다. |
| 첫 번째 항 | 실제 키포인트와 목표점 사이의 추적 오차를 줄인다. 키포인트 제약은 제곱오차 형태의 **soft constraint**로 구현한다. |
| 두 번째 항 | 연속 시점 사이의 관절 자세 변화에 비용을 부과한다. $\lambda$가 클수록 이전 자세와의 유사성을 더 중시한다. |
| Solver | 각 시점에서 SciPy의 **L-BFGS-B**로 푼다. |
| 실패 처리 | 최종 시연의 채택 여부는 시뮬레이션 실행 후 과제 성공 판정기로 결정한다. 본문은 최적화 미수렴 시의 재시도 횟수나 별도 대체 전략을 명시하지 않는다. |

### 4.6 Motion Planning & Demonstration Generation

- 스킬의 관절 자세열 $[q_1^*,\ldots,q_H^*]$을 구한 뒤, **현재 관절 자세에서 $q_1^*$까지** 충돌 없는 경로를 계획한다. 충돌 형상은 시뮬레이터에서 가져온다.
- 계획한 이동 구간과 최적화한 스킬 구간을 연결하고, end-effector pose action space에서 IK controller로 궤적을 추종한다.
- 전체 과제를 실행한 뒤 성공 판정기를 통과한 시연을 정책 학습에 사용한다. 따라서 **키포인트를 잘 추적했는지**와 **실제 조작이 성공했는지**는 별도로 평가할 수 있다.

### 4.7 Visuomotor Policy Learning & Deployment

| 항목 | 설정 |
| --- | --- |
| 학습 알고리즘 | Diffusion Policy, DDPM variant |
| 학습 데이터 | 시뮬레이션 비교에서 각 방법·과제별 성공 시연 1,000개 |
| 정책 입력 | End-effector pose, gripper width, 외부 카메라와 손목 카메라의 시각 관측 |
| 시뮬레이션 시각 입력 | RGB 또는 depth + segmentation masks (D+S) |
| 실로봇 시각 입력 | 외부 카메라는 depth + segmentation masks, 손목 카메라는 segmentation masks |
| 행동 표현 | End-effector pose와 gripper action |
| 배포 | 학습한 closed-loop 정책이 현재 관측으로 행동을 예측한다. 키포인트 주석·형상 변환·궤적 최적화는 학습 시연을 생성하는 단계에서 사용한다. |

## 5. Important Models / Datasets / Methods

| 항목 | 논문에서의 역할 |
| --- | --- |
| **MimicGen benchmark** | 단일 Franka Panda 기반 8개 과제. 기존 D1 배치를 따르는 Pose Only와 형상 변화를 추가한 Geometry 조건을 구성한다. |
| **MimicGen baseline** | 물체 기준으로 구간을 강체 변환하고 선형 보간으로 연결한다. 논문 비교에서는 인간 시연 10개로 과제당 성공 시연 1,000개를 생성한다. |
| **DemoGen baseline** | 원래 DemoGen은 행동 합성과 3D point cloud 편집을 사용한다. CP-Gen 논문은 물리 시뮬레이션을 사용하도록 재구현해 비교한다. |
| **Diffusion Policy** | 각 생성 방법의 데이터로 학습하는 공통 정책. 데이터 생성 방법에 따른 정책 성능 차이를 측정한다. |
| **Digital twin** | 실로봇 4개 과제를 시뮬레이션으로 구성하고, 각 과제의 원본 시연 하나에서 학습 데이터를 생성한다. |

## 6. Strengths

- **조작 의도를 물체 간 관계로 표현한다.** Threading에서는 종단효과기의 자세보다 바늘 끝과 구멍의 정렬이 성공에 더 직접적으로 연결된다. CP-Gen은 이 관계를 목적함수에 넣을 수 있다.
- **형상 변환의 효과를 비교할 대조군이 있다.** 시뮬레이터용 DemoGen은 Pose Only에서 CP-Gen과 비슷한 성능을 보인다. 형상을 바꾸면 두 방법의 격차가 커져 어떤 조건에서 키포인트 변환이 유용한지 드러난다.
- **생성기와 학습 정책을 각각 평가한다.** 생성 시도 중 성공한 비율과, 성공 시연으로 학습한 정책의 rollout 성공률을 따로 보고한다.
- **실제 로봇에서 적용 범위를 검증했다.** 다단계 서랍 조작부터 나선형 경로를 따라야 하는 삽입까지 평가했다.

## 7. Limitations

- **수동 주석과 환경 구축이 필요하다.** 스킬 경계, 키포인트, 시뮬레이션 환경, 성공 판정기를 준비해야 한다. 실제 과제에서는 digital twin도 수동으로 구성했다.
- **원본과 새 물체 사이의 형상 대응이 필요하다.** 축별 스케일을 알고 있는 물체에는 변환을 적용하기 쉽다. 사각 손잡이 머그의 시연을 특정 원형 손잡이 머그에 옮기려면 두 형상 사이의 대응을 추가로 구해야 한다.
- **스킬 순서와 파지 관계에 가정이 있다.** 원본의 스킬 순서를 유지하고, 파지한 물체와 그리퍼의 상대 자세가 고정된다고 본다. 물체가 미끄러지거나 재파지가 필요한 상황은 이 표현으로 다루기 어렵다.
- **실험 범위는 단일 팔이다.** 양팔 작업에는 두 팔의 시간 동기화, 상대 자세, 동시에 접촉하는 물체에 대한 제약이 추가된다.
- **실패 후 복귀는 별도 검증이 필요하다.** 논문은 생성한 실패 시연을 걸러내며, 동일한 외란을 준 뒤 복귀하는 비율을 보고하지 않는다.

## 8. Trade-offs

| 선택 | 얻는 점 | 비용 또는 관찰된 한계 |
| --- | --- | --- |
| 인간 시연 1개 + 구조화된 주석 | 같은 조작을 여러 배치와 형상에서 다시 시연하는 부담 감소 | 스킬마다 actor와 기준 물체를 정해야 함 |
| 기구학 최적화 + 물리 실행 | 중요한 점의 경로를 명시하고 실제 과제 성공까지 확인 가능 | 시뮬레이터, 물체 형상, 성공 판정기 필요 |
| 다양한 형상으로 학습 | 새로운 형상에서 정책 성공률 향상 | 고정 형상에서 평가하면 해당 분포에 특화한 정책이 더 높은 성능을 보임 |
| 성공 시연만 채택 | 성공 행동으로 구성된 모방학습 데이터 확보 | 실패 직전의 이탈 상태와 복구 기회를 학습에 활용하려면 추가 설계 필요 |

## 9. Key Findings

### 9.1 Demonstration Generation Results

**Table 3(a)**는 정책 학습 전, **생성 시도 중 과제를 끝까지 성공한 비율**이다. 8개 과제에서 과제별로 50회 생성 시도를 수행했다.

| 생성 방법 | Pose Only | Geometry |
| --- | ---: | ---: |
| MimicGen | 58% | 23% |
| **CP-Gen** | **89%** | **62%** |

- 형상 변화 조건에서 CP-Gen은 MimicGen보다 **39%p** 더 자주 성공 시연을 생성했다.
- CP-Gen에서도 형상을 바꾸면 생성 성공률이 89%에서 62%로 낮아진다. 키포인트 제약을 적용한 뒤에도 실행 결과를 확인해야 하는 이유다.

### 9.2 Pose & Geometry Generalization

**Table 1**은 생성한 데이터로 학습한 **정책의 과제 성공률**이다. 과제별 best checkpoint를 3개 평가 seed에서 각각 50회 실행했다.

| 평가 조건 | 입력 | MimicGen | DemoGen¹ | CP-Gen |
| --- | --- | ---: | ---: | ---: |
| Pose Only | RGB | 67% | 87% | **88%** |
| Pose Only | D+S | 59% | **82%** | **82%** |
| Geometry | RGB | 35% | 44% | **73%** |
| Geometry | D+S | 39% | 36% | **67%** |

¹ CP-Gen 저자들이 물리 시뮬레이션을 사용하도록 구현한 DemoGen.

- **Pose Only**에서 두 입력 방식의 평균은 CP-Gen **85%**, DemoGen **84.5%**, MimicGen **63%**다. 이 조건에서는 CP-Gen과 DemoGen의 동작이 유사하다.
- **Geometry**에서는 CP-Gen **70%**, DemoGen **40%**, MimicGen **37%**다. 형상을 바꿨을 때 CP-Gen과 DemoGen의 차이가 **30%p**로 커진다.
- **Threading이 차이를 잘 보여준다.** 형상을 바꾼 RGB 조건에서 CP-Gen은 **79%**, DemoGen은 **11%**, MimicGen은 **10%**였다. CP-Gen은 현재 파지 상태에서 바늘 끝이 구멍을 통과하도록 손의 궤적을 다시 계산한다.

### 9.3 Real-Robot & Zero-Shot Sim-to-Real Results

과제별 digital twin에서 전문가 시연 하나로 성공 시연 1,000개를 생성하고 정책을 학습했다. 실제 평가는 과제당 새로운 물체 형상 두 가지에서 수행했다.

| 실제 과제 | 평가하는 조작 | MimicGen | CP-Gen |
| --- | --- | ---: | ---: |
| Mug Cleanup | 서랍 열기 → 머그 넣기 → 서랍 닫기 | 20% | **80%** |
| Hammer Cleanup | 작은 망치를 파지해 서랍에 넣고 닫기 | 0% | **80%** |
| Mug Hanging | 머그 손잡이의 구멍을 고리에 끼우기 | 80% | **100%** |
| Wine Glass Spiral Hanging | 잔의 기둥을 나선형 거치대에 통과시키기 | 60% | **70%** |
| **평균 (Table 2, 반올림)** | | **40%** | **83%** |

- 가장 큰 차이는 **Hammer Cleanup의 80%p**였다. 반면 Wine Glass Spiral Hanging에서는 두 방법의 차이가 **10%p**였다.
- 논문은 Cleanup 과제에서 서랍을 열 때의 정렬 오차를, Hanging 과제에서 삽입에 불리한 파지 위치를 주요 실패 사례로 설명한다.

### 9.4 Ablation — 학습 데이터에 형상 다양성을 넣으면 항상 좋은가?

**Table 3(b)**는 CP-Gen 내에서 학습 데이터의 형상 다양성을 바꾼 결과다.

| 학습 데이터 | Pose 평가 | Geometry 평가 |
| --- | ---: | ---: |
| Pose 변화로 학습 | **88%** | 45% |
| Pose + Geometry 변화로 학습 | 72% | **73%** |

형상 다양성을 추가하면 새로운 형상에서의 성공률이 **45% → 73%**로 올랐다. 반면 Pose 평가에서는 **88% → 72%**로 낮아졌다. 데이터 다양성의 효과를 판단하려면 실제로 일반화하려는 평가 분포를 먼저 정해야 한다.

## 10. Future Work / Open Challenges

- **키포인트 추출 자동화**: VLM이나 task-specific detector가 스킬에 필요한 actor keypoint와 기준 물체를 찾을 수 있는가?
- **물체 인스턴스 간 대응 추정**: 알려진 스케일 변환을 넘어, 서로 다른 손잡이 형상처럼 직접 대응시키기 어려운 구조에 시연을 옮길 수 있는가?
- **스킬 순서의 일반화**: 새 장면에서 우회·재파지·순서 변경이 필요할 때 task-level planning과 결합할 수 있는가?
- **실패 구간의 활용 — 내 연구 질문**: 성공 판정기에서 탈락한 rollout 중, 어느 이탈 상태에 신뢰할 수 있는 복귀 행동을 부여할 수 있는가?

## 11. My Takeaway

### What I Learned

이 논문을 읽기 전에는 시연 증강을 주로 **“새 물체 위치에 맞춰 로봇 궤적을 어떻게 옮길까?”**라는 문제로 봤다. CP-Gen에서 가져갈 아이디어는 한 단계 앞에 있다. **“이 스킬이 성공하려면 어느 점이 무엇을 기준으로 움직여야 하는가?”**를 먼저 정하면, 로봇 궤적은 그 관계를 만족하도록 새로 계산할 수 있다.

가장 기억할 예시는 **Threading의 바늘 끝**이다. 사람 시연에서 재사용할 정보는 그때의 손목 자세뿐 아니라 **구멍 기준으로 바늘 끝이 통과한 경로**다. 이 표현을 선택한 결과가 Geometry 조건에서의 성능 차이로 이어졌다.

### Connection to Our Research

**CP-Gen과 내 연구는 적은 인간 시연을 출발점으로 삼고, 생성 데이터가 유효할 조건을 명시한다는 점에서 연결된다.** CP-Gen은 기하학적 관계를 보존해 새 장면의 성공 궤적을 만든다. 내가 검증하고 싶은 것은 그 궤적에서 벗어난 상태에도 학습에 쓸 수 있는 교정 행동을 부여할 수 있는지다.

| 구분 | CP-Gen에서 확인한 것 | 내 연구에서 검증할 것 |
| --- | --- | --- |
| 인간 시연 예산 | 과제당 원본 시연 1개와 추가 주석으로 학습 데이터 생성 | 동일한 VR 시연 예산에서 실패·이탈 상태를 활용하는 효과 |
| 생성 단위 | 새 물체 형상·배치에서 실행한 전체 시연 | 성공 궤적에 추가할 교정용 상태–행동 쌍 |
| 판단 근거 | actor keypoint와 target 궤적 사이의 기하학적 오차 | 후보 행동의 예상 복귀 오차와 국소 동역학 모델의 신뢰도 |
| 최종 평가 | 새로운 배치·형상에서의 과제 성공률 | 동일 외란 후의 복귀율과 복귀 이후 최종 과제 성공률 |

**CP-Gen의 smoothness와 CCIL의 Lipschitz continuity는 구분해야 한다.** CP-Gen의 $\|q-q_{t-1}^*\|^2$는 연속한 두 관절 자세가 급격히 달라질 때 비용을 준다. CCIL에서 관심을 두는 대상은 **초기 상태나 행동이 조금 변했을 때 다음 상태가 얼마나 달라지는가**다. 관절 궤적이 매끄러워도 접촉 직전에 물체를 조금 옮기면 다음 순간에 접촉이 생기거나 사라질 수 있다. 이 차이가 내 연구에서 접촉 전후를 나눠 볼 이유다.

> **연구 가설**: 소수의 인간 시연에서 생성한 성공 궤적에 이탈 상태의 교정 데이터를 추가하면, 새로운 조건에서 과제 성공률이 높아질 것이다.
>
> **첫 번째 검증 가설**: 동일한 원본 시연·교정 후보·학습 데이터 수에서, 국소 동역학의 신뢰도를 기준으로 교정 라벨을 선별한 정책이 무작위 선별 정책보다 외란 후 더 자주 복귀할 것이다.

### Connection to Previous Papers

| 논문 | CP-Gen과 연결해서 기억할 점 |
| --- | --- |
| **MimicGen** | 공통점은 시연 구간을 물체 기준으로 재사용한다는 점이다. CP-Gen은 파지한 물체 위의 점과 기준 물체의 궤적을 각각 변환해 형상 변화까지 다룬다. |
| **SkillMimicGen** | 두 방법 모두 자유 이동을 motion planning으로 연결한다. SkillMimicGen의 HSP는 배포 때도 planner와 학습한 스킬을 번갈아 사용한다. CP-Gen은 생성한 전체 시연으로 closed-loop visuomotor policy를 학습한다. |
| **CCIL** | CP-Gen은 새 장면에서 따라갈 참조 궤적을 제공한다. CCIL은 시연 주변 상태에서 전문가 상태 근처로 돌아가는 교정 라벨을 만드는 근거를 제공한다. 두 방법의 연결점은 **합성한 참조 궤적 주변에서 어느 라벨을 믿을 수 있는가**다. |
| **IntervenGen** | 정책 실행 중 사람의 개입으로 얻은 복구 경험을 활용한다. 내 연구와 비교할 때는 **초기 물체 조건의 일반화**, **실행 중 이탈에서의 복귀**, **추가 인간 개입량**을 따로 기록해야 한다. |
| **DemoGen** | 원본 DemoGen은 행동과 point cloud 관측을 합성한다. CP-Gen은 변환한 장면에서 물리 실행으로 관측과 성공 여부를 얻는다. Table 1의 비교 대상은 시뮬레이터를 사용하도록 수정한 DemoGen이다. |

### Next Action

- [ ] **첫 과제는 단일 팔 정렬로 시작한다.** VR 성공 시연 하나를 수집하고, 파지 물체의 끝점을 actor keypoint, 정렬 대상의 좌표계를 기준 프레임으로 표시한다.
- [ ] 동일한 초기 배치에서 **물체 길이만 바꾼 조건**을 만들어, end-effector 궤적 재생과 키포인트 재정렬의 차이를 확인한다.
- [ ] 같은 크기의 교란을 **접촉 전 / 첫 접촉 직후**에 각각 주고, 후보 교정 행동이 실제 정렬 오차를 줄이는지 MuJoCo에서 확인한다. 형상별·접촉 구간별로 예측 오차와 실제 복귀 여부를 기록한다.
- [ ] 정책 비교는 **성공 시연만 / 성공 시연 + 무작위 교정 라벨 / 성공 시연 + 신뢰도 기반 교정 라벨**로 구성한다. 뒤의 두 조건은 교정 샘플 수와 시뮬레이터 사용 예산을 맞춘다.
- [ ] **생성 성공률**은 성공 시연 수/생성 시도 수, **복귀율**은 정해진 시간 안에 허용 오차로 돌아온 횟수/외란 시도 수, **최종 성공률**은 과제 완료 횟수/평가 rollout 수로 구분한다.

## 12. Section Notes

| 원문 위치 | 다시 볼 내용 |
| --- | --- |
| **Abstract / §1 Introduction** | 한 번의 시연에서 새 형상으로 일반화하려면 어떤 관계를 보존해야 하는지 제시한다. Fig. 1의 와인잔 과제는 한 시연 안에서도 기준 물체가 바뀐다는 것을 보여준다. |
| **§2 Related Work** | 물체 pose에 대한 SE(3) 변환, 정책 구조에 넣는 equivariance, 데이터 생성 단계에 넣는 기하학적 구조의 차이. |
| **§3 Problem Setting** | 입력은 시연 하나와 스킬별 주석이다. 관측·행동 정의와 수동 actor keypoint 가정을 확인할 부분. |
| **§4.1 Constraint Extraction** | Eq. (1). Actor 로컬 좌표의 점을 기준 물체 좌표계로 옮겨 시간에 따른 target 궤적을 추출한다. |
| **§4.2 Skill Segment Adaptation** | Eq. (2). Actor와 target의 형상을 각각 갱신한 뒤, 세계 좌표계에서 두 점 사이 오차를 최소화한다. |
| **§4.3 Motion Planning** | 다음 스킬의 첫 관절 자세가 planner의 목표다. 스킬 내부 궤적과 스킬 사이 연결 경로를 어떻게 구분하는지 확인할 부분. |
| **§5.1 Simulation** | Table 1. Pose Only에서 비슷했던 CP-Gen과 DemoGen이 Geometry 조건에서 갈라진다. Threading의 차이가 대표적이다. |
| **§5.2 Real World** | Table 2. Digital twin에서 학습한 정책을 실제 4개 과제에서 평가한다. 카메라별 입력 구성이 다르다. |
| **§5.3 Ablations** | Table 3(a)는 **시연 생성 성공률**, 3(b)는 **학습 분포와 평가 분포 조합에 따른 정책 성공률**이다. |
| **§6 Limitations** | 수동 주석, 고정 스킬 순서, 단일 팔 검증, 서로 다른 물체 인스턴스 간 형상 대응의 한계. |

## 13. Questions / Discussion

1. **키포인트 하나면 정렬을 충분히 표현할 수 있는가?** 한 점의 위치를 맞춰도 물체 방향은 달라질 수 있다. 내 과제에서 끝점 하나로 충분한지, 축 방향까지 표현할 점이 필요한지 확인하고 싶다.
2. **시연 하나가 제공하지 않는 정보는 무엇인가?** 성공 궤적에서 본 상태만으로 그 주변의 접촉 동역학까지 추정하기는 어렵다. 시뮬레이터에서 추가로 수집한 전이 수를 인간 시연 수와 별도로 기록해야 한다.
3. **교정 라벨의 신뢰도는 단순한 거리 기준보다 유용한가?** 기준 궤적에서 같은 거리만큼 벗어난 상태를 비교했을 때도 동역학 기반 점수가 실제 복귀 성공 여부를 구분하는지 확인할 필요가 있다.
4. **기준 궤적 복귀가 실제 과제 성공으로 이어지는가?** 그리퍼가 원래 경로에 돌아와도 물체가 이미 밀렸다면 조작은 실패할 수 있다. 복귀 판정에는 물체 상대 자세를 포함하고, 최종 과제 성공까지 추적해야 한다.

## 14. References / Related Links

- **CP-Gen** · [arXiv v1 본문](https://arxiv.org/html/2508.03944v1) · [CoRL Proceedings](https://proceedings.mlr.press/v305/lin25b.html) · [프로젝트 및 과제 영상](https://cp-gen.github.io/) · [코드](https://github.com/kevin-thankyou-lin/cpgen)
- **MimicGen** · [Project Page](https://mimicgen.github.io/)
- **SkillMimicGen** · [Project Page](https://skillgen.github.io/) · [Paper](https://arxiv.org/abs/2410.18907)
- **CCIL** · [Paper](https://arxiv.org/abs/2310.12972) · [Project Page](https://personalrobotics.cs.washington.edu/CCIL/)
- **Diffusion Policy** · [Project Page](https://diffusion-policy.cs.columbia.edu/)