# E7 프로필 카드 자동 생성 매크로 v2 Pro (Android APK 프로젝트)

## v2 주요 업그레이드 내역
1. **12종 전체 도형 벡터 지원 (`ImageShapeAnalyzer.kt`)**
   - 사각형, 원, 삼각형, 직각삼각형, 마름모, 오각형, 육각형, 별, 하트, **초승달(Crescent)**, 십자가, **링(Ring)** 전체 렌더링 지원.
2. **윤곽선(Sobel Edge) 우선 배치 & 파스텔 반투명 블렌딩**
   - 머리카락 가닥, 속눈썹, 선글라스 테두리를 감지해 극단적으로 얇은 비율(1:8 ~ 1:18)의 도형과 초승달을 선을 따라 우선 배치합니다.
   - 낮은 투명도(20~50%) 도형 겹치기를 탐색해 26색 팔레트의 한계를 보완합니다.
3. **얼굴·눈 집중 영역(ROI) 브러시 지정 (`RoiBrushImageView.kt`)**
   - 앱에서 이미지를 고른 뒤 눈·얼굴 위를 손가락으로 칠하면 해당 영역에 오차 가중치(3.2배)를 부여해 레이어를 집중 투자합니다.
4. **회전 핸들 원호 드래그 (`AutoTouchAccessibilityService.kt`)**
   - 크기 조절뿐만 아니라 상단 회전 핸들을 계산된 각도(`rotationDeg`)만큼 원호 경로로 자동 드래그합니다.

## APK 빌드 방법
- GitHub 저장소에 파일 업로드 → **Actions** 탭 → **Build E7 Profile Card Macro v2 APK** → **Run workflow** → 하단 **Artifacts**에서 `app-debug.apk` 다운로드.
