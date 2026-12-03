---
layout: archive
title: "CV"
title_zh: "简历"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

<div data-lang-block="en" markdown="1">

## Summary

Ph.D. student in Intelligence Science and Technology at **Kyoto University** and research trainee in the **Man-Machine Collaboration Research Team at RIKEN**. My experience spans EMG acquisition, model training, **online prediction**, and **closed-loop system integration** for chair-based assistive prototypes. My engineering focus includes **real-time inference latency**, the path from prediction to device response, online evaluation, and system-level validation. I am interested in research engineering and applied machine learning roles involving physiological sensing and assistive robotics.

<div class="cv-download-links">
  <a class="btn btn--primary" href="/cv_pdf/Kai_Ren_CV_en.pdf?v=20261203">Download CV (English)</a>
  <a class="btn" href="/cv_pdf/Kai_Ren_CV_cn.pdf?v=20261203">Download CV (Chinese)</a>
</div>

## Education

- **Ph.D. in Intelligence Science and Technology**, Kyoto University, Japan<br>
  Apr 2021 - Present

- **M.S. in Computer Applications**, Ocean University of China, China<br>
  2017 - 2020

- **B.Eng. in Computer Science and Technology**, Ocean University of China, China<br>
  2013 - 2017

## Research Interests

- EMG-based sensing and physiological signal analysis
- Deep learning for biosignals, time-series modeling, and motion intention prediction
- Real-time intelligent interactive systems
- Human-computer interaction and assistive technologies
- Hardware prototyping and human-centered AI systems

## Research Experience

- **Research Trainee**, RIKEN, Japan<br>
  *Man-Machine Collaboration Research Team*<br>
  Dec 2021 - Present
  - **Online prediction:** develop EMG-based motion intent models for sit-to-stand and stand-to-sit transitions and integrate trained models into online inference pipelines
  - **Real-time inference latency:** design signal processing and neural inference pipelines with attention to timing across acquisition, preprocessing, inference, and control communication
  - **Closed-loop system integration:** connect EMG acquisition, online prediction, and motorized device control in chair-based assistive prototypes
  - Prototype EMG sensing hardware, including electrode fabrication, soldering, and signal acquisition setup
  - Conduct data collection, model training, online evaluation, and system-level validation for human-machine interaction tasks

## Publications

<ul>
{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}
</ul>

## Technical Skills

- **Programming:** Python, MATLAB, C++
- **Machine Learning / AI:** PyTorch, deep learning for biosignals and time-series data, neural network-based motion prediction
- **Signal Processing:** EMG acquisition, preprocessing, feature extraction, physiological signal analysis, real-time signal processing
- **Motion Capture:** OptiTrack motion capture system, experimental calibration, data collection, and multi-sensor synchronization
- **Systems & Control:** real-time inference pipeline development, **online prediction**, **closed-loop system integration**, assistive device integration, motorized system control
- **Hardware Prototyping:** electrode fabrication, soldering, circuit assembly, EMG sensor setup
- **Tools:** Linux, Git

## Awards & Activities

- **Best Poster Award**, Department of Intelligence Science and Technology, Graduate School of Informatics, Kyoto University, 2025
- **Academic Scholarship, Third Prize**, Ocean University of China, 2017 - 2020
- **ACM-ICPC Shandong Provincial Contest**, participant, 2014
- **Project Lead**, Ocean University of China SRDP project, 2016

## Language Skills

- **Chinese:** Native
- **English:** TOEFL
- **Japanese:** JLPT N2

</div>

<div data-lang-block="zh" markdown="1">

## 个人概况

京都大学**智能科学与技术方向博士研究生**，<span style="color: #c62828;">日本理化学研究所（RIKEN）</span>**人机协作研究团队**研究实习生。具备从肌电采集、模型训练到**在线预测**与**闭环系统集成**的全流程经验，将动作意图预测模型接入座椅式辅助设备的实时实验系统。关注**实时推理延迟**及预测结果到设备响应的完整流程，结合在线评估与系统级验证开展研究，面向生理感知、辅助机器人相关的研究工程与应用机器学习岗位。

<div class="cv-download-links">
  <a class="btn btn--primary" href="/cv_pdf/Kai_Ren_CV_cn.pdf?v=20261203">下载中文简历</a>
  <a class="btn" href="/cv_pdf/Kai_Ren_CV_en.pdf?v=20261203">下载英文简历</a>
</div>

## 教育经历

- **智能科学与技术 博士**，京都大学（<span style="color: #c62828;">QS前100</span>），日本<br>
  2021 年 4 月 - 至今

- **计算机应用技术 硕士**，中国海洋大学（<span style="color: #c62828;">985/211</span>），中国<br>
  2017 - 2020

- **计算机科学与技术 工学学士**，中国海洋大学（<span style="color: #c62828;">985/211</span>），中国<br>
  2013 - 2017

## 研究兴趣

- 基于肌电的感知与生理信号分析
- 面向生物信号、时序建模和动作意图预测的深度学习
- 实时智能交互系统
- 人机交互与辅助技术
- 硬件原型制作与以人为中心的人工智能系统

## 研究经历

- **研究实习生**，<span style="color: #c62828;">日本理化学研究所（RIKEN）</span>，日本<br>
  *人机协作研究团队*<br>
  2021 年 12 月 - 至今
  - **在线预测：** 开发基于肌电的坐站和站坐动作意图预测模型，将离线训练模型接入在线推理流程
  - **实时推理延迟：** 设计实时信号处理与神经网络推理流程，关注采集、预处理、推理与控制通信各环节的时延
  - **闭环系统集成：** 连接肌电采集、在线预测与电动辅助设备控制，构建座椅式辅助原型的闭环实验系统
  - 制作肌电感知硬件原型，包括电极制作、焊接和信号采集配置
  - 面向人机交互任务开展数据采集、模型训练、在线评估和系统级验证

## 论文

<ul>
{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}
</ul>

## 技术能力

- **编程语言：** Python, MATLAB, C++
- **机器学习 / 人工智能：** PyTorch，生物信号与时序数据深度学习，基于神经网络的运动预测
- **信号处理：** 肌电采集、预处理、特征提取、生理信号分析、实时信号处理
- **运动捕捉：** OptiTrack 运动捕捉系统，实验标定，数据采集与多传感器同步
- **系统与控制：** 实时推理流程开发，**在线预测**，**闭环系统集成**，辅助设备集成，电机系统控制
- **硬件原型：** 电极制作、焊接、电路装配、肌电传感器配置
- **工具：** Linux, Git

## 奖项与活动

- **最佳海报奖**，京都大学信息学研究科智能科学与技术系，2025
- **学业奖学金三等奖**，中国海洋大学，2017 - 2020
- **ACM-ICPC 山东省赛**，参赛经历，2014
- **项目负责人**，中国海洋大学 SRDP 项目，2016

## 语言能力

- **中文：** 母语
- **英语：** TOEFL
- **日语：** JLPT N2

</div>
