# Hyunwoo Kang

> AI engineer working toward low-power physical AI for manufacturing and logistics.

| | |
|---|---|
| **Focus** | Low-power AI, time-series modeling, autonomous systems |
| **Main tools** | Python, PyTorch, ROS 2 |
| **Contact** | cosmos041389@gmail.com |

## Overview

I study and build time-series and autonomous systems from the perspective of low-power AI. My work covers multivariate forecasting with Spiking Neural Networks, autonomous driving pipelines, real-time object detection, and AI agents, with a focus on improving performance under practical constraints.

- Experienced in team projects
- Comfortable delivering results against fixed deadlines

## Projects

### [SNN Channel Similarity Encoding](https://github.com/hwkang0413/snn-channel-similarity-encoding)

Spike encoding based on channel similarity for multivariate time-series forecasting.

- Modeled the relationships between channels with attention, which earlier SNN forecasting work did not use.
- Converted channel similarity into spikes with a straight-through estimator and combined it with the spike encoding, improving forecasting accuracy by **up to 11.1%**.

### [CARLA ROS 2 Autonomous Driving](https://github.com/hwkang0413/carla-ros2-autonomous-driving)

A perception, planning, and control pipeline in the CARLA simulator.

- Designed local path generation that chooses an avoidance direction from the obstacles ahead.
- Tuned the look-ahead distance and curvature parameters for stable steering in turns.
- Published the local path to RViz to debug the planner and controller in real time.

### [ADAS YOLO Object Detection](https://github.com/hwkang0413/adas-yolo-object-detection)

Accurate, low-latency 2D object detection for driver assistance.

- Compared YOLO11 models by speed and accuracy and selected YOLO11-Large.
- Reached **0.887 mAP@50-95** and about **150 FPS** on a GPU with TensorRT FP16, 7.5 times the target speed.

### [Civil Complaint AI Agent](https://github.com/hwkang0413/civil-complaint-ai-agent)

An AI agent that recommends departments for civil complaints and filters abusive ones.

- Built an end-to-end pipeline that uses LLM embeddings and vector search over past complaints, with **78.64% zero-shot accuracy** on data from Dalseo-gu, Daegu.
- Blurred abusive content and blocked repeated complaints to protect the officers who read them.

### Other Projects

- [Battery SOC Estimation with EKF](https://github.com/hwkang0413/battery-soc-estimation-ekf)
- [LKAS Cybersecurity TARA](https://github.com/hwkang0413/lkas-cybersecurity-tara)
- [Server Workload Automation](https://github.com/hwkang0413/server-workload-automation)

## Skills

| Area | Tools |
|---|---|
| Deep learning | **PyTorch**, TensorFlow |
| Robotics and simulation | **ROS 2**, CARLA |
| Programming languages | **Python**, C/C++ |
| Computer vision | OpenCV, Ultralytics |
| Optimization | TensorRT, CUDA |
| Databases | Qdrant, PostgreSQL |
| Deployment | Docker |

## Awards

| Date | Award |
|---|---|
| Jan 2026 | Grand Prize, Future Mobility track, Daegu Innovation Academy |
| Nov 2025 | Grand Prize, Upstage AI Agent Hackathon |
| Feb 2025 | Excellence Award (undergraduate), Korea Software Congress 2024 |
| Jul 2024 | Outstanding Presentation Paper Award, Korea Computer Congress 2024 |
| Jul 2023 | Encouragement Award, Digital Contents Society 2023 |

## Experience

| Period | Activity |
|---|---|
| Sep 2025 – Dec 2025 | Future Mobility program, Daegu Innovation Academy |
| Jan 2023 – Feb 2023 | Winter trainee, Electronics and Telecommunications Research Institute (ETRI) |
