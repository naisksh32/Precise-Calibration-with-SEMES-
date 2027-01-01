# S15P31A507

## 개요

비전 기반 2축(Y·Θ) 로봇 얼라인먼트 자동 보정 시스템 (SEMES × SSAFY)

- **목적:** QR 마커 3개가 붙은 플레이트 사진 1장으로 기준 위치 대비 Y·Θ 어긋남 추정
- **난제:** Y 이동과 Θ 회전이 이미지에서 모두 가로 이동으로 나타남
- **해결:** QR과 깊이가 다른 배경의 이동량 차이(시차)로 두 축을 분리
- **출력:** Y(mm)·Θ(°) 어긋남. 로봇 보정 명령은 부호를 반대로 적용
- **목표:** Y 0.05 mm 이하, Θ ±0.01°, 반복 보정 20회 이내

### 처리 흐름

1. 대략 정렬: 플레이트 주변 위상 상관
2. 정밀 정렬: QR·배경 영역별 IC-GN 서브픽셀 정합
3. 특징 계산: QR 평균 이동 `s`, 배경과의 시차 `d`
4. 자세 추정: 학습된 보정식을 역산해 Y·Θ 계산

### 구성

| 경로 | 내용 |
| --- | --- |
| `src/`, `include/` | 정렬 알고리즘과 예제 실행 파일 (C++17, OpenCV 3.4.15) |
| `STM32/` | 스테이지 모터 제어 펌웨어 (NUCLEO-F446RE) |
| `hardware/` | Raspberry Pi 카메라·스테이지 API·드라이버, 캘리브레이션, 촬영 도구, 3D 출력 부품 |
| `demo_web/` | Raspberry Pi 시연 웹 (저장된 보정 시나리오 재생) |
| `experiments/` | 팀원별 실험 코드와 결과 |
| `legacy/` | 이전 버전 코드 |
| `docs/` | 개발환경, Git 규칙, 시연 웹 명세 |

## Quick Start (Windows x64)

VS Code, CMake, Visual Studio Build Tools 2026(MSVC v141), OpenCV 3.4.15(`C:\opencv`, vc15)가 설치된 환경에서 프로젝트 루트의 PowerShell로 실행합니다.

```powershell
cmake -S . -B build -G "Visual Studio 18 2026" -A x64 -T v141 -DCMAKE_GENERATOR_INSTANCE="C:/Program Files (x86)/Microsoft Visual Studio/18/BuildTools" -DOpenCV_DIR="C:/opencv/build"
cmake --build build --config Release
.\build\Release\main.exe
```

처음 설치하는 팀원은 설치 체크리스트부터 진행하세요. 전체 설치 과정, PowerShell 줄바꿈 명령, 빌드 초기화와 문제 해결은 [Windows 개발환경 설정](docs/windows-setup.md)을 참고하세요.

