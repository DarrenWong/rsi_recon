# Roadside-Aided Drift Correction for Streaming Visual Reconstruction

As a vehicle travels through a city, small errors in camera motion estimates can accumulate and shift the reconstructed map. We use roadside LiDAR observations of the vehicle to correct this drift.

![Overview of roadside-aided drift correction in urban scenes](figures/contribution_overview.png)

## How it works

We match roadside vehicle tracks to the onboard GNSS positions. A pose graph combines the resulting position anchors with GNSS measurements and relative camera poses to place local point maps in a common geographic frame.

![System diagram showing how relative poses, GNSS and roadside anchors are combined](figures/framework_overview.png)

## Trajectories and 3D error

The left panels compare trajectories on Urban 1 and Urban 2. The right panels show per-frame 3D error on a logarithmic scale. Stars mark roadside stations and shaded intervals indicate accepted passes.

![Full-route trajectories and per-frame 3D errors for both urban recordings](figures/full_sequence_trajectory.png)

## Implementation

Our implementation will be publicly released to benefit the research community.
