# HumanoidMimicGen: Data Generation for Loco-Manipulation via Whole-Body Planning

## 0. Paper Information

- Title: HumanoidMimicGen: Data Generation for Loco-Manipulation via Whole-Body Planning
- Authors: Kevin Lin, Ajay Mandlekar, Caelan Reed Garrett, Nikita Chernyadev, Yu Fang, Runyu Ding, Yuqi Xie, Justin Tran, Linxi Fan, Yuke Zhu
- Year: 2026
- First released: 2026-05-26
- Venue: arXiv preprint (리뷰에 사용한 공개본 기준)
- Paper: [arXiv:2605.27724](https://arxiv.org/abs/2605.27724)
- Code: [NVlabs/humanoidmimicgen](https://github.com/NVlabs/humanoidmimicgen)
- Project: [HumanoidMimicGen](https://humanoidmimicgen.github.io/)

---

## 1. One-line Summary

HumanoidMimicGen은 사람 시연에서 물체와 접촉하는 스킬을 추출해 새 물체 자세에 맞추고, 각 스킬을 시작할 위치까지 휴머노이드의 보행과 팔 접근 경로를 다시 계획해 전신 조작 시연을 생성한다.

---

## 2. Why this Paper?

### Problem

MimicGen에서 물체가 다른 위치에 놓이면 손의 목표 궤적을 물체 기준으로 옮길 수 있다. 휴머노이드에서는 손의 목표가 정해져도 어디에 서야 두 손이 모두 닿는지, 그곳까지 장애물을 피해서 걸을 수 있는지, 도착한 자세에서 물체를 잡을 수 있는지가 남는다.

### Motivation

접촉이 복잡한 파지·조작 구간에는 사람이 이미 보여준 동작이 있다. 반면 어느 위치에 서고 어떤 방향으로 접근해야 하는지는 새 장면에 따라 달라진다. 두 구간에 서로 다른 생성 방식을 적용하면 하나의 시연을 여러 장면에서 재사용할 수 있다.

### Main Contribution

1. 한 팔·양팔 스킬의 순서 및 동시 실행 제약을 전신 계획과 결합한 시연 생성 방법을 제안했다.
2. Unitree G1의 보행·조작 능력을 평가하는 9개 시뮬레이션 과제를 구성했다.
3. 생성 방식, 무작위화, 정책 종류를 바꿔 학습 후 성능을 비교하고 실제 G1에서 합성 시연의 추가 효과를 평가했다.

---

## 3. Key Concepts

| 개념 | 이 논문에서의 의미 |
|---|---|
| Loco-manipulation | 로봇이 작업 위치까지 이동하고 물체를 조작하는 과제. 상자를 들어 카트까지 운반하는 동작이 한 예다. |
| Object-centric skill | 물체 좌표계에 대해 표현한 조작 구간. 물체 위치와 방향이 달라지면 손의 목표 궤적도 함께 변환한다. |
| Precedence / coordination | 한 스킬이 끝나야 다음 스킬을 시작할 수 있다는 순서 제약과, 두 스킬이 함께 시작해야 한다는 협응 제약이다. |
| Whole-body planning / control | 계획기는 목표 자세와 이동 경로를 계산한다. 제어기는 실제 관절과 베이스가 명령을 추종하도록 한다. |
| Hybrid action space | 상체의 관절 목표와 하체 보행을 위한 골반 속도·높이 명령을 결합한 행동 표현이다. |
| Sim-and-real co-training | 시뮬레이션에서 생성한 시연과 실제 로봇 시연을 함께 사용해 정책을 학습한다. |

---

## 4. Method

### Overall Pipeline

원본 시연 수집 → 팔별 스킬 구간·기준 물체·협응 제약 지정 → 새 초기 상태 샘플링 → 실행할 스킬 선택 → 목표 손 자세와 전신 자세 계산 → 보행 → 팔 접근 → 변환된 스킬 실행 → 과제 성공 판정 및 시연 저장.

### Humanoid Hybrid Action Space

- 상체는 몸통·팔·손의 관절 목표를 추종한다. 하체는 평면 이동 속도, 회전 속도, 골반 높이 명령을 받는다.
- Homie의 학습된 보행 제어기가 균형과 다리의 협응을 담당한다. 시연에 기록하는 보행 명령과 제어기가 매 순간 계산하는 다리 관절 명령은 서로 다른 수준의 행동이다.

### Skill Planning

- 원본 시연에서 각 팔의 접촉 스킬에 시작·종료 시점과 기준 물체를 지정한다.
- 스킬을 노드, 선행 관계를 간선으로 표현한 DAG를 구성한다. 동시 시작 제약이 있는 두 스킬에는 필요한 선행 조건을 함께 반영한다.
- 선행 조건이 충족된 스킬을 선택한다. 양손이 상자 양옆을 잡는 구간이라면 두 손의 시작 목표를 한 전신 자세에서 동시에 만족해야 한다.

### Whole-Body Data Generation

1. 새 장면의 물체 자세로부터 각 손의 스킬 시작 자세를 계산한다. 전신 역기구학(IK)으로 해당 손 자세에 도달할 수 있는 로봇 자세를 구한다.
2. 보행에서 팔 조작으로 전환할 자세를 정하고 보행 경로를 계획한다. 후보 경로의 계획이 실패하면 다른 후보를 시도하고, 후보가 소진되면 해당 에피소드를 폐기한다.
3. 보행 제어기에는 추종 오차가 있으므로 로봇이 실제로 도착한 자세에서 팔 접근 경로를 계획한다.
4. 손이 시작 위치에 도달하면 물체 기준으로 변환한 손목 궤적을 추종한다. 손가락 관절은 원본 시연의 명령을 재생한다. 스킬 실행 후 환경의 성공 조건을 확인한다.

### Motion & Initialization Randomization

- Motion noise: 실행할 때는 원래 행동 a에 가우시안 노이즈 ε를 더한 a′ = a + ε를 적용하고, 학습 라벨에는 원래 행동 a를 저장한다. 정책은 명목 궤적 주변의 관측도 경험한다.
- Initialization noise: 로봇의 초기 베이스 자세를 변화시킨다. 같은 스킬이라도 다른 출발점에서 물체에 접근하는 시연을 얻는다.
- 연구 관점에서 중요한 차이: 원래 명령 a를 유지하는 방식과, 이탈한 상태를 보고 새 복구 행동을 계산하는 방식은 별도로 비교할 수 있다.

### Policy Learning & Deployment

시뮬레이터의 물체 자세와 계획기는 학습용 시연을 만드는 데 사용한다. 배포 시에는 학습한 정책이 카메라 관측과 로봇 상태를 바탕으로 행동을 예측하고 저수준 제어기가 실행한다. 실제 G1 실험에서는 Flow Matching 정책을 처음부터 학습했다. 여기서 FM이 생성하는 대상은 현재 관측에 조건화된 행동 시퀀스다.

---

## 5. Important Models / Datasets / Methods

| 항목 | 구성 및 역할 |
|---|---|
| G1 benchmark | robosuite와 MuJoCo 기반의 9개 과제. 바닥의 상자 들기, 버튼 누르기, 선반 밀기, 장애물 주변에서 드릴 집기 등을 포함한다. |
| DexMimicGen+ | 원래의 고정형 양팔 DexMimicGen에 보행이 필요한 구간 표시, 전신 IK, 베이스 직선 보간을 추가한 비교군. 장애물을 고려한 보행·팔 경로 계획은 생략한다. |
| Human baselines | 과제별 사람 시연 1개 또는 100개로 정책을 학습한다. |
| Generated datasets | DexMimicGen+와 HumanoidMimicGen은 과제별로 동일한 원본 시연 1개에서 각각 시연 1,000개를 생성한다. |
| Policy comparison | 같은 HumanoidMimicGen 데이터에서 VLA, Flow Matching, Diffusion Policy를 비교한다. |

---

## 6. Strengths

- 보행 오차가 팔의 시작 자세로 전파되는 문제를 실제 도착 자세에서 다시 계획하는 방식으로 처리한다.
- 같은 원본 시연과 같은 수의 합성 시연으로 DexMimicGen+와 비교해, 전신 계획을 포함한 생성 방식의 차이를 살펴볼 수 있다.
- 시뮬레이션에서는 정책과 데이터 생성 방식을 각각 바꿔 평가하고, 실제 로봇에서는 같은 FM 방식에서 합성 데이터의 추가 효과를 확인한다.

## 7. Limitations

- 팔별 스킬 구간, 선행·협응 제약, 시뮬레이션 환경, 초기 상태 분포, 성공 조건을 사람이 지정한다.
- 사용할 스킬 집합과 순서 구조가 정해져 있다. 새로운 고수준 작업 순서를 발견하거나 실패 후 새로운 스킬을 선택하는 문제는 남는다.
- 강체 물체 좌표계 변환을 사용한다. 같은 범주의 물체라도 형상이 크게 다르거나 잡아야 할 접촉점이 모호하면 같은 변환을 적용하기 어렵다.
- 실제 로봇 평가의 부분 점수는 작업을 얼마나 진행했는지 보여준다. 평균 점수만으로 충돌, 파지 실패, 운반 실패의 빈도를 각각 알 수는 없다.

## 8. Trade-offs

| 선택 | 얻는 점 | 고려할 점 |
|---|---|---|
| 전신 IK·충돌 검사·경로 계획 | 양손이 함께 닿는 자세와 장애물을 피하는 경로를 찾는다. | 장면 모델과 추가 계산이 필요하며, 계획 후보가 모두 실패하면 재시도해야 한다. |
| 보행과 팔 접근을 분리 | 보행 추종 오차를 관측한 뒤 팔 경로를 갱신할 수 있다. | 보행과 팔의 연속적인 협응 전체를 하나의 문제로 최적화하지는 않는다. |
| 동작·초기 자세 무작위화 | 다양한 상태를 학습 데이터에 포함한다. | 논문의 ablation은 학습 후 정책 성공률을 측정한다. 생성 시도 자체의 성공률 변화는 이 결과에서 추정할 수 없다. |

---

## 9. Key Findings

### Demonstration Generation Results

HumanoidMimicGen은 시뮬레이션 9개 과제에서 과제별 원본 1개로 성공 시연 1,000개씩, 총 9,000개를 생성했다. 1,000은 저장된 성공 시연 수다. 전체 생성 시도 횟수가 있어야 생성 성공률을 계산할 수 있다.

### Policy Performance in Simulation — Table 1

아래 수치는 각 데이터셋으로 학습한 정책의 과제 성공률이다.

| Task | Human ×1 | Human ×100 | DexMimicGen+ | HumanoidMimicGen |
|---|---:|---:|---:|---:|
| Box Lift Floor | 0.14 | 0.83 | 0.87 | 0.97 |
| Push Button | 0.18 | 0.82 | 0.26 | 0.92 |
| Box Lift | 0.95 | 0.95 | 0.68 | 1.00 |
| Push Shelf Forward | 0.70 | 0.90 | 0.35 | 1.00 |
| Drill Lift | 0.20 | 0.30 | 0.13 | 1.00 |
| Drill PnP | 0.08 | 0.20 | 0.13 | 0.70 |
| Box Table to Shelf | 0.04 | 0.28 | 0.17 | 0.53 |
| Pick Drill From Holder | 0.00 | 0.07 | 0.36 | 1.00 |
| Drill Lift Obstacle | 0.04 | 0.00 | 0.00 | 0.87 |
| Average | 0.26 | 0.48 | 0.33 | 0.89 |

장애물 주변의 드릴을 집는 과제에서 두 생성 방법의 차이가 특히 크다. 반면 Box Table to Shelf는 제안 방법에서도 0.53으로, 9개 과제 중 가장 낮았다.

### Ablation / Analysis — Figure 4, Appendix H

| 비교 | 조건별 평균 정책 성공률 |
|---|---|
| 데이터를 고정하고 정책 변경 | VLA 0.89 / Flow Matching 0.86 / Diffusion Policy 0.51 |
| 정책 구조·학습 예산을 고정하고 무작위화 변경 | 전체 방법 0.89 / 동작 노이즈 제거 0.49 / 초기 자세 고정 0.51 |

- 무작위화를 제거한 영향은 과제마다 달랐다. Drill Lift는 어느 쪽을 제거해도 1.00에서 0.23으로 하락했고, Box Lift Floor는 오히려 0.97에서 1.00이 됐다.
- Figure 4(a)는 각 정책의 최상 평가 체크포인트를 사용한 결과다. FM과 DP의 차이는 이 데이터와 학습 설정에서 해석해야 한다.
- Table 1의 사람 시연 1개·100개와 합성 시연 1,000개는 데이터 출처와 수량이 함께 달라진다. 합성 데이터 수량만의 효과를 분리한 실험으로 해석하기 어렵다.

### Real-World Evaluation — Figure 5, Appendix I

| Task | Real only | Sim + real | 점수 차이 |
|---|---:|---:|---:|
| ThrowBottle | 0.60 | 0.75 | +0.15 |
| BoxToCart | 0.35 | 0.60 | +0.25 |
| PickCanister | 0.50 | 0.75 | +0.25 |
| PickCanisterWithObstruction | 0.60 | 0.75 | +0.15 |
| Average | 0.51 | 0.71 | +0.20 |

- ThrowBottle과 BoxToCart는 과제당 실제 시연 30개와 합성 시연 500개를 사용했다. 두 PickCanister 변형은 실제 시연을 각각 50개씩 수집하고 합성 시연 총 1,000개와 함께 하나의 FM 정책을 학습했다.
- 실기 정책은 20개 에피소드로 평가하며 단계별 부분 점수를 부여한다. 예를 들어 BoxToCart는 상자 들기 0.50, 카트까지 걷기 0.25, 카트에 놓기 0.25다.
- 따라서 평균 0.51 → 0.71은 1점 만점의 평균 과제 점수가 0.20점 상승했다는 뜻이다. 전체 과제 성공률과 구분한다.

---

## 10. Future Work / Open Challenges

- 스킬 구간, 참조 물체와 양팔 협응 제약을 자동으로 추정할 수 있는가?
- 물체 형상이나 접촉점이 달라질 때도 파지·삽입에 필요한 기하 제약을 보존할 수 있는가?
- 실패한 rollout에서 복구 가능한 상태를 선별하고, 그 상태에서 유효한 행동을 생성할 수 있는가? 마지막 질문은 CoCoGen으로 확장하려는 연구 문제다.

## 11. My Takeaway

### What I Learned

가장 인상적인 부분은 보행이 끝난 뒤 실제 도착 자세를 다시 읽는다는 점이다. 접촉 스킬의 시작점이 조금만 달라져도 이후 파지 결과가 바뀔 수 있다. 생성 과정에서 어떤 상태를 관측하고 그 상태에서 어떤 행동을 라벨로 남기는지가 정책 학습과 직접 연결된다.

### Connection to Our Research

- xArm7 양팔에서는 보행 단계를 제외하고, VR 시연을 자유공간 접근과 접촉 조작으로 나눌 수 있다. 접근 구간의 연결 방식을 바꾸면서 파지 스킬은 고정하면 어느 구간에서 실패가 줄었는지 확인하기 쉽다.
- CoCoGen의 직접적인 비교 조건은 §4.4의 motion noise다. 같은 이탈 상태에서 원래 행동을 저장한 경우와 새로 계산한 복구 행동을 저장한 경우를 비교하면 corrective label의 추가 효과를 검증할 수 있다.
- FM은 데이터셋을 평가할 정책 후보로 둘 수 있다. 여러 스텝을 한 번에 예측한다면, 복구 행동을 적용한 뒤 실제로 관측된 후속 궤적까지 기록해야 일관된 행동 묶음을 구성할 수 있다.

### Connection to Previous Papers

| Paper | 이번 논문과의 연결 |
|---|---|
| MimicGen | 물체 기준 시연 변환을 계승하고, 손이 스킬 시작점에 도달할 수 있도록 베이스와 몸통까지 계획한다. |
| DexMimicGen | 팔별 스킬과 양팔 협응 제약을 계승한다. 본문의 직접 비교군은 보행 명령을 추가한 DexMimicGen+다. |
| SkillMimicGen | 접촉 스킬 사이를 경로 계획으로 연결한다는 공통점이 있다. HumanoidMimicGen에서는 보행 제어기의 추종 오차까지 처리한다. |
| CP-Gen | 강체 좌표 변환만으로 유지하기 어려운 접촉 관계와 물체 형상 변화라는 한계에 연결된다. |
| CCIL / IntervenGen | CCIL은 국소 동역학을 이용한 보정 라벨을, IntervenGen은 개입을 통한 복구 데이터를 다룬다. HumanoidMimicGen을 읽고 남는 질문은 생성 중 관측한 이탈을 어떻게 복구 학습에 활용할지다. |

### Next Action

- [ ] 같은 VR 원본 시연에서 직선 보간과 충돌 회피 계획만 바꿔 합성 시연의 생성 성공률을 비교한다.
- [ ] 총 학습 샘플 수와 정책을 고정하고 기본 증강, motion noise, corrective label 조건을 비교한다.
- [ ] 생성 성공률, 일반 초기 상태에서의 정책 성공률, 지정한 이탈 상태에서의 복구율을 각각 기록한다.

---

## 12. Section Notes

| Section | 다시 읽을 때 볼 내용 |
|---|---|
| Abstract / §1 Introduction | 소수 시연을 확장할 때 휴머노이드에서는 이동, 균형, 조작을 함께 다뤄야 한다. Figure 1은 원본 시연부터 정책 배포까지를 보여준다. |
| §2 Related Work | MoMaGen은 이동 조작의 계획에 카메라 가시성을 고려하고, WBCMimicGen은 이차계획법을 활용한 추종 제어에 초점을 둔다. TAMP는 작업 순서와 운동 경로를 함께 계획하지만 복잡한 접촉에는 계획 모델을 명시하기 어렵다. |
| §3 Prerequisites | 과제는 POMDP로 정의한다. 새 초기 상태에서 상태·관측·행동 시퀀스를 생성하고, 관측에서 행동을 예측하는 모방학습 정책을 학습한다. |
| §4.1–4.2 | 상체 관절 목표와 하체 보행 명령을 분리한다. 팔별 스킬을 DAG로 표현하면 선행 조건을 만족하는 한 팔 또는 양팔 스킬을 선택할 수 있다. |
| §4.3 / Figure 2 | 보행 계획 실행 → 실제 도착 자세 관측 → 팔 접근 계획 실행 → 변환된 접촉 스킬 재생의 순서를 확인한다. |
| §4.4 | 실행한 행동에는 노이즈가 들어가고 저장한 라벨에는 원래 명령이 남는다. 초기 베이스 자세의 변화는 이와 별도의 무작위화다. |
| §5 / Figure 3 | 동일한 G1에서도 베이스 이동량, 장애물, 양팔 협응 요구가 다른 9개 과제를 구성한다. |
| §6.1–6.2 / Table 1 | 같은 원본에서 생성한 두 데이터셋으로 학습한 정책을 비교한다. 장시간 작업의 예는 1,230스텝의 Push Shelf Forward다. |
| §6.3 / Figure 4 | (a)는 정책 종류를 바꾼 실험이고 (b)는 데이터 생성 시 무작위화를 제거한 실험이다. |
| §6.4 / Figure 5 | FM을 이용해 실제 시연만 학습한 경우와 합성 시연을 추가한 경우를 비교한다. |
| §7–8 | 전신 계획으로 적용 범위를 넓혔지만, 수동 주석과 고정된 스킬 구조, 강체 변환 가정이 남는다. |
| Appendix | A는 스킬 계획 예시, B–C는 의사코드와 운동 계획, E는 DexMimicGen+ 정의, G–H는 학습 설정과 수치표, I는 실기 부분 점수 기준이다. |

## 13. Questions / Discussion

1. 궤적이 어긋난 뒤에도 원래 행동이 유효한 상태와, 새 복구 행동이 필요한 상태를 어떻게 나눌 수 있을까?
2. 접촉 전 접근 오차와 접촉 후 미끄러짐에서 동일한 국소 연속성 기준을 적용할 수 있을까?
3. 같은 수의 성공 시연을 확보했을 때, 생성이 쉬운 데이터셋과 실제 정책 복구율이 높은 데이터셋은 일치할까?

## 14. References / Related Links

- [HumanoidMimicGen 논문](https://arxiv.org/abs/2605.27724) · [프로젝트 및 실험 영상](https://humanoidmimicgen.github.io/) · [공식 코드](https://github.com/NVlabs/humanoidmimicgen)
- [MimicGen](https://mimicgen.github.io/) · [DexMimicGen](https://dexmimicgen.github.io/) · [CP-Gen](https://cp-gen.github.io/)
- [Robotics Paper Review](https://github.com/koobchul/Robotics-Paper-Review/tree/main/papers)