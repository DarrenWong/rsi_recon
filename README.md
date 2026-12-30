# Roadside-Aided Drift Correction for Streaming Visual Reconstruction

As a vehicle travels through a city, small errors in camera motion estimates can accumulate and shift the reconstructed map. We use roadside LiDAR observations of the vehicle to correct this drift.

![Overview of roadside-aided drift correction in urban scenes](figures/contribution_overview.png)

## Reconstruction demo

[**▶ Watch the full demo on YouTube**](https://youtu.be/1LfM2ltFIs4) · 45 seconds

The demo shows each camera view alongside the 3D reconstruction and compares the estimated trajectories with ground truth. Stars mark roadside LiDAR stations.

| Route | Watch on YouTube | Original clip |
| --- | --- | --- |
| Urban 1 · Hong Kong Science Park | [▶ 0:00](https://youtu.be/1LfM2ltFIs4?t=0) | [MP4 · 20.2 s](videos/science-park.mp4) |
| Urban 2 · Kowloon East | [▶ 0:20](https://youtu.be/1LfM2ltFIs4?t=20) | [MP4 · 24.7 s](videos/kowloon-east.mp4) |

## How it works

We match roadside vehicle tracks to the onboard GNSS positions. A pose graph combines the resulting position anchors with GNSS measurements and relative camera poses to place local point maps in a common geographic frame.

![System diagram showing how relative poses, GNSS and roadside anchors are combined](figures/framework_overview.png)

## Trajectories and 3D error

The left panels compare trajectories on Urban 1 and Urban 2. The right panels show per-frame 3D error on a logarithmic scale. Stars mark roadside stations and shaded intervals indicate accepted passes.

![Full-route trajectories and per-frame 3D errors for both urban recordings](figures/full_sequence_trajectory.png)

## Implementation

Our implementation will be publicly released to benefit the research community.
