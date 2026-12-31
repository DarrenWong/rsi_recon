<div align="center">

<h3>Roadside-Aided Drift Correction for Streaming Visual Reconstruction</h3>

<a href="2612.48154v1.pdf"><img src="https://img.shields.io/badge/Paper-PDF-b31b1b?logo=github&amp;logoColor=white" alt="Paper PDF (v1)"></a>
<a href="https://arxiv.org/abs/2612.48154"><img src="https://img.shields.io/badge/arXiv-2612.48154-b31b1b?logo=arxiv&amp;logoColor=white" alt="arXiv:2612.48154"></a>

</div>

As a vehicle travels through a city, small errors in camera motion estimates can accumulate and shift the reconstructed map. We use roadside LiDAR observations of the vehicle to correct this drift.

![Overview of roadside-aided drift correction in urban scenes](figures/contribution_overview.png)

## Reconstruction demo

[![Watch the Hong Kong reconstruction demo on YouTube](figures/demo.jpg)](https://youtu.be/1LfM2ltFIs4)

[**▶ Watch the full demo on YouTube**](https://youtu.be/1LfM2ltFIs4) · 45 seconds · [Download the offline player](./Demo.html?raw=true)

Double-click the downloaded HTML file to open it in your browser. Double-click the video for full screen.

The demo shows each camera view alongside the 3D reconstruction and compares the estimated trajectories with ground truth. Stars mark roadside LiDAR stations.

| Route | Watch on YouTube | Original clip |
| --- | --- | --- |
| Urban 1 · Hong Kong Science Park | [▶ 0:00](https://youtu.be/1LfM2ltFIs4?t=0) | [MP4 · 20.2 s](videos/science-park.mp4) |
| Urban 2 · Kowloon East | [▶ 0:20](https://youtu.be/1LfM2ltFIs4?t=20) | [MP4 · 24.7 s](videos/kowloon-east.mp4) |

## How it works

We match roadside vehicle tracks to the onboard GNSS positions. A pose graph combines the resulting position anchors with GNSS measurements and relative camera poses to place local point maps in a common geographic frame.

![System diagram showing how relative poses, GNSS and roadside anchors are combined](figures/framework_overview.png)

## Implementation

Our implementation will be publicly released to benefit the research community.
