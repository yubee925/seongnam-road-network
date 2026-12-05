# 성남시 도로 네트워크 경로 분석 (OSM)

OpenStreetMap에서 성남시 차량 도로망을 그래프로 불러와 **최단경로, 등시간권, 핵심 도로(매개 중심성)**를 분석했습니다.

2025년 2학기 **스마트교통물류** 수업 실습

## 결과 요약

| 분석 | 결과 |
|---|---|
| 도로망 규모 | 노드 4,944개, 엣지 13,183개 (2026년 12월 OSM 기준) |
| 가천대역 1번 출구 → 정자역 5번 출구 최단경로 | 거리 기준 **9,797m**, 30km/h 가정 시 **약 19.6분** |
| 거리 기준 vs 시간 기준 경로 | 거리는 거의 같고(9.8km) 대부분 성남대로를 이용. 시간 기준 경로가 약간 더 빠름 (자유 주행 8.7분 → 8.5분) |
| 가천대역에서 차로 갈 수 있는 범위 | 5분 약 31km², 10분 약 101km², 15분이면 성남시 교차로의 99% |
| 가장 핵심적인 도로 | **성남대로** (매개 중심성 약 0.21), 성남교·산성대로, 대왕판교로 |

## 도로망 구성

![network](image/network_overview.png)

## 가천대역 → 정자역 최단경로

![route](image/route_comparison.png)

## 등시간권 (5·10·15분)

동서보다 **남북 방향(성남대로·분당수서로)**으로 훨씬 멀리 뻗습니다.

![iso](image/isochrone.png)

## 매개 중심성 상위 5% 도로

![betweenness](image/betweenness.png)

## 분석 방법

- `osmnx`로 성남시 차량 도로망(`network_type="drive"`) 수집
- 엣지 속도: OSM 제한속도, 없으면 도로 등급별 평균 속도로 추정 → 주행시간 계산
- 최단경로: 거리(`length`)와 주행시간(`travel_time`)을 각각 가중치로 Dijkstra
- 등시간권: 출발 노드에서 주행시간 5·10·15분 이내 노드를 찾아 다각형으로 표시
- 매개 중심성: 노드 500개를 무작위로 골라 엣지 매개 중심성 근사

> 신호 대기·혼잡은 고려하지 않은 자유 주행 기준입니다.

## 실행 방법

```bash
pip install osmnx folium matplotlib
jupyter notebook seongnam_road_network.ipynb
```

`data/seongnam_drive.graphml`에 도로망을 저장해 두어 인터넷 없이 실행됩니다. 최신 도로망으로 다시 받으려면 노트북의 `REFRESH = True`로 바꾸세요.

## 데이터

도로망 © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL)

## 폴더 구조

```
seongnam_road_network.ipynb   분석 노트북
data/seongnam_drive.graphml   성남시 차량 도로망 (OSM)
image/                        그래프
result/route_map.html         두 경로 인터랙티브 지도
```
