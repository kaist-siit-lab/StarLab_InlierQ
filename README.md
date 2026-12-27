# Inlier-Centric Post-Training Quantization for Object Detection

This repository contains the official implementation of InlierQ, 26' ICLR: https://proceedings.iclr.cc/paper_files/paper/2026/file/e538b85e58030aabb69945990b7f4139-Paper-Conference.pdf

## What is Inlier?
We define an inlier as an activation vector at a spatial location where perturbing that vector has a strong effect on the detector’s predictions. At each layer, InlierQ computes a saliency score for each vector. For more details, please see our paper.

## Our Calibration using Inliers
- **W4A16 with AWQ**: We tune AWQ channel scales and per-group weight clipping thresholds to minimize reconstruction error on the selected inlier activation vectors.
- **W4A4 with SmoothQuant**: We choose smoothing scales over inliers, and then refine weight and activation quantization scales through layer-wise and block-wise reconstruction.

## Results

COCO val2017 accuracy with calibration seed 1005. All scores are on a 0-100 scale.

| Detector | Precision | AP | AP50 | AP75 |
| --- | --- | ---: | ---: | ---: |
| Faster R-CNN (ResNet-50) | FP32 | 37.9 | 58.1 | 41.2 |
| Faster R-CNN (ResNet-50) | W4A16 | 36.5 | 57.0 | 39.3 |
| Faster R-CNN (ResNet-50) | W4A4 | 35.2 | 55.5 | 38.0 |
| RetinaNet (RegNet-3.2GF) | FP32 | 39.0 | 58.4 | 41.9 |
| RetinaNet (RegNet-3.2GF) | W4A16 | 38.3 | 57.2 | 40.9 |
| RetinaNet (RegNet-3.2GF) | W4A4 | 35.9 | 53.9 | 38.6 |


On an RTX 4090 D at batch size 1, W4A4 runs 1.71x (Faster R-CNN) and 1.72x (RetinaNet) faster than FP16.
W4A16 reduces the model size by 48.1% and 55.8%, respectively.
See [Detector2D/README.md](Detector2D/README.md#inference-efficiency-on-rtx-4090-d) for the full latency and memory tables.


## Code

### [2D Object Detection](Detector2D/)

Both recipes support Faster R-CNN with ResNet-50 and RetinaNet with RegNet-3.2GF on COCO.

| Recipe | Implementation | Calibration and validation |
| --- | --- | --- |
| W4A16 with AWQ | [Detector2D/w4a16](Detector2D/w4a16/) | [calib_det2d_w4a16.sh](scripts/calib_det2d_w4a16.sh) |
| W4A4 with SmoothQuant | [Detector2D/w4a4](Detector2D/w4a4/) | [calib_det2d_w4a4.sh](scripts/calib_det2d_w4a4.sh) |


## Supported GPUs

- Calibration runs in PyTorch on CUDA GPUs supported by the environment in `Detector2D/setup.sh`.
- The W4A4 native backend (CUTLASS and fused INT4 kernels) and the latency benchmark are compiled for SM89 only (RTX 4090 / 4090 D).
- The W4A16 driver loads an SM89 cubin on RTX 4090 and a PTX fallback on other GPUs (compute capability 7.5 or newer).


## Environment

`Detector2D/setup.sh` installs these versions.

| Component | Version |
| --- | --- |
| Python | 3.10 |
| PyTorch | 2.0.1+cu118 |
| torchvision | 0.15.2+cu118 |
| mmcv-full | 1.7.2 |
| mmdet | 2.28.2 |
| nvcc | 11.8 or newer (for `scripts/build_native.sh`) |


## TODO
- [ ] Add W4A8 support.
- [ ] Add W8A8 support.
- [ ] Add 3D Object Detection support.

## Acknowledgements

본 연구는 2024년도 정부(과학기술정보통신부)의 재원으로 정보통신기획평가원의 지원을 받아 수행된 연구임

(RS-2024-00439020, 지속가능한 실시간 멀티모달 인터렉티브 생성 AI 개발, SW컴퓨팅산업원천기술개발사업 (SW스타랩))

## Citation

```bibtex
@inproceedings{kim2026inlier,
  title={Inlier-centric post-training quantization for object detection models},
  author={Kim, Minsu and Lee, Dongyeun and Yu, Jaemyung and Hur, Jiwan and Kim, Giseop and Kim, Junmo},
  booktitle={International Conference on Learning Representations},
  volume={2026},
  pages={141556--141567},
  year={2026}
}
```
