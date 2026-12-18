# Implementation of an Aerial Vision-Based-Localization System Using Image Segmentation and Feature Matching Algorithms

**Image Segmentation과 특징점 매칭 알고리즘을 활용한 Aerial Vision-Based-Localization 시스템 구현**

ASK 2025 학술발표대회 · 논문집 32권 1호, pp. 328–331  
김경민, 김재원, 설재훈, 권용현, 김영균

[Paper](https://www.manuscriptlink.com/society/kips/conference/ask2025/file/downloadSoConfManuscript/abs/KIPS_C2025A0035F)

## Overview

항공 영상과 사전에 확보한 위성 영상 간의 특징점 매칭을 통해 무인항공기(UAV)의 위치를 추정하는 연구이다.

건물 및 도로의 형상 정보를 분리하는 **Image Segmentation**과 관심영역(ROI) 기반의 특징점 매칭 및 클러스터링을 결합하여, 촬영 조건이 서로 다른 영상 간의 정합 성능을 개선하고자 하였다.

## Problem Statement

GNSS 신호는 장애물 및 전파 환경의 영향을 받으며, INS는 장시간 운용 시 누적 오차가 발생할 수 있다. 이를 보완하기 위해 항공 영상과 지도 데이터를 이용하는 독립적인 위치 추정 방식이 필요하다.

기존 Feature Matching은 촬영 시점, 계절, 조명 및 시점 차이로 인해 동일 지역에서도 대응 특징점이 부족하거나 잘못 매칭될 수 있다. 본 연구에서는 영상의 색상과 질감에만 의존하지 않고, **건물과 도로의 구조적 특징**을 활용하여 대응 영역을 찾는 방식을 제안한다.

## Method

### System Architecture

<p align="center">
  <a href="Image_Data/system-process.png"><img src="Image_Data/system-process.png" width="820" alt="Aerial visual localization system architecture"></a><br>
  <sub>Overall system architecture</sub>
</p>

1. **Image Input:** 지도 데이터(Map Data)와 위치 추정 대상 영상(UAV Image)을 준비한다.
2. **Image Segmentation:** 두 영상에서 건물과 도로를 분할하여 의미 정보를 포함한 마스크를 생성한다.
3. **Localization:** 분할 결과에서 특징점을 추출하고 매칭한 뒤, 대응 영역을 지도 영상 위에 추정한다.

### Image Segmentation

건물과 도로의 분할에 적합한 모델을 선정하기 위해 다음 세 가지 모델을 비교하였다.

- **YOLOv11-Seg:** 객체 탐지와 인스턴스 마스크 예측을 결합한 모델.
- **DeepLabV3:** Atrous Convolution과 ASPP를 활용해 다중 스케일 문맥 정보를 추출하는 모델.
- **SegFormer:** 계층적 Transformer 인코더와 MLP 디코더를 이용해 다양한 크기의 객체를 분할하는 모델.

가장 우수한 분할 성능을 보인 SegFormer를 최종 위치 추정 시스템의 Segmentation 모델로 선정하였다.

### Feature Matching & Localization

논문에서 제안한 위치 추정 과정은 다음과 같다.

1. 건물 및 도로의 Segmentation 결과 간 1차 특징점 매칭을 수행한다.
2. Mean-Shift Clustering을 이용해 매칭점의 분포를 분석하고, 영역 중심과 특징점 간의 거리를 바탕으로 새로운 ROI를 설정한다.
3. ROI 내부의 특징점 밀도를 계산하고, 두 번째 최근접 이웃까지의 거리 변화에 따라 DBSCAN의 거리 임계값(ε)을 선정하여 노이즈를 분리한다.
4. 가장 큰 클러스터 4개를 선정하고 중심좌표를 이용해 지도 영상상의 위치 추정 영역을 결정한다.

<p align="center">
  <a href="Image_Data/roi.png"><img src="Image_Data/roi.png" width="640" alt="Region of interest on segmentation mask and satellite image"></a><br>
  <sub>ROI estimation on segmented and original images</sub>
</p>

<p align="center">
  <a href="Image_Data/clustering.png"><img src="Image_Data/clustering.png" width="640" alt="Feature clustering and center point estimation"></a><br>
  <sub>Density-based clustering and center point estimation</sub>
</p>

## Experiments

### Dataset

AI Hub의 [위성영상 객체판독](https://www.aihub.or.kr/aihubdata/data/view.do?dataSetSn=73) 데이터를 사용하였다.

<div align="center">

| Item | Description |
|:---|:---:|
| Building | 1,393 images |
| Road | 1,271 images |
| Image / Label Format | PNG / JSON |
| Input Size | 1,024 × 1,024 |
| Training / Validation Split | 80% / 20% |

</div>

위 표는 논문에 제시된 데이터 구성이다. 지도 영상은 Google Earth의 약 1.9 km 상공 위성 영상을, UAV 영상은 데이터셋의 테스트 영상을 사용하였다.

### Evaluation

- **Segmentation:** 건물과 도로에 대한 Pixel Accuracy 및 Intersection over Union(IoU)을 비교하였다.
- **Localization:** 무작위로 선정한 100장의 영상에서 SIFT, AKAZE, ORB 특징점을 사용하여 네 가지 방식(기본 매칭, Segmentation 적용, 개선된 매칭 적용, 두 방법 결합)을 평가하였다.
- 위치 추정 정확도는 추정 영역과 기준 영역의 중첩 정도를 기준으로 평가하였다. 이는 Segmentation의 IoU와 구분되는 지표이다.

## Results

### Segmentation Performance

<div align="center">

| Class | Metric | YOLOv11-Seg | DeepLabV3 | SegFormer |
|:---|:---|---:|---:|---:|
| Building | Accuracy | 0.77 | 0.90 | **0.93** |
| Building | IoU | 0.54 | 0.62 | **0.85** |
| Road | Accuracy | 0.34 | 0.81 | **0.83** |
| Road | IoU | 0.09 | 0.49 | **0.74** |

</div>

<p align="center">
  <a href="Image_Data/segmentation-comparison.png"><img src="Image_Data/segmentation-comparison.png" width="520" alt="Building and road segmentation comparison across three models"></a><br>
  <sub>Qualitative comparison of segmentation models (cyan: building, orange: road)</sub>
</p>

SegFormer는 건물과 도로 모두에서 가장 높은 Accuracy와 IoU를 기록하였다. 특히 복잡한 건물 배치와 길게 이어진 도로 구조를 다른 모델보다 일관되게 분할하였다.

### Localization Performance

<div align="center">

| Feature | Baseline | Segmentation | Proposed Matching | Segmentation + Proposed Matching |
|:---|---:|---:|---:|---:|
| SIFT | 5.33% | 18.36% | 47.91% | **78.21%** |
| AKAZE | 7.63% | 12.22% | 17.64% | **74.88%** |
| ORB | 7.74% | 13.11% | 23.49% | **73.72%** |

</div>

<p align="center">
  <a href="Image_Data/localization-results.png"><img src="Image_Data/localization-results.png" width="520" alt="Localization results for three different aerial scenes"></a><br>
  <sub>Localization results (red: reference region, green: estimated region)</sub>
</p>

Segmentation과 개선된 특징점 매칭을 함께 적용한 방식이 세 특징점 알고리즘 모두에서 가장 높은 위치 추정 정확도를 나타냈다. 세 알고리즘의 결과를 평균한 정확도는 **75.60%**이며, SIFT에서 **78.21%**로 가장 높았다.

위 결과는 수집된 영상 데이터를 이용한 위치 영역 추정 실험에 대한 논문의 보고값이다.

## Repository Structure

```text
ASK2025_Visual-Localization/
├── Segmentation_Road&Building/
│   ├── DeepLabV3/
│   │   └── DeepLabV3_512.py
│   ├── Segformer/
│   │   ├── Segformer_building.ipynb
│   │   └── Segformer_road.ipynb
│   └── YOLOv11_Seg/
│       └── YOLOv11_Seg.ipynb
├── VL_System/
│   └── VL_System.py
├── Image_Data/
├── Reference/
│   └── reference
└── README.md
```

- `Segmentation_Road&Building/`: 세 모델의 학습, 검증 및 예측 코드.
- `VL_System/`: SegFormer 추론, OpenCV 기반 SIFT/KNN 매칭, ROI 재탐색, DBSCAN 클러스터링 및 영역 중첩률 계산을 포함한 위치 추정 구현 예시. 공개 스크립트의 ROI 확장 및 DBSCAN 설정은 위 논문의 제안 절차와 일부 다르다.

## Publication & Citation

Gyeongmin Kim, Jaewon Kim, **Jaehoon Seol**, Yonghyun Kwon, YoungGyun Kim. *Implementation of an Aerial Vision-Based-Localization System Using Image Segmentation and Feature Matching Algorithms.* ASK 2025 학술발표대회 논문집, 32(1), 328–331, 2025. [Paper](https://www.manuscriptlink.com/society/kips/conference/ask2025/file/downloadSoConfManuscript/abs/KIPS_C2025A0035F)

```bibtex
@inproceedings{kim2025aerial,
  title     = {Implementation of an Aerial Vision-Based-Localization System Using Image Segmentation and Feature Matching Algorithms},
  author    = {Kim, Gyeongmin and Kim, Jaewon and Seol, Jaehoon and Kwon, Yonghyun and Kim, YoungGyun},
  booktitle = {ASK 2025 학술발표대회 논문집},
  volume    = {32},
  number    = {1},
  pages     = {328--331},
  year      = {2025},
  url       = {https://www.manuscriptlink.com/society/kips/conference/ask2025/file/downloadSoConfManuscript/abs/KIPS_C2025A0035F}
}
```

## References

- [Full reference list](Reference/reference)
