# MoMaGen: Generating Demonstrations under Soft and Hard Constraints for Multi-Step Bimanual Mobile Manipulation

## 0. Paper Information

- Title: MoMaGen: Generating Demonstrations under Soft and Hard Constraints for Multi-Step Bimanual Mobile Manipulation
- Authors: Chengshu Li, Mengdi Xu, Arpit Bahety, Hang Yin, Yunfan Jiang, Huang Huang, Josiah Wong, Sujay Garlanka, Cem Gokmen, Ruohan Zhang, Weiyu Liu, Jiajun Wu, Roberto Martín-Martín, Fei-Fei Li
- Year: 2026 (arXiv 최초 공개: 2025)
- Venue: International Conference on Learning Representations (ICLR 2026)
- Paper: [arXiv:2510.18316v4](https://arxiv.org/abs/2510.18316v4)
- Code: [ChengshuLi/MoMaGen](https://github.com/ChengshuLi/MoMaGen)
- Project: [MoMaGen Project Page](https://momagen.github.io/)

---

## 1. One-line Summary

> MoMaGen은 이동형 양팔 로봇의 시연을 생성할 때, 팔이 물체에 닿을 수 있는지와 카메라에 물체가 잘 보이는지를 어떻게 함께 고려하는가?

-

---

## 2. Why this Paper?

### Problem

- 고정형 양팔 로봇의 시연을 증강하는 방식만으로 이동형 양팔 로봇을 다루기 어려운 이유:

### Motivation

- 다음 조작을 수행할 수 있는 베이스 위치와 정책 학습에 유용한 카메라 시야를 함께 고려해야 하는 이유:

### Main Contribution

- 시연 생성을 제약 최적화 문제로 정식화한 방식:
- 데이터 다양성, 정책 학습, 실제 로봇 평가에서 보여준 점:

---

## 3. Key Concepts

- Bimanual mobile manipulation:
- Hard constraint vs. soft constraint:
- Reachability:
- Visibility & active camera:
- Subtask annotation:
- Domain randomization:

---

## 4. Method

### Overall Pipeline

-

### Constrained Optimization Formulation

- 최적화의 변수와 목적함수:
- 반드시 만족해야 하는 hard constraints:
- 가능한 한 만족시키도록 점수화하는 soft constraints:
- 기존 X-Gen 계열 방법을 이 틀에서 어떻게 해석하는가?

### Source Demonstration & Subtask Annotation

- 원본 시연을 나누는 기준:
- 구간마다 지정하는 물체와 제약:
- 사람이 직접 제공해야 하는 정보:

### Mobile Base Planning & Reachability

- 다음 조작이 가능한 베이스 위치와 자세를 어떻게 정하는가?
- 한 팔의 도달 가능성과 양팔의 동시 도달 가능성을 어떻게 판단하는가?

### Bimanual Trajectory Generation

- 새 물체 배치에 맞춰 양팔 궤적을 어떻게 변환하는가?
- 두 팔의 동작 순서와 협응은 어떻게 유지하는가?
- 구간 연결, 충돌 검사, 생성 시연의 성공 판정:

### Active Camera & Visibility

- 이동 구간과 조작 구간에서 어떤 물체가 보여야 하는가?
- 시야를 위한 카메라 방향과 베이스·팔의 움직임이 충돌할 때 어떻게 조정하는가?

### Policy Learning & Real-World Deployment

- 정책의 관측과 행동 표현:
- 합성 데이터로 수행한 학습:
- 실제 시연을 이용한 미세조정과 실기 평가:

---

## 5. Important Models / Datasets / Methods

- Robot embodiment:
- Simulator / task benchmark:
- Source demonstrations:
- Generated datasets:
- Policy architecture:
- Baselines — SkillMimicGen, DexMimicGen:

---

## 6. Strengths

-

---

## 7. Limitations

- 물체 자세, 장면 정보, 구간 annotation에 대한 가정:
- 제약을 동시에 만족하는 궤적을 찾기 어려운 상황:
- 실기 적용 시 추가 시연과 미세조정이 필요한 범위:

---

## 8. Trade-offs

- 물체 배치와 장애물의 다양성 vs. 생성 성공률 및 계산 시간:
- 더 잘 보이는 경로를 선택하는 것 vs. 이동 경로의 효율:
- 사람이 제공하는 구간별 제약의 양 vs. 자동 생성 범위:

---

## 9. Key Findings

### Data Generation & Diversity

- 원본 시연 수 / 생성 시연 수 / 생성 성공률:
- 물체 자세와 로봇 베이스 자세의 다양성을 측정한 방식:
- 강한 무작위화 조건에서 비교군과의 차이:

### Policy Learning with Generated Demonstrations

- 단일 원본 시연에서 증강한 데이터로 학습한 결과:
- 데이터 생성 성공률과 학습 정책의 과제 성공률이 같은 방향으로 바뀌었는가?

### Real-Robot Results

- 실제 시연 수와 미세조정 조건:
- 합성 데이터 사용 여부에 따른 결과:

### Failure & Computational Cost

- 대표 실패 유형:
- 생성 비용이 큰 단계와 그 이유:

---

## 10. Future Work / Open Challenges

-

---

## 11. My Takeaway

### What I Learned

-

### Connection to CoCoGen

- 적용 아이디어: 우리 고정형 양팔 xArm7 환경에서 베이스 계획 없이도 양팔 도달 가능성, 충돌 여부, 물체 가시성 중 어떤 조건을 생성 데이터 검사에 쓸 수 있는가?
- 비교 실험: 같은 원본 시연과 학습 데이터 예산에서 `MimicGen`, `제약 검사 추가`, `교정 데이터 추가`의 효과를 어떻게 분리할 것인가?
- 평가 기준: 생성 성공률, 학습 정책의 과제 성공률, 외란 후 복구율을 각각 어떻게 정의할 것인가?

### Connection to Previous Papers

- MimicGen / DexMimicGen: 물체 중심 궤적 변환과 양팔 협응에서 유지한 부분, 베이스와 카메라를 다루기 위해 추가한 부분:
- SkillMimicGen / HumanoidMimicGen: skill 사이의 경로를 계획한다는 공통점과, 각 방법이 계획에 포함하는 로봇 요소의 차이:
- CP-Gen: 물체 형상이 바뀌어도 조작 제약을 보존하는 문제와, 이동 중 도달 가능성·가시성을 함께 고려하는 문제의 차이:
- CCIL / IntervenGen: 생성 후보가 제약을 만족하는지 검사하는 것과, 정책이 이탈했을 때 복구 행동을 학습시키는 것의 차이:

### Next Action

- [ ] Figure 2를 보고 `원본 시연 → 구간별 제약 → 베이스·팔·카메라 계획 → 합성 시연`을 과제 하나로 설명
- [ ] 논문의 hard/soft constraints를 표로 옮기고, xArm7 환경에 적용 가능한 항목 표시
- [ ] Section 5의 데이터 생성 결과와 정책 성공률에서 비교군·평가 조건·수치를 각각 하나씩 기록

---

## 12. Section Notes

### Abstract

- To address these challenges, MOMAGEN formulates data generation as a constrained optimization problem that satisfies hard constraints (e.g., reachability) while balancing soft constraints (e.g., visibility while navigation).

- We evaluate on four multi-step bimanual mobile manipulation tasks and find that MOMAGEN enables the
generation of much more diverse datasets than previous methods.

### 1. Introduction

- Recently, collecting a small amount of human teleoperation data and then synthesizing additional data
in simulation has become a popular approach to scale up data collection.

- Notably, the X-Gen family of techniques (Mandlekar et al., 2023b; Garrett et al., 2024; Jiang et al., 2025b; Xue et al., 2025; Yang et al., 2025) leverages simulation and augmentation based on a small number of
human demonstrations that are used as seeds to generate multiple new variations automatically.

- While they have shown success in simple table-top manipulation tasks, a significant standing challenge for X-Gen methods is to extend the benefits of generalizable data generation to real-world tasks with more complex robot embodiments such as mobile manipulators.

- previous methods of the X-Gen family fall short in this domain due to two major reasons
    - First, mobile manipulation introduces the problem of object reachability.
    - Second, having a mobile base, and thus a movable camera, exacerbates the problems of partial observability

- To address these challenges, we propose MOMAGEN, a general data generation method for bimanual
mobile manipulation. 
    - It formulates data generation as a constrained optimization problem with hard constraints (e.g., reachability, visibility during manipulation) and soft constraints (e.g., visibility while navigation).    

- Leveraging this diversity, we show that the synthetic data can train effective imitation learning policies from just a single demonstration. 

- Moreover, these policies can be fine-tuned with a small amount of real-world
data (40 demonstrations) to achieve successful deployment on physical robotic hardware.

### 2. Related Works

- Data Acquisition for Robot Learning
    - Offline data augmentation techniques can boost data quantity and diversity by perturbing existing trajectories, or leveraging image augmentation techniques and generative models.
    - A promising alternative is to leverage automated data generation and validation in simulation.
    -  trial-and-error,  pre-programmed (e.g., scripted) experts

- Imitation Learning for Mobile Manipulation
    - Collecting teleoperation data for mobile manipulation is significantly more costly: operators must simultaneously control the robot base and arms (Wong et al., 2022; Fu et al., 2024b; Shaw et al., 2024; Dass et al., 2024; Jiang et al., 2025a), calling for automated data generation methods for better scaling.

### 3. Problem Formulation: Automated Data Generation As Constrained Optimization

- We formulate automated demonstration data generation as a constrained optimization problem, and
provide a unified framework that incorporates existing approaches

- This optimization problem include hard constraints and soft constraints
    - hard constraints: must be strictly satisfied (e.g., task success, convergence to target end-effector poses at key frames, and collision avoidance). 
    - soft constraints: capture desirable properties (e.g., shorter trajectory and reduced jerkiness)

- Generating valid data requires strictly satisfying hard constraints while minimizing the costs associated with soft constraints.

- Each subtask can further be labeled as either a free-space subtask or a contact-rich subtask.

### 4. MoMaGen

- we develop MOMAGEN that solves a constrained optimization problem to generate demonstrations for bimanual mobile manipulation tasks. 

#### 4.1 Constraints for Bimanual Mobile Manipulation

- In our instantiation of MOMAGEN, beyond the commonly used constraints discussed earlier, we introduce several key technical innovations that are crucial for generating high-quality bimanual mobile manipulation demonstrations, regarding reachability, visbility and retraction.
    - Reachability as Hard Constraint

    - Object Visibility during Manipulation as Hard Constraint

    - Object Visibility during Navigation as Soft Constraint

    - Retraction as Soft Constraint

- 

- 




#### 4.2 Automated Demonstration Generation for Bimanual Mobile Manipulation

### 5. Experiments and Results

- 5.1 Task Setup:
- 5.2 Domain Randomization Schemes:
- 5.3 Data Generation Comparison:
- 5.4 Policy Learning with Generated Demonstrations:
- 5.5 MoMaGen Failure and Computational Cost Analysis:

### 6. Conclusions and Limitations

-

### Appendix / Supplementary Material

-

---

## 13. Questions / Discussion

-

---

## 14. References / Related Links

-