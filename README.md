# ROS 2 camera-stream bridge

Three simulated camera sources, modelled on the scene types of a
traffic-camera system, published as ROS 2 image topics at 10 Hz
(9 topics) with a practice-level background-subtraction detector node
(not a neural network; low-contrast targets can be missed). No real
camera frames were used; local prototype only, production untouched.

Measured: verified 16 s run, 160 frames per camera.

Video: https://cnpcshangbo.github.io/assets/research/ros2-practice/cerra_cameras_ros2_demo.mp4

## Run

`bash run_demo.sh` runs the bridge and detector nodes in a ROS 2 Jazzy
Docker container.

## Honest label

ROS 2 practice project built in December 2026 (started 2026-12-22) in
Docker with simulated/synthetic input. No physical robot or real sensor
was used, and this is not prior work experience. Built with AI
coding-agent assistance; reviewed by Bo Shang.

Write-up (all five systems): https://cnpcshangbo.github.io/posts/2026/12/ros2-practice-five-systems/
Index of the five repos: https://github.com/cnpcshangbo/ros2-practice
