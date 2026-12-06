# DynaMimicGen: A Data Generation Framework for Robot Learning of Dynamic Tasks

## 0. Paper Information

- Title: DynaMimicGen: A Data Generation Framework for Robot Learning of Dynamic Tasks
- Authors: Vincenzo Pomponi, Paolo Franceschi, Stefano Baraldo, Oliver Avram, Loris Roveda, Luca Maria Gambardella, Anna Valente
- Year: 2026 (arXiv 최초 공개: 2025)
- Venue: IEEE Robotics and Automation Letters (RA-L)
- Paper: [IEEE](https://doi.org/10.1109/LRA.2026.3703978) · [arXiv:2511.16223](https://arxiv.org/abs/2511.16223)
- Code: [automation-robotics-machines/DynaMimicGen](https://github.com/automation-robotics-machines/DynaMimicGen)
- Project: [DynaMimicGen Project Page](https://automation-robotics-machines.github.io/dynamimicgen.github.io/)
- Note: 저자 순서는 RA-L 출판본 기준이며, 첨부한 arXiv v1과 다름.

---

## 1. One-line Summary

> DynaMimicGen은 과제 도중 장면이 바뀌었을 때 원본 시연의 동작을 어떻게 바꿔 새 시연을 만드는가?

-

---

## 2. Why this Paper?

### Problem

- 초기 물체 배치만 다른 경우와 과제 도중 물체가 움직이는 경우는 왜 다른 문제인가?

### Motivation

- MimicGen의 궤적 변환과 구간 연결만으로 처리하기 어려운 상황:

### Main Contribution

- 시연 생성 방법:
- 동적으로 변하는 과제에서의 평가:

---

## 3. Key Concepts

- Dynamic Movement Primitive (DMP):
- Source demonstration / subtask segment:
- Cartesian trajectory:
- Goal adaptation:
- DMP와 강화학습의 Dyna-Q 구분: 논문의 핵심은 DMP를 이용한 시연 궤적 생성이며, Dyna-Q를 사용하는 방법은 아님.

---

## 4. Method

### Overall Pipeline

-

### Source Demonstration & Subtask Segmentation

- 원본 시연을 어떤 기준으로 나누는가?
- 각 구간에서 어떤 로봇 상태와 물체 정보를 사용하는가?

### DMP Fitting

- 원본 시연에서 DMP가 학습하는 정보:
- 새 궤적을 생성할 때 바꿀 수 있는 정보:

### Trajectory Adaptation in Dynamic Scenes

- 과제 도중 목표가 바뀌면 무엇을 관측하고 어떤 값을 갱신하는가?
- 원본 궤적의 형태를 얼마나 유지하며, 어떤 경우에는 유지하기 어려운가?
- 위치와 자세의 변화를 각각 어떻게 다루는가?

### Demonstration Execution & Filtering

- 생성한 궤적의 실행 방법:
- 성공 판정 및 실패 시연 처리:

### Policy Learning & Deployment

- 생성 데이터로 학습하는 정책과 관측·행동 표현:
- 시연 생성 중 DMP가 수행하는 적응과 배포 시 학습 정책의 역할 구분:

---

## 5. Important Models / Datasets / Methods

- Manipulation tasks:
- Static / dynamic scene settings:
- Policy architecture:
- Baselines:

---

## 6. Strengths

-

---

## 7. Limitations

- 물체 상태를 얼마나 정확하게 관측해야 하는가?
- 궤적을 매끄럽게 바꿔도 충돌이나 접촉 실패가 남는가?
- 목표 위치 갱신만으로 대응하기 어려운 변화는 무엇인가?

---

## 8. Trade-offs

- 단순 보간 대비 DMP가 제공하는 이점과 추가 비용:
- 원본 시연의 동작 형태를 유지하는 것과 새로운 장면에 충분히 적응하는 것 사이의 절충:

---

## 9. Key Findings

### Demonstration Generation Results

- 원본 시연 수 / 생성 시연 수 / 생성 성공률:

### Static vs. Dynamic Task Performance

- 정적 조건에서 비교군별 성공률:
- 동적 조건에서 변화의 종류·시점·크기와 성공률:

### Generalization & Failure Cases

- 학습에서 보지 못한 조건:
- 대표적인 실패 유형:

### Ablation / Analysis

- DMP 자체의 효과와 목표 갱신의 효과를 구분할 수 있는 실험:

---

## 10. Future Work / Open Challenges

-

---

## 11. My Takeaway

### What I Learned

-

### Connection to Our Research

- **MimicGen Family 발표에서의 역할:** 물체 배치가 시작 전에 달라지는 문제에서, 실행 도중 목표가 바뀌는 문제로 시연 생성 범위를 어떻게 넓혔는가?
- **VR 시연 적용:** xArm7 pick-and-place에서 물체 위치를 `시작 전에 변경`하는 조건과 `접근 도중 변경`하는 조건을 어떻게 나눠 평가할 것인가?
- **평가 기준:** 생성 시연의 성공률과 그 데이터로 학습한 정책의 성공률을 따로 기록.

### Connection to Previous Papers

- **MimicGen:** 물체 중심 구간 변환에서 유지한 부분과 DMP로 바꾼 부분:
- **SkillMimicGen:** 장애물을 피하며 skill 사이를 연결하는 것과, 실행 중 바뀐 목표에 맞춰 궤적을 갱신하는 것의 차이:
- **SoftMimicGen:** 목표가 시간에 따라 움직이는 문제와 물체 자체의 형상이 변하는 문제의 차이:
- **CCIL / IntervenGen:** 목표 변화에 맞춰 시연을 생성하는 것과 정책이 이미 이탈한 상태에서 복구 행동을 학습하는 것의 차이:

### Next Action

- [ ] 예제 하나로 `원본 시연 분할 → DMP 적합 → 목표 변경 → 궤적 갱신` 설명
- [ ] MimicGen과 DynaMimicGen이 각각 언제 물체 상태를 읽고 궤적을 변경하는지 비교
- [ ] 발표에 넣을 동적 과제 결과 하나를 골라, 환경에서 무엇이 바뀌었는지와 비교군을 함께 정리

---

## 12. Section Notes

### 0. Abstract

- Introduce DynaMimicGen (D-MG), a scalable dataset generation framework that enables policy training from minimal human supervision while uniquely supporting dynamic task settings. 

- Given only a few human demonstrations, D-MG first segments the demonstrations into meaningful sub-tasks, then leverages Dynamic Movement Primitives (DMPs) to adapt and generalize the demonstrated behaviors to novel and dynamically changing environments. 

- Improving prior methods that rely on static assumptions or simplistic trajectory interpolation, D-MG produces smooth,
realistic, and task-consistent Cartesian trajectories that adapt in real time to changes in object poses, robot states, or scene geometry during task execution.

- By eliminating the need for extensive human demonstrations and enabling generalization in dynamic settings, D-MG offers a powerful and efficient alternative to manual data collection, paving the way toward scalable, autonomous robot learning.

### 1. Introduction 

- By eliminating the need for extensive human demonstrations and enabling generalization in dynamic settings, D-MG offers a powerful and efficient alternative to manual data collection, paving the way toward scalable, autonomous robot learning.

- By encoding demonstrated behaviors using Dynamic Movement Primitives (DMPs), D-MG enables smooth trajectory modulation that preserves the essential dynamics of each subtask while adapting to new, possibly dynamic, scene configurations.

- RQ: How can we synthesize large-scale robotic datasets that allow deep learning policies to generalize effectively during deployment?

- Rather than relying on variability present in the human demonstrations, D-MG introduces structured environmental perturbations to increase dataset diversity and strengthening the robustness of learned policies.

- D-MG extends synthetic data generation to complex, unstructured settings and strengthens the link between human demonstrations and effective downstream policy learning.

- key contributions
    - scalable data generation from minimal input
    - data generation in dynamic task settings
    - valuable data generation for imitation learning agents

### 2. Related Work

- Dynamic Movement Primitives (DMPs) encode demonstrations as nonlinear second-order dynamical systems with a learnable forcing term, ensuring convergence to a goal while allowing flexible trajectory shapes.

- Coupling Movement Primitives
    - to allow coordination amont miltiple DMPs

- MimicGen & DexMimicGen 
    - assume static scenes and use linear interpolation, which can lead to collisions under changing conditions

- DemoGen & DreMa
    - rearrange static scenes to augment data but remain limited to quasi-static tasks

- IntervenGen 
    - introduce closed-loop corrections without fully addressing dynamic scene variation 

- current demonstration-based augmentation approaches rely on rigid, scene-static assumptions that limit their
adaptability to dynamic environments.

- RoboNet 
    - aggregate over 160K trajectories from multiple robots and environments, enabling cross-domain transfer

- RT-1 & Open X-Embodiment 
    - initiative [20 ] leveraged millions of real-world demonstrations across heterogeneous robots, 
    highlighting that large, multi-robot datasets can produce general-purpose manipulation policies.

- Framework
    - starting from a single human demonstration, D-MG segments the task into subtasks and learns a dedicated DMP for each component, extracting the corresponding parameters. 
    - The framework then generates a potentially unbounded set of trajectories by generalizing the demonstrated
    motion to diverse object poses within the environment. 
    - During execution, the DMP formulation enables continuous adaptation to dynamic changes in object position and orientation, ensuring consistent task completion.
    - This process yields large-scale trajectory variability from only one demonstration, enriching the dataset to train IL models. 
    - By incorporating dynamic modulation, D-MG produces diverse trajectory shapes, improving model training performance.

### 3. Problem Setup 

- formulate each robot manipulation task as a Markov Decision Process (MDP)

- Use Diffusion Policy and Behavior Cloning with an RNN-based policy to train the policies. 

- reprocess the MG-generated delta trajectories into absolute coordinates, as D-MG operates on absolute trajectories and DMPs require full trajectory information for training.

#### 3.1 Problem statement and assumptions

- Unlike prior work, our method also supports dynamic environments by adapting trajectories in real time when object displacements are detected.

- Data Generation Process
    - (1) sample a new initial state from the target task distribution
    - (2) select an appropriate demonstration from Dsrc based on the new state
    - (3) segment the demonstration into object-centric motion primitives
    - (4) train a Dynamic Movement Primitive (DMP) for each segment
    - (5) adapt the DMPs to the current robot and object configuration
    - (6) execute the adapted actions while monitoring for scene changes
    - (7) if successful, add the resulting trajectory to the generated dataset Dgen.

- Assumptions
    - (1) absolute end-effector pose-action space. 
    - (2) tasks consist of a known sequence of object-centric subtasks, 
    - (3) object poses can be observed at each time-step during motion generation. 

### 4. Method

- D-MG begins by parsing each source demonstration into segments, where each segment corresponds to an object-centric sub-task. 
- To generate a successful trajectory in a new scene, D-MG first selects the most appropriate demonstration from the source dataset and trains a corresponding Dynamic Movement Primitive (DMP) for each segment.

#### 4.1 Parsing human demonstrations into object-centric segments

- sequencing these object-centric motions enables structured execution of complex tasks and serves as the basis for our data-generation pipeline.

#### 4.2 Generating a DMP for Each Sub-Task in a New Scene

- DMPs model motion as a second-order dynamical system, where a nonlinear forcing term allows the system to reproduce complex trajectories while maintaining stability. This formulation enables the robot to adapt a demonstrated movement to new start and goal configurations.

#### 4.3 Adapting the source sub-task segment

- each motion is assumed to originate from the robot’s current configuration and terminate at a goal pose relative to the manipulated object, the DMP trajectory is generated based on the initial configuration of the robot and the object’s pose in the new scene. 

#### 4.4 Executing the updated segment

- DynaMimicGen (D-MG) continuously monitors object positions during execution and dynamically adapts the end-
effector trajectory using trained DMPs.

- Relying solely on object and controller frames, D-MG generalizes across tasks with varying initial states, object instances, and robots.

### Experiments

-

### Conclusion / Limitations

-

### Appendix / Supplementary Material

-

---

## 13. Questions / Discussion

-

---

## 14. References / Related Links

-