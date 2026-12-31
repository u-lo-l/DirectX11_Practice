# DirectX 11 Renderer

게임 엔진 없이 C++, Win32, Direct3D 11, HLSL로 만든 실시간 렌더링 실습 프로젝트입니다. 셰이더와 GPU 리소스를 관리하는 공통 코드를 만들고 수면과 지형, 식생, 캐릭터 애니메이션을 구현했습니다. 모델과 텍스처에는 외부 에셋을 사용했습니다.

[실행 영상과 구현 설명](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057) | [캐릭터 이동](UnitTest/Execute/CharacterMoveDemo/CharacterMoveDemo.cpp) | [셰이더 자원 관리](Framework/Renders/Shader/ComputeShader.cpp#L99-L154)

![DirectX 11 렌더러 실행 화면](https://github.com/user-attachments/assets/cae56071-4c64-4cdf-a82e-d043db07ea6b)

## 주요 구현

| 기능 | 구현 내용 |
| --- | --- |
| FFT 수면 | 바람에 따른 파도 스펙트럼을 계산하고, 컴퓨트 셰이더에서 행 변환 → 전치 → 열 변환을 거쳐 수면의 높이와 수평 변위를 구했습니다. 변위 맵을 수면 메시와 거품 표현에 사용했습니다. |
| 지형과 테셀레이션 | 높이맵으로 지형을 만들고, 화면에 투영된 패치 변의 크기로 분할 수준을 조절했습니다. 별도 PN-Triangle 데모에서는 삼각형의 위치와 법선을 바탕으로 곡면을 만들었습니다. |
| 식생 | 높이맵을 읽어 풀을 지형에 맞춰 배치했습니다. 기하 셰이더에서는 카메라와의 거리에 따라 풀 한 포기를 사각형 한 장에서 세 장으로 그리도록 했습니다. |
| 스켈레탈 애니메이션 | Assimp로 불러온 애니메이션을 사용했습니다. 2D BlendSpace에서 샘플을 들로네 삼각분할로 연결하고, 입력을 포함하는 삼각형의 무게중심 좌표로 세 클립의 혼합 비율을 계산했습니다. |

셰이더는 Effect 기반 구조에서 HLSL 셰이더를 직접 컴파일하고 단계별로 바인딩하는 구조로 바꿨습니다. 그래픽스와 컴퓨트 셰이더의 실행을 구분하고, 버퍼와 텍스처, 렌더 타깃의 생성 및 바인딩은 공통 코드로 묶었습니다. 그림자 맵, 인스턴싱, 블룸도 별도로 구현했습니다.

## 코드 둘러보기

- [2D Blend Space](Framework/Model/Animation/AnimationBlendSpaceHelper.cpp#L401-L515)에서 이동 방향과 속도에 해당하는 점이 어느 삼각형에 속하는지 찾고, 세 꼭짓점에 배치한 동작을 얼마씩 섞을지 계산합니다.
- [렌더 큐](Framework/Renders/Renderable/RenderManager.cpp#L24-L76)에서는 같은 셰이더를 쓰는 대상을 재질별로 묶었습니다. 재질을 한 번 바인딩한 뒤 해당 재질을 쓰는 대상을 차례로 그립니다.
- [컴퓨트 셰이더](Framework/Renders/Shader/ComputeShader.cpp#L99-L154)는 상수 버퍼와 SRV, UAV를 슬롯별로 관리합니다. `Dispatch` 호출 전에는 각 자원을 지정한 슬롯에 연결하고, 호출 후에는 같은 슬롯을 순회하며 바인딩을 해제합니다.
- [수면 시뮬레이션](_Shaders/Ocean/Compute)과 [식생의 거리별 표현](_Shaders/Terrain/Foliage/Foliage.hlsl#L68-L113)은 HLSL로 구현했습니다.

## 기본 데모 실행

[UnitTest/Main.cpp](UnitTest/Main.cpp)에서 `CharacterMoveDemo`를 실행합니다. 마우스 왼쪽 버튼을 누른 채 **W, A, S, D**로 이동하고 **Ctrl**을 함께 누르면 달립니다. [캐릭터 설정](UnitTest/Execute/CharacterMoveDemo/CharacterMoveDemo.cpp#L168-L198)에서 대기 동작 하나와 네 방향의 걷기, 달리기 동작을 2D Blend Space에 배치했습니다.

1. Visual Studio 2022에서 [U2411_DX.sln](U2411_DX.sln)을 열고 `Debug | x86`을 선택합니다. 프로젝트의 기본 도구 집합은 MSVC v143입니다.
2. `Framework`와 `AssimpLoader` 프로젝트의 일부 파일에 개발 PC의 절대 경로가 남아 있습니다. 다른 위치에서 빌드할 때는 프로젝트 파일의 `U2411_DX`까지의 절대 출력 경로를 `$(SolutionDir)`로 바꿔 주세요.
3. `UnitTest`를 시작 프로젝트로 지정하고 작업 디렉터리를 `$(ProjectDir)`로 설정합니다. 셰이더와 모델, 애니메이션은 `UnitTest` 폴더를 기준으로 상대 경로에서 읽습니다.

> 영상을 촬영하고 성능을 측정할 때 빌드 번호를 남기지 않아 현재 코드와 같은 버전인지는 확인할 수 없습니다.
