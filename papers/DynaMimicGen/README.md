# DynaMimicGen: A Data Generation Framework for Robot Learning of Dynamic Tasks

## 0. Paper Information

- Title: DynaMimicGen: A Data Generation Framework for Robot Learning of Dynamic Tasks
- Authors: Vincenzo Pomponi, Paolo Franceschi, Stefano Baraldo, Oliver Avram, Loris Roveda, Luca Maria Gambardella, Anna Valente
- Year: 2026 (arXiv 최초 공개 2025-11-20)
- Venue: IEEE Robotics and Automation Letters (RA-L)
- Paper: [IEEE](https://doi.org/10.1109/LRA.2026.3703978) · [arXiv v1](https://arxiv.org/abs/2511.16223v1)
- Code: [automation-robotics-machines/DynaMimicGen](https://github.com/automation-robotics-machines/DynaMimicGen)
- Project: [DynaMimicGen Project Page](https://automation-robotics-machines.github.io/dynamimicgen.github.io/)
- Note: 저자 순서는 RA-L 출판본 기준이다. 아래 절 번호, 표 번호, 실험 수치는 읽은 arXiv v1 기준이다.

## 1. One-line Summary

> DynaMimicGen(D-MG)은 정적 장면에서 수집한 인간 시연 1~2개를 물체 중심 서브태스크로 나누고, 실행 중 관측한 물체 자세에 맞춰 DMP의 목표를 갱신해 움직이는 물체에도 대응하는 모방학습 데이터를 생성한다.

## 2. Why this Paper?

### Problem

MimicGen은 원본 시연을 물체 기준으로 변환해 새로운 초기 배치에서 재사용한다. 컵이 처음부터 오른쪽에 있다면 그 위치에 맞춰 잡기 구간을 변환할 수 있다. 그런데 그리퍼가 접근하는 도중 컵이 오른쪽으로 밀리면, 구간 시작 때 계산한 목표는 이미 손잡이에서 벗어나 있다.

### Motivation

컵 잡기 시연에서 재사용할 정보는 두 가지다.

1. 손잡이를 어느 위치와 방향에서 잡았는가?
2. 그 잡기 자세까지 손을 어떻게 움직였는가?

첫 번째는 물체 기준 상대 자세로 저장할 수 있다. 두 번째는 Dynamic Movement Primitive(DMP)로 표현할 수 있다. 이 둘을 결합하면 컵이 이동해도 잡기 자세와 접근 동작을 새 목표에 맞춰 다시 구성할 수 있다.

### Main Contribution

- 정적 장면에서 수집한 소수 시연으로 새로운 초기 배치와 실행 중 물체 이동을 모두 반영한 시연을 생성한다.
- 목표 물체에 의도적인 교란을 가하고, 로봇이 새 목표로 접근해 과제를 완료한 궤적을 학습 데이터로 수집한다.
- 생성기 자체의 성공률과 생성 데이터로 학습한 BC-RNN·Diffusion Policy의 성공률을 구분해 평가한다.

## 3. Key Concepts

| 개념 | 이 논문에서의 의미 |
| --- | --- |
| Source demonstration | 기본 초기 분포 D0에서 사람이 원격조작으로 수집한 원본 시연 |
| Object-centric subtask | 한 기준 물체에 대해 정의한 연속 동작 구간. 컵 잡기의 기준은 컵이고, 컵을 서랍에 넣을 때의 기준은 서랍이다. |
| Cartesian trajectory | 월드 좌표계에서 표현한 end-effector(EE) 목표 위치와 방향의 시퀀스 |
| Dynamic Movement Primitive | 목표로 수렴하는 기본 움직임에 시연에서 학습한 forcing term을 더해 궤적의 형태를 표현하는 모델 |
| Goal adaptation | 현재 물체 자세와 원본의 상대 잡기 자세를 결합해 EE의 목표를 갱신하는 과정 |
| Data Generation Rate (DGR) | 전체 시연 생성 시도 중 과제를 끝까지 성공해 데이터로 채택된 비율 |
| Policy success rate | 생성 데이터로 학습한 정책을 환경에서 실행했을 때 과제를 완료한 비율 |
| Dyna-Q와의 관계 | D-MG의 DMP는 동작 궤적을 생성한다. Dyna-Q는 환경 모델이 생성한 경험으로 가치함수를 갱신하는 강화학습 방법이다. |

## 4. Method

### Overall Pipeline

원본 시연 수집 → 물체 기준 구간 분할 → 원본 선택 및 구간별 DMP 적합 → 새 장면에서 목표 계산 → 실행 중 목표 갱신 → 성공 시연 저장 → 모방학습 정책 훈련.

### Source Demonstration & Subtask Segmentation

MugCleanup을 예로 들면 다음과 같다.

| 순서 | 서브태스크 | 기준 물체 |
| --- | --- | --- |
| 1 | 서랍 열기 | 서랍 |
| 2 | 컵 잡기 | 컵 |
| 3 | 컵을 서랍 안에 놓기 | 서랍 |
| 4 | 서랍 닫기 | 서랍 |

서브태스크 순서와 기준 물체는 미리 정한다. 시뮬레이션에서는 로봇·물체 상태로 서랍 열림, 컵 잡기, 컵 놓기 같은 완료 사건을 검출해 구간 경계를 찾는다. 실환경에서 이런 신호를 얻기 어려우면 소수의 원본 시연에 경계를 수동으로 표시할 수 있다.

### DMP Fitting

한 위치 축에서 DMP는 다음과 같이 가속도를 생성한다.

$$
\ddot y(t)=\alpha_y\bigl[\beta_y(g-y(t))-\dot y(t)\bigr]+f(x).
$$

- $g$는 해당 구간의 목표 위치다. 첫 항은 현재 위치와 속도에 따라 목표에 접근하는 기본 가속도를 만든다.
- $x$는 동작의 진행 단계를 나타낸다. $f(x)$는 해당 단계에서 시연의 움직임을 재현하기 위해 더할 가속도다.
- 시연의 위치·속도·가속도를 식에 대입하면 각 시점에 필요했던 추가 가속도 $f_d(t)$를 역산할 수 있다.

$$
f_d(t)=\ddot y_d(t)-\alpha_y\bigl[\beta_y(g-y_d(t))-\dot y_d(t)\bigr].
$$

Locally Weighted Regression(LWR)은 이 $f_d(t)$를 근사한다. Gaussian kernel $\Psi_i$는 어느 시점의 오차를 크게 반영할지 정하고, $\omega_i$는 그 구간의 움직임을 설명하도록 학습하는 회귀계수다. 새 장면에서는 $\omega_i$를 재사용하면서 시작점과 목표점을 바꾼다.

> 수식 메모: arXiv v1 식 (6)은 본문에서 locally weighted quadratic error라고 설명하지만 인쇄된 식에는 잔차의 제곱이 빠져 있다. 가중최소제곱으로 읽으면 각 커널이 크게 반응하는 구간의 제곱오차를 줄이는 문제다.

### Trajectory Adaptation in Dynamic Scenes

원본 시연에서 보존하는 값은 서브태스크 마지막의 ‘물체에서 본 EE 목표 자세’다. $T^A_B$를 좌표계 $B$의 자세를 $A$에서 표현한 변환이라고 하면 다음과 같다.

$$
T^{obj}_{goal}
=
(T^{world}_{obj,src})^{-1}T^{world}_{goal,src}.
$$

새 장면에서는 현재 관측한 물체 자세를 곱해 월드 기준 목표를 갱신한다.

$$
T^{world}_{goal,t}
=
T^{world}_{obj,t}\,T^{obj}_{goal}.
$$

예를 들어 컵이 오른쪽으로 밀리면 그리퍼의 목표도 오른쪽으로 이동한다. 컵이 제자리에서 회전하면 손잡이 위치의 오프셋과 목표 방향도 함께 회전한다. DMP는 이렇게 바뀐 목표에 맞춰 시연에서 학습한 접근 패턴을 적용한다.

### Demonstration Execution & Filtering

- 매 시점 갱신된 EE 목표 자세와 원본의 해당 시점 gripper action을 짝지어 컨트롤러에 전달한다.
- 모든 서브태스크가 끝난 뒤 환경의 과제 성공 조건을 확인한다.
- 성공 rollout만 저장한다. 시뮬레이션에서는 각 과제 변형에서 성공 시연 1,000개를 얻을 때까지 생성을 반복한다.

### Policy Learning & Deployment

DMP는 시연을 만들 때 사용한다. 배포할 때 행동을 출력하는 것은 생성 데이터로 학습한 BC-RNN 또는 Diffusion Policy다.

이미지 기반 정책은 전방·손목 카메라의 RGB 영상과 로봇 상태를 사용한다. 저차원 정책은 로봇 상태에 더해 물체 자세를 직접 입력받는다. MG와 비교할 때는 MG의 delta 명령을 시뮬레이터에서 재실행하고 실제 도달한 EE 자세를 기록해 절대 자세 표현을 맞췄다.

## 5. Important Models / Datasets / Methods

| 항목 | 실험 설정 |
| --- | --- |
| Stack | 블록을 잡아 다른 블록 위에 쌓는 기본 조작 |
| Square | 사각 너트를 잡아 peg에 정렬하고 끼우는 접촉 작업 |
| MugCleanup | 서랍 열기, 컵 잡기, 컵 넣기, 서랍 닫기로 이어지는 장기 과제 |
| D0 / D1 / D2 | 초기 배치 분포. Square D0는 너트를 무작위 배치하고, D1은 peg 위치까지 변화시키며, D2는 두 물체의 배치 영역을 넓힌다. D2 결과는 Square에만 있다. |
| Dynamic perturbation | Pick 구간 실행 중 목표 물체의 위치를 무작위로 이동시킨다. 초기 분포 D0/D1/D2와 별개의 실험 조건이다. |
| Source demonstrations | 정책 비교에서 D-MG는 Stack·MugCleanup에 원본 1개, Square에 2개를 사용한다. MG 비교 설정은 원본 10개다. |
| BC-RNN | 생성 시연 1,000개 전체, 600 epochs. robomimic 기본 구성을 따르며 저차원 BC의 학습률은 $10^{-4}$에서 $10^{-3}$으로 높인다. |
| Diffusion Policy | 생성 시연 중 무작위로 선택한 200개, 2,000 epochs. 초기 학습률 $10^{-4}$, warm-up 500 steps. |
| Simulation evaluation | 학습 시드 3개. 체크포인트마다 50회 실행하고, 각 학습 run에서 가장 높은 성공률을 기록한 체크포인트를 사용한다. |

600과 2,000은 저자들이 사용한 알고리즘별 학습 예산이다. 최적 epoch를 찾는 비교 실험은 제시하지 않는다. BC와 DP는 사용한 시연 수도 다르므로, 생성 방법의 효과는 같은 정책 안에서 D-MG 데이터와 MG 데이터를 비교해 읽는다.

## 6. Strengths

- 동적 장면을 사람이 반복 시연할 필요가 없다. 정적 시연에서 출발해 물체가 이동한 이후 접근 동작까지 생성한다.
- 물체 기준 최종 자세와 접근 과정의 모양을 따로 표현하므로, 새 장면에서 무엇을 보존하고 무엇을 갱신하는지 해석하기 쉽다.
- 교란을 끈 ablation, 두 정책 구조, 두 관측 방식, 실로봇 결과를 제시해 생성 성공과 정책 학습 효과를 따로 살펴볼 수 있다.

## 7. Limitations

- 생성 중 매 시점 기준 물체의 자세가 필요하다. 실로봇에 사용한 ArUco marker는 가림, 조명, 카메라 보정 오차의 영향을 받는다.
- 서브태스크 순서가 고정되어 있고 구간마다 기준 물체가 하나다. 여러 물체를 동시에 기준으로 정렬하거나 작업 도중 순서를 변경하는 상황은 다루기 어렵다.
- 원본 구간의 실행 길이와 gripper 타이밍을 유지한다. 잡기 직전에 컵이 이동하면 새 목표는 정확해도 손이 도착하기 전에 그리퍼가 닫힐 수 있다.
- 장애물 회피와 접촉력 제약을 명시적으로 계획하지 않는다. 궤적이 매끄러워도 충돌이나 삽입 실패는 발생할 수 있다.
- 단일 팔 과제에서 평가했다. 실로봇 결과는 실제 로봇에서 직접 생성한 데이터로 학습한 결과이며, 시뮬레이션 정책의 zero-shot sim-to-real 성능은 별도 검증이 필요하다.

## 8. Trade-offs

| 설계 선택 | 얻는 것 | 비용 또는 한계 |
| --- | --- | --- |
| 실행 중 DMP 목표 갱신 | 접근 도중 물체가 이동해도 새 목표 반영 | 매 시점 물체 자세 추정 필요 |
| 원본의 동작 형태·길이 재사용 | 소수 시연으로 일관된 접근 패턴 생성 | 늦게 발생한 교란에는 남은 시간 부족 |
| 생성 중 물체 이동 | 같은 원본에서 다양한 접근 경로 확보 | 생성 실패와 재시도 증가 |
| 성공 rollout만 보관 | BC에 사용할 완결된 시연 확보 | 실패 직전 상태와 실패 원인은 학습 데이터에서 제외 |

## 9. Key Findings

### Demonstration Generation Results

Tables 1–2의 DGR(%). D-MG1·D-MG2의 숫자는 원본 시연 수다. 동적 MG는 논문에서 N/A로 표기했다.

| Task | 분포 | 정적 MG10 | 정적 D-MG1 | 정적 D-MG2 | 동적 D-MG1 | 동적 D-MG2 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Stack | D0 | 94.3 | 95.0 | 94.8 | 68.7 | 67.2 |
| Stack | D1 | 90.0 | 95.2 | 95.4 | 64.7 | 63.7 |
| Square | D0 | 73.7 | 53.9 | 81.4 | 42.7 | 67.6 |
| Square | D1 | 48.9 | 52.9 | 82.8 | 38.4 | 64.3 |
| Square | D2 | 31.8 | 37.6 | 63.2 | 23.7 | 52.9 |
| MugCleanup | D0 | 29.5 | 83.7 | 84.0 | 70.4 | 72.5 |
| MugCleanup | D1 | 17.0 | 65.0 | 64.7 | 55.9 | 54.7 |

- Square D0에서는 원본 1개의 정적 DGR이 MG10보다 낮다. 두 번째 시연을 추가하고 물체 방향에 따라 원본을 선택했을 때 53.9%에서 81.4%로 높아졌다.
- 원본 추가 효과는 과제마다 다르다. Stack과 MugCleanup에서는 두 번째 시연을 더해도 DGR이 거의 변하지 않는 조건이 있다.
- 같은 D-MG 설정에서 실행 중 교란은 생성 성공률을 낮춘다. Square D2는 원본 2개를 사용해도 정적 63.2%에서 동적 52.9%로 감소한다.

### Static vs. Dynamic Task Performance

Table 3의 이미지 기반 정책 성공률(%). 각 값은 원표의 3-seed 평균이다. ‘동적 D-MG 데이터’는 시연 생성 중에 물체를 이동시켰다는 뜻이다. D0/D1/D2는 초기 배치 분포를 가리킨다.

| Task | 분포 | DP · MG | DP · D-MG | BC · MG | BC · D-MG |
| --- | --- | ---: | ---: | ---: | ---: |
| Stack | D0 | 74.00 | 83.33 | 72.67 | 76.00 |
| Stack | D1 | 65.33 | 70.67 | 58.00 | 71.33 |
| Square | D0 | 75.33 | 86.67 | 88.67 | 97.33 |
| Square | D1 | 24.67 | 46.67 | 44.00 | 50.67 |
| Square | D2 | 12.00 | 23.33 | 34.00 | 37.33 |
| MugCleanup | D0 | 61.33 | 90.00 | 65.33 | 79.33 |
| MugCleanup | D1 | 38.00 | 60.67 | 31.33 | 58.67 |

- MugCleanup D1에서 생성 방법을 MG에서 D-MG로 바꾸면 BC 성공률이 31.33%에서 58.67%로 27.34%p 높아진다.
- Square D2에서는 D-MG 데이터를 사용해도 BC 37.33%, DP 23.33%에 머문다. 넓은 초기 배치 범위에서 정밀 삽입을 수행하는 과제에는 여전히 실패가 많다.

### Generalization & Failure Cases

실로봇은 7-DoF Franka Emika Panda를 사용했다. 정적 장면에서 원본을 수집하고, 시연 생성 중 사람이 물체를 이동시켰다. Lift·Stack에서는 25 × 50 cm 영역 안에서 물체를 움직였다. 이는 이동 가능한 영역이며 개별 교란의 변위 크기를 뜻하지 않는다.

과제별 생성 시연 50개로 BC를 200 epochs 학습한 뒤 마지막 체크포인트를 50회 평가했다(Table 6).

| Real task | 생성 성공률 | 학습된 BC 성공률 |
| --- | ---: | ---: |
| Lift | 94% | 86% |
| Stack | 88% | 32% |
| Cleanup | 96% | 26% |

Cleanup은 생성기가 96% 성공해도 그 데이터로 학습한 정책은 26%만 성공했다. 생성기는 실행 중 물체 자세를 직접 이용하고, 정책은 제한된 시연에서 관측과 행동의 관계를 학습한다. 생성 성공률 하나만으로 데이터의 학습 가치를 판단하기 어려운 사례다.

### Ablation / Analysis

- 이미지 기반 Stack D0에서 D-MG 생성 시 교란을 끄면 DP 성공률은 83.33% → 45.33%, BC는 76.00% → 32.00%로 낮아진다(Tables 3–4). 같은 DMP를 사용해도 생성 과정에서 경험한 장면 변화가 학습 결과에 영향을 준다.
- 개선이 모든 조건에서 일관되지는 않는다. 이미지 기반 MugCleanup D1의 DP는 교란을 껐을 때 62.67%, 켰을 때 60.67%였다. 저차원 관측에서도 이미지 실험과 같은 폭의 개선이 일관되지는 않는다(Table 5, Appendix E).
- 이 ablation은 ‘물체가 정지한 조건’과 ‘물체를 이동시키고 목표를 갱신한 조건’을 비교한다. 동일한 물체 이동에서 목표 갱신만 켜고 끈 비교까지 제공하지는 않는다.

## 10. Future Work / Open Challenges

- 접촉 직전 물체가 이동했을 때 남은 실행 시간과 그리퍼를 닫는 시점까지 조절할 수 있는가?
- 장애물이나 다중 물체 제약을 궤적 생성에 포함하면서 원본의 접근 방향을 얼마나 유지할 수 있는가?
- 물체가 가려지거나 추정 자세가 흔들릴 때 어떤 관측을 신뢰해 목표를 갱신할 것인가?
- 양팔 협응과 sim-to-real 전이에서도 동적으로 생성한 데이터의 이점이 유지되는가?

## 11. My Takeaway

### What I Learned

MimicGen을 읽을 때는 ‘원본 시연을 새 물체 위치로 어떻게 옮길까?’에 집중했다. DynaMimicGen을 읽고 나니 ‘그 위치를 언제 관측했는가?’도 중요하다. 구간 시작 시점의 변환이 정확해도 손이 도착하기 전에 물체가 움직이면 다른 곳을 잡게 된다. 반대로 새 목표를 정확히 알아도 남은 시간이 부족하면 잡기에 실패한다.

### Connection to Our Research

- VR 시연 적용: xArm7 pick-and-place에서 같은 원본을 사용하고, 물체를 시작 전에 옮기는 조건과 접근 도중 같은 거리만큼 옮기는 조건을 나눌 수 있다. 접근 도중 교란도 접근 초반과 잡기 직전으로 나누면 남은 시간의 영향을 볼 수 있다.
- Lipschitz 기반 교정과의 연결: DMP는 바뀐 목표를 향하는 기준 궤적을 제시한다. 내가 검토하는 국소 동역학 모델은 그 주변에서 보정 행동을 실행했을 때 다음 상태 예측을 얼마나 신뢰할지 다룬다. 실패 rollout의 일부를 교정 데이터로 재사용하는 것은 여기서 확장한 내 연구 가설이다.
- 평가 기준: 생성 DGR, 실패한 서브태스크, 같은 BC-RNN으로 학습한 정책의 rollout 성공률을 따로 기록한다. 실로봇 Cleanup의 96%와 26% 차이가 이 구분이 필요한 이유다.

### Connection to Previous Papers

| 논문 | DynaMimicGen과의 연결 |
| --- | --- |
| MimicGen | 물체 기준 상대 자세를 재사용한다는 원리는 같다. D-MG는 서브태스크 실행 중에도 물체 자세를 읽어 목표를 갱신한다. |
| SkillMimicGen | Skill 사이를 이동할 때 장애물을 피하는 문제와, 접근 도중 이동한 목표를 따라가는 문제를 구분할 수 있다. |
| SoftMimicGen | 컵 전체가 이동·회전하면 하나의 pose로 목표를 옮길 수 있다. 물체 자체가 변형되면 조작할 부분이 어디로 이동했는지까지 표현해야 한다. |
| CCIL | D-MG는 바뀐 목표로 향하는 시연을 생성한다. CCIL은 시연 주변의 상태에서 국소 동역학을 이용해 복귀 행동의 라벨을 구성한다. |
| IntervenGen | D-MG의 출발점은 실행 중 이동한 물체다. IntervenGen과 비교할 지점은 정책이 이미 원래 동작에서 이탈한 상태에서 어떤 개입·복구 데이터를 만들 수 있는가다. |

### Next Action

- [ ] Figure 4의 컵 이동 장면에 원본 물체 자세, 새 물체 자세, 갱신된 그리퍼 목표를 표시한다.
- [ ] 같은 원본과 같은 물체 이동에 대해 구간 시작 시점에 목표를 고정한 경우와 매 시점 갱신한 경우를 비교한다.
- [ ] 발표에는 Square D2의 정적·동적 DGR과 실제 Cleanup의 DGR·BC 성공률을 사용해 ‘생성기가 성공하는 것’과 ‘정책이 학습하는 것’의 차이를 설명한다.

## 12. Section Notes

| 논문 구간 | 다시 읽을 때 볼 내용 |
| --- | --- |
| Abstract / §1 Introduction | 정적 원본 1~2개에서 동적 상황의 시연을 생성한다. 다양성을 추가하는 시점은 데이터 생성 중이다. |
| §2 Related Work | 물체 기준 시연 변환, DMP를 통한 동작 일반화, 정책 이탈 후 개입이 각각 어떤 문제를 다루는지 비교한다. |
| §3 Problem Setup | MDP로 과제를 기술하고 IL로 정책을 학습한다. 절대 EE 목표, 알려진 서브태스크 순서, 생성 중 매 시점 물체 자세 관측을 가정한다. |
| §4.1 Segmentation | 구간별 기준 물체와 완료 신호를 정한다. MugCleanup 안에서도 기준이 서랍과 컵 사이에서 바뀐다. |
| §4.2 DMP Fitting | 식 (5)로 시연이 요구하는 forcing term을 역산하고 식 (6)으로 커널별 계수를 학습한 뒤 식 (1)–(2)로 궤적을 생성한다. |
| §4.3–4.4 Adaptation / Execution | 식 (8)–(9)로 새 목표를 계산한다. 목표 pose와 원본 gripper action을 함께 실행하고 성공한 시연을 보관한다. |
| §5 Experiments | Figure 3은 초기 배치 분포, Figure 4는 접근 도중 발생한 교란이다. 장면을 바꾸는 시점이 다르다. |
| §6.1 Generation | Tables 1–2는 생성기 자체의 성공률이다. 동적 MG의 N/A는 직접 비교값이 없다는 뜻이다. |
| §6.2 Policy Learning | Table 3은 생성 방법별 정책 비교, Tables 4–5는 동적 교란을 끈 ablation이다. 이미지와 저차원 관측을 구분한다. |
| §6.3 Real Robot | 실제 Panda에서 데이터를 생성하고 BC를 학습한다. Table 6에서 생성 성공과 정책 성공의 차이가 가장 큰 과제는 Cleanup이다. |
| §7 Conclusion | 소수 시연으로 실행 중 장면 변화에 대응하는 데이터를 생성할 수 있다. 효과의 크기는 과제·관측·정책에 따라 달라진다. |
| Appendix A–C | 개요, 저자 기여, FAQ. 특히 C에서 MG의 delta 궤적을 재실행해 절대 자세로 변환한 이유를 설명한다. |
| Appendix D–E | 관측 구성, 학습률, 체크포인트 평가 방식, 저차원 정책 결과를 확인한다. |
| Appendix F–G | 실로봇 구성과 물체 추적, 늦은 교란, 고정된 실행 길이, 가림, 장애물, 단일 팔 가정을 확인한다. |

## 13. Questions / Discussion

1. 원본 시연을 하나 더 수집한다면 어떤 장면이 유용할까? Square에서는 원본 수와 방향 기반 선택이 함께 바뀌었다. 같은 두 시연에서 선택 규칙만 바꾸면 두 효과를 분리할 수 있다.
2. 물체 위치를 다시 알아도 왜 잡기에 실패할까? 교란 발생부터 그리퍼가 닫힐 때까지 남은 시간과 실제로 줄어든 위치·방향 오차를 함께 보면 원인을 좁힐 수 있다.
3. 실패한 rollout에서 어디까지 재사용할 수 있을까? 접근은 정확했고 잡기만 실패했다면 구간별 기록을 남겨 유효한 접근과 교정이 필요한 접촉 전환을 따로 평가할 수 있다.

## 14. References / Related Links

- [DynaMimicGen 논문 · 상세 실험과 부록](https://arxiv.org/pdf/2511.16223v1)
- [DynaMimicGen 공식 코드](https://github.com/automation-robotics-machines/DynaMimicGen)
- [MimicGen](https://mimicgen.github.io/) · [SkillMimicGen](https://skillgen.github.io/)
- [CCIL](https://personalrobotics.github.io/CCIL/) · [Diffusion Policy](https://diffusion-policy.cs.columbia.edu/)
- [robomimic](https://robomimic.github.io/) · [robosuite](https://robosuite.ai/)