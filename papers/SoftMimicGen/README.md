# SoftMimicGen: A Data Generation System for Scalable Robot Learning in Deformable Object Manipulation

## 0. Paper Information

- Title: SoftMimicGen: A Data Generation System for Scalable Robot Learning in Deformable Object Manipulation
- Authors: Masoud Moghani, Mahdi Azizian, Animesh Garg, Yuke Zhu, Sean Huver, Ajay Mandlekar
- Year: 2026
- Venue: IEEE International Conference on Robotics and Automation (ICRA 2026)
- Paper: [arXiv:2603.25725](https://arxiv.org/abs/2603.25725)
- Code: [NVlabs/SoftMimicGen](https://github.com/NVlabs/SoftMimicGen)
- Project: [SoftMimicGen Project Page](https://softmimicgen.github.io/)

---

## 1. One-line Summary

> SoftMimicGen은 변형체의 현재 형상에 맞춰 원본 시연을 어떻게 옮기는가?

-

---

## 2. Why this Paper?

### Problem

- 강체를 가정한 MimicGen의 궤적 변환이 수건이나 로프처럼 형상이 바뀌는 물체에 적용되기 어려운 이유:

### Motivation

-

### Main Contribution

- 시연 생성 방법:
- 시뮬레이션 과제와 평가:

---

## 3. Key Concepts

- Deformable object state:
- Rigid transformation vs. non-rigid registration:
- Point correspondence:
- Warp field:
- Registration cost:

---

## 4. Method

### Overall Pipeline

-

### Deformable Object Representation

- 물체의 현재 형상을 어떤 정보로 표현하는가?
- 데이터 생성과 정책 실행에 각각 어떤 관측이 필요한가?

### Non-Rigid Registration

- 원본 형상과 현재 형상 사이의 대응을 어떻게 찾는가?
- 하나의 강체 변환과 달리 warp field는 위치마다 무엇을 바꿀 수 있는가?

### Source Segment Selection

- 현재 물체 상태에 적합한 원본 시연 구간을 어떻게 고르는가?
- registration cost가 낮다는 것이 의미하는 바는 무엇인가?

### Trajectory Transfer & Demonstration Generation

- warp field를 원본 로봇 궤적에 어떻게 적용하는가?
- 변환한 궤적을 어떻게 실행하고, 어떤 기준으로 생성 시연을 채택하는가?

### Policy Learning & Deployment

- 정책 입력과 행동 표현:
- 학습 알고리즘:
- 배포 시 registration을 다시 수행하는지 여부:

---

## 5. Important Models / Datasets / Methods

- Deformable objects:
- Simulation tasks:
- Robot embodiments:
- Policy architecture:
- Baselines:

---

## 6. Strengths

-

---

## 7. Limitations

- 형상 대응이 모호하거나 원본과 현재 형상이 크게 다를 때:
- 물체의 형상이 비슷해도 접촉이나 움직임이 달라질 때:
- 시뮬레이션과 실제 변형 거동의 차이:

---

## 8. Trade-offs

- 강체 변환 대비 비강체 정합의 표현력과 계산 비용:
- registration cost로 시연을 고를 때, 형상 유사성과 실제 실행 가능성의 차이:

---

## 9. Key Findings

### Demonstration Generation Results

- 원본 시연 수 / 생성 시연 수 / 생성 성공률:

### Policy Learning Results

- 비교군별 과제 성공률:

### Generalization Across Object Instances & Contexts

- 바꾼 조건과 평가 범위:

### Ablation / Analysis

- 구간 선택과 궤적 변환의 효과를 각각 보여주는 실험:

### Real-World Evaluation

- 실제 로봇 과제:
- 학습 데이터의 출처와 실기에서 추가로 필요한 정보:
- 성공률 및 주요 실패 유형:

---

## 10. Future Work / Open Challenges

-

---

## 11. My Takeaway

### What I Learned

-

### Connection to Our Research

- **MimicGen Family 발표에서의 역할:** 강체의 위치·자세 변화는 하나의 변환으로 다룰 수 있는데, 물체가 접히거나 휘어지면 시연 전달 방식이 왜 달라져야 하는가?
- **VR 시연에 적용:** 현재 양팔 robosuite 환경에서 변형체 시연을 수집하려면 로봇 동작 외에 어떤 물체 상태를 기록해야 하는가?
- **평가 기준:** 형상 정합 오차, 생성 시연의 성공률, 학습 정책의 성공률을 어떻게 구분할 것인가?

### Connection to Previous Papers

- **MimicGen:** 원본 시연을 구간으로 나누는 틀에서 유지한 부분과, 물체 상태 표현·궤적 전달에서 바꾼 부분:
- **SkillMimicGen:** 구간 사이의 충돌 없는 이동을 계획하는 것과, 물체 형상에 맞춰 구간 내부의 동작을 변환하는 것의 차이:
- **CP-Gen:** 다른 물체 형상에서 keypoint 제약을 보존하는 방식과, 변형된 물체 상태 사이의 대응을 찾는 방식의 차이:
- **CCIL:** 현재 형상에 맞는 시연을 생성해도 실행 중 어떤 이탈이 남으며, 그중 무엇을 교정 데이터로 다룰 수 있는가?

### Next Action

- [ ] Figure 1과 Section IV를 보고 `형상 관측 → 비강체 정합 → 원본 구간 선택 → 궤적 변환`을 과제 하나로 설명
- [ ] 발표용으로 `MimicGen의 강체 변환 → SoftMimicGen의 비강체 정합` 차이를 그림과 한 문장으로 정리
- [ ] 논문에서 시연 생성 성능과 정책 성공률을 보여주는 결과를 하나씩 선정

---

## 12. Section Notes

### Abstract

- SoftMimicGen: An automated data generation pipeline for deformable object manipulation tasks.

- We introduce a suite of high-fidelity simulation environments that encompasses a wide range of deformable objects (stuffed animal, rope, tissue, towel) and manipulation behaviors (high-precision threading, dynamic whipping, folding, pick-and-place), across four robot embodiments: a single-arm manipulator, bimanual arms, a humanoid, and a surgical robot.

- apply softmimicgen -> generate datasets across the task suite -> train high-performing policies from the data -> systematically analyze the data generation system

### I. Introduction

- Simulation is a promising alternative to fuel the need for large robot manipulation datasets, especially due to several recent developments. 

- Designing high-quality simulation environments is becoming easier, due to the availability of high-fidelity physics simulators and photorealistic rendering, and the advent of generative AI tools, which facilitate the automated generation of scenes, assets, and task.

- Deformable object manipulation encompasses a significant portion of real-world manipulation and remains a crucial gap towards increasing the adoption of simulation tools and synthetic data generation.

- overcoming this gap is challenging for several reasons.
    - First, simulating deformable objects is a difficult problem computationally, and getting interactions with such objects to simulate in real-time (or faster) is even more challenging.
    - Second, common synthetic data generation solutions assume that objects can be assigned a rigid frame of reference, and exploit robot manipulation motion invariance with respect to this frame in order to generate new demonstration.

- Towards addressing these challenges, we create a simulation suite of deformable object manipulation tasks,
and develop SOFTMIMICGEN, a synthetic data generation pipeline for deformable object manipulation. 

- The key component of MIMICGEN is to extract and replay object-centric demonstrations from the source dataset by leveraging a static object reference frame that remains constant between the source dataset and the new task instance.

- However, no such static reference frame is guaranteed to exist for deformable objects – consequently, SOFTMIMICGEN instead leverages non-rigid registration techniques to adaptively transform source demonstrations while accounting for the changed state of deformable objects.

- Summary of contributions
    - enable syntheticc data generation for deformable object manipulation tasks.

    - release a suite of high-fidelity simulation environments that encompass a range of deformable objects and manipulation behaviors accross four robot embodiments

    - We apply SOFTMIMICGEN to generate thousands of demonstrations per task, train high-performing policies from the data, and provide a systematic analysis of the data generation system.

    - We demonstrate real-world deployment across diverse deformable manipulation tasks, where policies trained on SOFTMIMICGEN-generated data achieve zero-shot sim-to-real transfer and are further improved via sim-real co-training.

### II. Related Work

- Deformable Object Manipulation
    - Furthermore, neural methods of dynamics learning using graph-based representations have been used
    to learn the dynamics of various types of deformable objects such as plasticine, cloth, and fluid.

- Data Collection and Data Generation for Robotics
    - MIMICGEN : a data generation framework that exploits object-centric invariance to generate new trajectories.

    - DexMimicGen : extended this approach to bimanual manipulation, and SkillMimicGen [16] extended the approach to incorporate motion planning (complementary to our approach).
    
    - SOFTMIMICGEN : like MIMICGEN, generates new datasets online, but can be applied to a much broader set of tasks by using an improved trajectory transformation process based on non-rigid registration techniques.

- Learning Manipulation from Human Demonstrations.
    - Some recent works have shown that synthetic simulation data can supplement real-world datasets and reduce the amount of costly real-world data that is required.

### III. Prerequisites

- A. Behavioral Cloning: We model each manipulation task as a Partially Observable Markov Decision Process (POMDP). 

- B. Problem Statement:  (1) a start state is sampled from D′,
(2) one or more demonstrations τ ∈ Dsrc are selected and adapted to produce and execute a new robot trajectory τ ′,and 
(3) if the task is completed successfully, the trajectory is added to the generated dataset. \
The core problem that must be addressed is the mechanism used to carry out step (2) – namely, the trajectory generation

- C. Assumptions:
    - (A0) : every deformable object is represented as a collection of 3-dimensional node positions,
    - (A1) : The action space A consists of pose commands for an end-effector controller for each
    robot arm, and a gripper command for each arm. 
    - (A2) : Each task can be divided into sequences of object-centric subtasks (S1(oS1 ), S2(oS2 ), ..., SM (oSM )) for each arm, where the arm primarily interacts with one object. However, unlike MIMICGEN, the manipulation need not be relative to a specific object coordinate frame, which can be ill-posed for deformable objects. 
    - (A3) : During data collection, we assume that object configurations can be observed or estimated prior to the start of each subtask. For rigid objects, this corresponds to the object pose; for deformable objects, it corresponds to the positions of all object nodes (see A0).
- D. MimicGen:

### IV. SoftMimicGen

- A. Deformable Object Representation:
- B. Non-Rigid Registration:
- C. Data Generation Mechanism:

### V. Experimental Results

- A. Experiment Setup:
- B. Simulation Tasks:
- C. SoftMimicGen Features:
- D. SoftMimicGen Analysis:
- E. Real-World Evaluation:

### VI. Conclusion

-

### Appendix / Supplementary Material

-

---

## 13. Questions / Discussion

-

---

## 14. References / Related Links

-