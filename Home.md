DriveScene2Label은 주행 데이터를 업로드하고, 씬을 검색하고, VESPA가 만든 3D 박스를 검토하는 팀 프로젝트입니다.

## 라벨 검토와 다운로드

1. 데이터 목록에서 nuScenes 씬을 열고 완료된 라벨링 작업을 선택합니다.
2. 원본 예측은 **v0**에서 확인합니다. 편집할 버전을 선택하고 오검출 박스를 삭제 목록에 넣습니다.
3. 변경을 저장하면 날짜가 기록된 새 버전이 생깁니다. 원하는 버전을 골라 JSON을 내려받을 수 있습니다. 저장 중 다른 사람이 새 버전을 만들었다면 목록을 새로 읽고 변경을 확인합니다.

KITTI·A2D2·CamVid 화면에서는 데이터셋이 제공한 정답(GT)을 확인합니다. A2D2는 원본 2D 박스, CamVid는 픽셀별 클래스 마스크를 표시합니다.

## 모델 서빙과 실험 결과

일반 API는 여섯 카메라 각각의 이미지 특징을 열 가지 클래스의 검출에 재사용합니다. 로컬 TensorRT 실험 러너는 카메라 배치 6, 특징 공유, 혼합 FP16, GPU 입력 마스크 재사용을 결합합니다. 전체 씬 실험에서는 검출을 먼저 마친 뒤 SAM과 LiDAR로 3D 박스를 생성했습니다. [모델별 시간·GT·실험 한계](https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/643c4b5c47774ff09f24c13c9f933f93aa908869/experiments/vespa-frame-opt/README.md)

## 팀원이 확인할 곳

- [README](https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/release-version/README.md)에서 릴리스 구성과 실행 문서를 찾습니다.
- [백엔드 실험 보고서](https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/release-version/docs/backend-decisions-2026-12-01.md)에서 S3 검증, Redis, GPU 대기열을 선택한 이유와 실측값을 확인합니다.
- [GitHub Actions](https://github.com/DriveScene2Label-Team/DriveScene2Label/actions/workflows/ci.yml?query=branch%3Arelease-version)에서 확인하려는 커밋의 `verify` 작업을 열면 백엔드·프론트·브라우저 테스트 결과가 나옵니다.