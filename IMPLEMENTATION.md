# Chunsik Clone 구현 과정

## 개요

[choonsikdiary.com](https://www.choonsikdiary.com/)을 분석하여, 노트 배경 위에서 춘식이 3D 캐릭터가 마우스 클릭 위치로 이동하는 페이지를 클론 구현한 프로젝트입니다.

## 프롬프트 및 구현 과정

### 1단계: 원본 사이트 분석 (Playwright 활용)

**프롬프트:**
> https://www.choonsikdiary.com/ 을 playwright mcp 를 활용하여 분석하고, 캡처처럼 춘식이 캐릭터가 주변 마우스 클릭시 이동하는 페이지를 구현해줘

**분석 결과:**
- 원본 사이트는 **PlayCanvas 3D 엔진** 기반 (WebGL 캔버스 렌더링)
- 3D 모델: `chunsik.glb` (64개 본 스켈레톤 - 수염, 꼬리, 귀, 손, 다리)
- 애니메이션: 별도 GLB 파일로 분리 (`Run.glb`, `Idle_01.glb`, `Dance.glb` 등)
- 텍스처: Basis Universal 압축 포맷으로 제공 (`chunsik_01.basis`)
- 이동 방식: Raycast 클릭 → 목표 위치 설정 → lookAt + Quaternion Slerp 회전

**추출한 에셋:**
- `chunsik.glb` - 3D 모델 (141KB)
- `Run.glb`, `Idle_01.glb` 등 8개 애니메이션 GLB
- `chunsik_01.png` - UV 텍스처 (GPU에서 추출)
- `shadow.png` - 그림자 텍스처

### 2단계: 초기 2D 구현

처음에는 2D 스프라이트 방식으로 구현했으나, 원본과의 차이가 컸습니다.

### 3단계: 3D 캐릭터 전환

**프롬프트:**
> https://www.choonsikdiary.com/ 에서는 3d 형태의 춘식이가 이동하면서 뒷모습도 보이고 옆모습도 보이고 입체적인데 현재는 2D 가 움직이기만 해. 춘식이처럼 3d 캐릭터로 구현해줘.

**구현:**
- Three.js 기반 3D 씬 구성
- OrthographicCamera로 등각 투시 뷰
- GLTFLoader로 chunsik.glb 로드
- AnimationMixer로 Run/Idle 애니메이션 블렌딩

### 4단계: 360도 자연스러운 회전 구현

**프롬프트:**
> 실제 춘식이는 8방향이 아니라 드래깅으로 360도 움직일 때에도 자연스럽게 회전하는 모습을 보여주고 있어. playwright mcp 를 활용하여 확인하고 이를 구현하기 위해 어떤게 필요할지 고민하고 구현해줘.

**Playwright로 원본 코드 분석:**
- PlayerController 스크립트에서 `lookAt` + `quaternion.slerp` 방식 확인
- 이동 방향 벡터 → 목표 회전 생성 → Slerp 보간으로 부드러운 360도 회전

**구현 코드 핵심:**
```javascript
// 이동 방향으로 목표 회전 설정
lookTarget.set(pos.x + dir.x, 0, pos.z + dir.z);
const lookMatrix = new THREE.Matrix4();
lookMatrix.lookAt(pos, lookTarget, new THREE.Vector3(0, 1, 0));
targetQuaternion.setFromRotationMatrix(lookMatrix);

// Slerp로 부드러운 회전 보간
chunsikModel.quaternion.slerp(targetQuaternion, rotationSpeed * delta);
```

### 5단계: 텍스처 추출 문제 해결

**문제:** PlayCanvas는 Basis Universal 압축 텍스처만 제공하여 일반 PNG 다운로드 불가

**해결 과정:**
1. 일반 PNG URL → 404 에러
2. Headless Chrome에서 GPU 텍스처 읽기 시도 → ETC2 압축 해제 불가
3. `headless: false` + `--use-gl=angle`로 실제 GPU 사용
4. PlayCanvas 내부 shader blit + FBO readPixels로 RGBA 추출 성공
5. 추출된 텍스처의 미사용 UV 영역(검정 픽셀) → 노란색(#F4CF7A)으로 후처리

### 7단계: 사용자 경험 개선 및 버그 수정

**프롬프트:**
> 로컬환경 브라우저를 띄워서 현재 구현된 상황을 확인하고 문제점이 무엇인지 분석해서 수정해줘

**분석된 문제 및 해결:**
1. **시인성 개선**: OrthographicCamera의 `frustumSize`를 10에서 6으로 줄이고, 캐릭터 `desiredHeight`를 2.0에서 3.0으로 상향하여 캐릭터를 더 크게 볼 수 있도록 개선.
2. **이동 시 기울어짐 수정**: `lookAt` 대상의 Y 좌표를 0이 아닌 캐릭터의 현재 `pos.y`로 설정하여 캐릭터가 앞으로 숙여지는 현상 방지.
3. **타겟 마커 추가**: 클릭 지점에 빨간색 구체(`targetMarker`)를 생성하여 이동 목표를 시각적으로 확인 가능하게 함 (Y=0.1로 띄워 지면과의 간섭 방지).
4. **카메라 팔로우 최적화**: 카메라 `lerp` 계수를 0.05에서 0.03으로 조정하여 캐릭터 이동 시 더 부드럽고 자연스러운 추적 구현.

## 구현된 기능

- **3D 춘식이 캐릭터**: 애니메이션이 포함된 3D 모델 및 추출된 고해상도 텍스처 적용.
- **자연스러운 이동**: 클릭/드래그한 지점으로 Quaternion Slerp 기반 부드러운 회전과 함께 이동.
- **애니메이션 블렌딩**: Idle <-> Run 상태 간 부드러운 Fade in/out 전환.
- **노트 그리드 월드**: 캔버스 텍스처로 구현된 격자 무늬 배경과 각종 손글씨/낙서 데코레이션.
- **유연한 카메라**: 캐릭터를 부드럽게 따라가는 등각 투시(Orthographic) 카메라.
- **시각적 피드백**: 클릭 시 리플(Ripple) 효과 및 3D 타겟 마커, 캐릭터 발자국(Footprints) 시스템.

## 기술 스택

| 항목 | 원본 | 클론 |
|------|------|------|
| 3D 엔진 | PlayCanvas | Three.js |
| 모델 포맷 | GLB (PlayCanvas 런타임) | GLB (GLTFLoader) |
| 텍스처 | Basis Universal | PNG (GPU 추출) |
| 카메라 | Orthographic | Orthographic |
| 회전 | lookAt + slerp | lookAt + slerp |
| 애니메이션 | PlayCanvas Anim | Three.js AnimationMixer |

## 파일 구조

```
chunsik/
├── index.html          # 메인 애플리케이션 (Three.js)
├── package.json        # 프로젝트 설정
├── .gitignore
├── IMPLEMENTATION.md   # 구현 과정 문서 (이 파일)
└── assets/
    ├── chunsik.glb         # 3D 모델 (64-bone skeleton)
    ├── chunsik_01.png      # UV 텍스처
    ├── shadow.png          # 그림자 텍스처
    ├── Run.glb             # 달리기 애니메이션
    ├── Idle_01.glb         # 대기 애니메이션 1
    ├── Idle_02.glb         # 대기 애니메이션 1 (또는 2)
    ├── Dance.glb           # 댄스 애니메이션
    ├── Inmotion.glb        # 이동 중 애니메이션
    ├── Rolling.glb         # 구르기 애니메이션
    └── Surprise.glb        # 놀람 애니메이션
```


