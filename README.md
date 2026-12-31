# DirectX 11 Renderer

**개인 프로젝트** (2024.12 ~ 2025.07) | C++ / Win32 / Direct3D 11 / HLSL / Assimp / ImGui

![노을이 비치는 바다와 해안 지형을 함께 그린 렌더러 실행 화면](docs/images/renderer.jpg)

게임 엔진 없이 C++과 Direct3D 11로 실시간 렌더러를 만들었습니다. 셰이더와 GPU 자원을 관리하는 코드를 공통으로 두고 수면과 지형, 식생, 캐릭터 애니메이션을 구현했습니다. 캐릭터 모델과 애니메이션 클립, 텍스처는 외부 에셋을 사용했습니다.

[Notion 기술 포트폴리오와 시연 영상](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057) | [주요 구현](#01-주요-그래픽스-구현) | [프레임워크](#02-렌더링-프레임워크) | [기타 렌더링 기술](#03-기타-렌더링-기술) | [빌드와 조작법](#04-프로젝트-구조와-실행-방법)

[기본 데모](UnitTest/Main.cpp#L9-L25)에서는 바다를 배경으로 캐릭터를 움직일 수 있습니다. 지형과 식생은 별도 데모에서 실행했습니다. 아래에는 개발 당시 실행 화면과 이후에 같은 기능을 다시 실험하며 남긴 기록을 함께 실었습니다.

## 01. 주요 그래픽스 구현

### FFT Ocean Simulation

![파도의 굴곡을 따라 수면에 비치는 하늘과 햇빛](docs/images/ocean.jpg)

[파도의 움직임과 거품 보기](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057#421be883973b8198bb8fce01a9efd1dd)

파장이 같아도 파수 벡터 k가 바람과 이루는 각에 따라 파도의 세기가 달라집니다. Phillips Spectrum을 계산할 때는 파수 벡터와 바람 벡터를 정규화한 뒤 두 벡터의 내적을 제곱합니다. 두 방향이 나란하면 이 값은 1이고 직각이면 0입니다.

![초기 스펙트럼에서 수면의 높이와 수평 변위를 구하고 거품과 변위 맵을 만드는 과정](docs/images/ocean-spectrum.png)

그림 왼쪽의 초기 진폭은 복소 가우스 난수에 `√(P(k)/2)`를 곱해 구했습니다. 여기서 `P(k)`는 Phillips Spectrum입니다. 초기 진폭은 그대로 두고 시간에 따라 위상을 바꿉니다. 이렇게 구한 높이 스펙트럼 `H(k, t)`에서 X축과 Z축의 수평 변위 스펙트럼을 구합니다.

세 스펙트럼을 실제 수면의 높이와 수평 변위로 바꾸기 위해 GPU에서 2차원 IFFT를 실행했습니다. 행 방향으로 변환한 결과를 전치하면 열 방향의 데이터도 가로로 나란히 놓입니다. 이 상태에서 나머지 한 축을 변환하고 다시 전치해 변위 맵을 만들었습니다. 도메인 셰이더에서는 이 맵을 읽어 수면의 정점을 이동시킵니다.

두 점의 높이 차이가 같아도 수평 거리가 달라지면 수면의 기울기가 달라집니다. 그래서 이웃한 네 점에 높이와 수평 변위를 모두 반영한 뒤 두 접선의 외적으로 법선을 구했습니다. 이웃한 점들의 수평 변위 차이로 거품의 양을 정했습니다. 수면에 비치는 하늘의 색은 시선이 반사되는 방향으로 큐브 맵을 읽어 구합니다.

[초기 진폭](_Shaders/Ocean/Compute/PhilipsSpectrum.Initialize.hlsl#L37-L71) | [위상 갱신](_Shaders/Ocean/Compute/PhilipsSpectrum.Update.hlsl#L41-L61) | [2차원 IFFT](Framework/Environment/Ocean/OceanScape.cpp#L400-L424) | [법선](_Shaders/Ocean/Compute/NormalMapGenerator.hlsl#L62-L93) | [거품](_Shaders/Ocean/Compute/WaveFoamSimulation.hlsl#L66-L106) | [수면 렌더링](_Shaders/Ocean/OceanCascade.hlsl#L150-L239)

### Terrain Tessellation

| 근거리 | 원거리 |
| :---: | :---: |
| ![가까이에서 본 산의 경사면과 능선](docs/images/terrain-near.jpg) | ![같은 산을 멀리서 바라본 지형 전체](docs/images/terrain-far.jpg) |
| 도메인 셰이더 5,372,186회 호출 | 도메인 셰이더 415,172회 호출 |

2026년에 카메라 위치를 바꿔 가며 같은 지형의 도메인 셰이더 호출 수를 기록했습니다. 두 장면 모두 컬링 전에는 지형 셀이 25,600개였습니다.

카메라에서 멀리 떨어진 산을 가까운 경사면과 같은 밀도로 나누면 화면에 작게 보이는 부분에도 정점이 많이 생깁니다. 그래서 화면에서 크게 보이는 부분일수록 지형을 더 잘게 나눴습니다. 도메인 셰이더에서는 새로 생긴 정점의 UV 좌표로 높이 맵을 읽어 지형의 높이를 정합니다.

이때 패치의 중심에서 카메라까지의 거리를 기준으로 삼으면 이웃한 두 패치가 같은 변을 서로 다르게 나눌 수 있습니다. 두 패치가 공유하는 변의 양 끝점은 같습니다. 헐 셰이더(Hull Shader)에서는 이 두 점으로 변이 화면에서 차지하는 크기를 추정해 분할 계수를 정했습니다.

| 화면에 보이는 크기에 따라 분할 (LOD 적용) | LOD 미적용 |
| :---: | :---: |
| ![먼 능선의 삼각형이 성긴 와이어프레임](docs/images/terrain-lod-on.png) | ![먼 능선까지 촘촘하게 나뉜 와이어프레임](docs/images/terrain-lod-off.png) |

별도로 만든 [PN-Triangle 데모](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057#422be883973b8169ada5e95a21cb25dc)에서는 삼각형을 분할하면서 곡면을 만들었습니다. 세 꼭짓점의 위치와 법선으로 각 변에 제어점을 두 개씩 추가하고 내부에 한 점을 더 구했습니다. 이 열 개의 제어점으로 3차 베지에 곡면을 계산합니다.

[각 변의 분할 계수](_Shaders/Terrain/TerrainCellInstance.hlsl#L86-L126) | [투영 크기 계산](_Shaders/Terrain/Terrain.Func.Tesellation.hlsli#L17-L55) | [높이 맵 적용](_Shaders/Terrain/TerrainCellInstance.hlsl#L154-L178) | [PN-Triangle](_Shaders/_Practice/Tessellation/PNAENTriangle.hlsl#L82-L157)

### GPU Foliage

![높이와 경사에 따라 풀과 꽃이 분포한 산비탈](docs/images/foliage.jpg)

[카메라 이동에 따른 풀의 변화 보기](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057#422be883973b81728efbf8e39f9b9685)

CPU에서 일정한 간격으로 점을 찍은 뒤, 각 점의 위치와 풀의 크기를 난수로 조금씩 바꿨습니다. GPU는 풀을 지형 높이에 맞춰 배치하고 카메라 가까이에서는 한 포기당 사각형 세 장을 그리도록 했습니다.

기하 셰이더(Geometry Shader)에서는 밀도 맵과 각 점의 난수를 비교하고 지형의 경사와 고도를 확인해 풀을 그릴 위치를 골랐습니다. 카메라가 멀어지면 사각형 두 장을 교차해 그리다가 더 멀어지면 한 장만 카메라를 향하도록 했습니다. 카메라에서 멀어질수록 같은 면적에 그리는 풀의 수도 줄였습니다.

[점 생성](Framework/Environment/Foliage.cpp#L76-L98) | [밀도와 경사 판정](_Shaders/Terrain/Foliage/Foliage.Func.hlsli#L151-L184) | [높이와 거리별 표현](_Shaders/Terrain/Foliage/Foliage.hlsl#L33-L113)

### Skeletal Animation & 2D Blend Space

| 대기 | 걷기 | 달리기 |
| :---: | :---: | :---: |
| ![멈춰 선 캐릭터](docs/images/character-idle.png) | ![한쪽 발을 앞으로 내디디는 캐릭터](docs/images/character-walk.png) | ![팔을 굽히고 달리는 캐릭터](docs/images/character-run.png) |

[이동 방향과 속도에 따른 동작 전환 보기](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057#421be883973b8134b6fecdb39e3ca226)

앞으로 걷던 캐릭터가 오른쪽으로 방향을 틀면 옆으로 걷는 동작이 조금씩 섞입니다. 이동 방향과 속도에 따라 각 동작을 얼마나 섞을지 정하기 위해 2D Blend Space를 만들었습니다.

가로축은 좌우 속도, 세로축은 앞뒤 속도입니다. 원점에는 대기 동작을 놓았습니다. 앞뒤와 좌우 네 방향으로 원점에서 1만큼 떨어진 곳에 걷기 동작을, 4만큼 떨어진 곳에 달리기 동작을 배치했습니다. 이 아홉 지점을 들로네 삼각분할(Delaunay Triangulation)로 연결했습니다.

캐릭터의 좌우 속도와 앞뒤 속도를 좌표로 삼으면 2D Blend Space 위에 한 점이 정해집니다. 이 입력점이 속한 삼각형에서 세 꼭짓점의 동작을 얼마나 섞을지 무게중심 좌표로 구했습니다. 세 값의 합은 1이고, 이 비율로 세 동작을 섞었습니다.

삼각형을 찾을 때도 같은 값을 썼습니다. 세 값 중 하나가 `-Math::EPSILON`보다 작으면 해당 꼭짓점의 맞은편 변을 넘어 이웃한 삼각형에서 다시 계산합니다. 이웃한 삼각형이 없으면 입력점을 그 변에 투영해 양 끝점의 두 동작만 섞습니다.

Assimp로 읽은 애니메이션에서 뼈마다 위치와 회전, 크기를 추출해 저장했습니다. 실행 중에는 컴퓨트 셰이더에서 각 동작의 두 프레임 사이를 보간하고, 앞서 구한 비율로 동작을 섞어 뼈마다 변환 행렬을 계산합니다. 정점 셰이더는 뼈마다 정점을 변환한 뒤 각 뼈의 가중치에 따라 결과를 더합니다.

[애니메이션 변환](AssimpLoader/AssimpLoader/Converter/AnimationConverter.cpp#L227-L247) | [아홉 동작의 배치](UnitTest/Execute/CharacterMoveDemo/CharacterMoveDemo.cpp#L168-L198) | [이동 입력](Framework/Model/Animation/AnimationController.cpp#L217-L248) | [들로네 삼각분할](Framework/Model/Animation/AnimationBlendSpaceHelper.cpp#L29-L64) | [삼각형 탐색과 경계 처리](Framework/Model/Animation/AnimationBlendSpaceHelper.cpp#L401-L487) | [뼈 변환 행렬](_Shaders/Mesh/Animation/AnimationBoneMatrixCalc.hlsl#L26-L49) | [스키닝](_Shaders/Mesh/SkeletalMesh.hlsl#L137-L153)

## 02. 렌더링 프레임워크

### 초기화와 프레임 처리

`Window::Run`에서 Win32 창과 Direct3D 장치를 만들고 셰이더와 렌더 큐를 관리할 객체를 생성합니다. 이어서 `Main::Initialize`에서 선택한 데모를 초기화합니다.

```mermaid
flowchart LR
    A["창과 장치 생성"] --> B["데모 초기화"]
    B --> C["입력과 장면 갱신"]
    C --> D["장면 렌더링"]
    D --> E["GUI 표시와 Present"]
    E -->|다음 프레임| C
```

매 프레임 `Main::Tick`에서 캐릭터의 위치와 애니메이션, 수면을 갱신합니다. `RenderManager`가 렌더 큐에 등록된 대상을 그리면 그 위에 ImGui를 그리고 `Present`로 화면에 표시합니다.

[초기화와 메시지 처리](Framework/Systems/Window.cpp#L18-L63) | [프레임 처리](Framework/Systems/Window.cpp#L189-L217) | [캐릭터 데모 갱신](UnitTest/Execute/CharacterMoveDemo/CharacterMoveDemo.cpp#L22-L75)

### 렌더 큐와 재질 바인딩

캐릭터 Adam의 서브메시 일곱 개는 재질 세 개를 공유합니다. 같은 재질을 쓰는 서브메시를 연달아 그리면서도 매번 같은 상수 버퍼와 텍스처를 다시 설정하고 있었습니다.

렌더 큐에서는 같은 셰이더를 쓰는 대상을 재질별로 묶습니다. 묶음마다 재질을 한 번씩 설정하고 있어서 서브메시마다 반복하던 재질 설정을 없앴습니다. 정점 버퍼와 뼈, 위치 정보는 서브메시를 그릴 때마다 연결합니다.

Direct3D 11 WARP에서 Adam 한 명을 한 패스로 그리며 중복 설정을 제거하기 전후의 호출 수를 비교했습니다.

| 호출 | 변경 전 | 변경 후 |
| --- | ---: | ---: |
| 재질 설정 `BindToGpu` | 10회 | **3회** |
| 서브메시 그리기 `DrawIndexed` | 7회 | 7회 |

[셰이더와 재질별 분류](Framework/Renders/Renderable/RenderManager.cpp#L24-L76) | [서브메시별 자원 설정](Framework/Model/Mesh/SkeletalMeshSubset.cpp#L26-L38)

### HLSL 셰이더와 파이프라인 상태 관리

처음에는 Effect 파일에서 셰이더와 렌더링 상태를 함께 지정했습니다. 이후에는 C++에서 HLSL을 단계별로 컴파일하고 패스마다 어떤 셰이더와 상태를 적용할지 직접 지정하도록 바꿨습니다.

예를 들어 정적 메시를 그릴 때는 정점 셰이더와 픽셀 셰이더를 사용합니다. 지형을 그릴 때는 네 점을 한 패치로 묶어 입력하고 헐 셰이더와 도메인 셰이더를 추가합니다. `ShaderManager`에 이 구성을 등록해 두고 `RenderingShader::SetPass`에서 입력 레이아웃과 셰이더, 깊이 검사와 블렌딩 상태를 설정합니다.

[메시와 지형 셰이더 등록](Framework/Renders/Shader/ShaderManager.cpp#L454-L483) | [HLSL 컴파일](Framework/Renders/Shader/RenderingShader.cpp#L400-L425) | [패스 설정](Framework/Renders/Shader/RenderingShader.cpp#L212-L262)

### 컴퓨트 셰이더의 GPU 자원 관리

행 방향 IFFT에서 `IFFT_Result`에 쓴 값을 바로 다음 전치 패스에서 읽습니다. 그래서 이 텍스처에 쓰기용 뷰(UAV)와 읽기용 뷰(SRV)를 하나씩 만들어 뒀습니다. 행 방향 IFFT의 `Dispatch`를 호출한 뒤 `u0`에 연결한 UAV의 바인딩을 해제하고, 전치 패스를 시작할 때 `t0`에 SRV를 연결합니다.

자원을 연결하고 해제하는 코드는 `ComputeShader`에 모았습니다. `Dispatch` 호출 전에 `SetPass`에서 상수 버퍼와 SRV, UAV를 슬롯별로 연결하고, 호출 후에는 `ClearPass`에서 사용한 슬롯에 `nullptr`을 지정합니다.

[두 뷰 생성](Framework/Renders/RWTexture2DArray.cpp#L114-L164) | [IFFT 출력과 전치 입력](Framework/Environment/Ocean/OceanScape.cpp#L400-L412) | [슬롯별 바인딩과 해제](Framework/Renders/Shader/ComputeShader.cpp#L99-L154)

## 03. 기타 렌더링 기술

### Shadow Mapping

개발 당시 `ShadowDemo`에서 깊이 맵을 만들고 그림자를 표시한 결과입니다.

| 광원에서 본 깊이 맵 | 보정 전 | Bias 0.01 |
| :---: | :---: | :---: |
| ![광원 시점에서 바닥과 구의 깊이를 저장한 맵](docs/images/shadow-depth.png) | ![바닥과 구에 검은 줄무늬가 생긴 화면](docs/images/shadow-before.png) | ![깊이를 보정한 뒤 줄무늬가 줄고 바닥에 그림자가 드리운 화면](docs/images/shadow-bias.jpg) |

광원에서 본 깊이를 텍스처에 저장한 뒤, 카메라에 보이는 각 점을 광원 좌표계로 옮겨 깊이를 비교했습니다. 같은 표면에서도 두 깊이 값이 조금씩 달라 바닥과 구에 검은 줄무늬가 생겼습니다. 비교하기 전에 현재 점의 깊이에서 작은 값(Bias)을 빼서 줄무늬를 줄였습니다. 오른쪽은 Bias를 0.01로 설정했을 때의 모습입니다.

[그림자 시연 영상](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057#422be883973b81e8bffbcc5106397bd3) | [깊이 맵 생성](UnitTest/Execute/Shadow/ShadowDemo.cpp#L55-L79) | [깊이 비교와 보정](_Shaders/_Practice/Model/Model.Functions.hlsl#L308-L335)

### 개별 데모와 셰이더

| 기술 | 구현 내용 |
| --- | --- |
| [Instancing](UnitTest/Execute/028_InstancingDemo/Instancing_Vertex.cpp#L30-L57) | 인스턴스마다 다른 월드 행렬을 별도 버퍼에 담아 `DrawIndexedInstanced` 한 번으로 같은 메시를 여러 위치에 그렸습니다. [시연 영상](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057#422be883973b813f9f22d204d7342f2d) |
| [Bloom](_Shaders/PostEffect/PostEffect.hlsl#L282-L333) | 밝은 부분을 분리하고 가로와 세로 방향으로 차례로 가우시안 블러를 적용한 뒤 원본과 합쳤습니다. |
| [Toon Shading](_Shaders/_Practice/ToonShading/ToonShading.Lighting.hlsl#L45-L57) | 확산광의 밝기를 5단계와 10단계로 나눠 비교했습니다. 현재 셰이더에서 단계별로 나누는 식은 주석 처리돼 있습니다. |
| [Rim Lighting](_Shaders/_Practice/Model/Model.Functions.hlsl#L75-L97) | 시선과 표면의 법선이 이루는 각도, 빛의 방향에 따라 윤곽의 밝기를 조절했습니다. [시연 영상](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057#422be883973b8141ba95cc7d4ab4fbb0) |
| [Particle System](Framework/ParticleSystem/ParticleSystem.cpp#L83-L104) | 순환 버퍼에서 그릴 구간이 버퍼 끝을 넘어가면 끝부분과 앞부분을 나눠 그립니다. |
| [Weather](Framework/Environment/Weather/Precipitation.cpp#L41-L76) | 카메라를 따라 비가 내리는 영역을 옮기고 빗방울의 속도와 색상, 표시 거리를 조절했습니다. |

## 04. 프로젝트 구조와 실행 방법

| 경로 | 역할 |
| --- | --- |
| [UnitTest](UnitTest) | 실행할 데모 선택, 입력 처리, 장면 구성 |
| [Framework](Framework) | 창과 장치 초기화, 렌더 큐, 셰이더와 GPU 자원 관리, 지형과 애니메이션 |
| [_Shaders](_Shaders) | 그래픽스와 컴퓨트 셰이더, 공통 HLSL 함수 |
| [AssimpLoader](AssimpLoader) | 외부 모델과 애니메이션을 렌더러에서 읽을 형식으로 변환 |
| [_Models](_Models), [_Animations](_Animations), [_Materials](_Materials), [_Textures](_Textures) | 데모에서 사용하는 메시, 애니메이션, 재질, 텍스처 |
| [_Libraries](_Libraries) | Assimp, DirectXTex, ImGui, JsonCpp 헤더와 라이브러리 |

### 빌드 환경과 경로 설정

1. Direct3D 11을 지원하는 Windows PC에서 Visual Studio 2022의 **C++를 사용한 데스크톱 개발**, MSVC v143, Windows 10 SDK를 설치합니다. [U2411_DX.sln](U2411_DX.sln)을 열고 **Debug / x86**을 선택합니다.
2. [Framework](Framework/Framework.vcxproj)와 [AssimpLoader](AssimpLoader/AssimpLoader.vcxproj)의 일부 파일에 개발 PC의 절대 경로가 남아 있습니다. 출력 경로에서 `Debug` 폴더 앞에 있는 절대 경로를 `$(SolutionDir)`로 바꾸고, 추가 포함 디렉터리의 `vcpkg` 경로도 설치 위치에 맞게 확인합니다.
3. **UnitTest**를 시작 프로젝트로 지정합니다. 디버깅 작업 디렉터리는 `$(ProjectDir)`로 설정합니다. 셰이더와 에셋을 `UnitTest` 폴더 기준의 상대 경로로 읽습니다.
4. 솔루션에서 `UnitTest`를 빌드하면 `Framework`가 먼저 빌드되고 `Framework.lib`가 `UnitTest` 폴더에 복사됩니다. 빌드가 끝나면 **F5**로 실행합니다.

### CharacterMoveDemo 조작법

**마우스 왼쪽 버튼**을 누른 채 **W, A, S, D**로 캐릭터를 움직입니다. 이동하면서 **Ctrl**을 함께 누르면 달립니다.

[기본 데모 선택](UnitTest/Main.cpp#L9-L25) | [키 입력과 위치 갱신](UnitTest/Execute/CharacterMoveDemo/CharacterMoveDemo.cpp#L22-L75)
