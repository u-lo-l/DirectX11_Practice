# DirectX 11 Renderer

게임 엔진 없이 C++, Win32, Direct3D 11, HLSL로 만든 실시간 렌더링 실습 프로젝트입니다. 셰이더와 GPU 리소스를 관리하는 공통 코드를 만들고, 수면과 지형, 식생, 캐릭터 애니메이션을 개별 데모로 구현했습니다. 모델과 텍스처에는 외부 에셋을 사용했습니다.

**[기술 포트폴리오: 실행 영상과 구현 설명](https://u-lo-l.notion.site/DirectX11-Renderer-416be883973b81868062f27ece6d4057?source=copy_link)** | [포트폴리오에서 참조한 소스 버전](https://github.com/u-lo-l/DirectX11_Practice/tree/129e803ed1d767ac074df71565577a0b5a72c713)

![DirectX 11 렌더러 실행 화면](https://github.com/user-attachments/assets/cae56071-4c64-4cdf-a82e-d043db07ea6b)

## 주요 구현

| 기능 | 구현 내용 |
| --- | --- |
| FFT 수면 | 바람에 따른 파도 스펙트럼을 계산하고, 컴퓨트 셰이더에서 행 변환 → 전치 → 열 변환을 거쳐 수면의 높이와 수평 변위를 구했습니다. 변위 맵을 수면 메시와 거품 표현에 사용했습니다. |
| 지형과 테셀레이션 | 높이맵으로 지형을 만들고, 화면에 투영된 패치 변의 크기로 분할 수준을 조절했습니다. 별도 PN-Triangle 데모에서는 삼각형의 위치와 법선을 바탕으로 곡면을 만들었습니다. |
| 식생 | 높이맵을 읽어 식생의 배치 높이를 정하고, 지오메트리 셰이더에서 점을 여러 형태의 사각형으로 확장했습니다. |
| 스켈레탈 애니메이션 | Assimp로 불러온 애니메이션을 사용했습니다. 2D BlendSpace에서 샘플을 들로네 삼각분할로 연결하고, 입력을 포함하는 삼각형의 무게중심 좌표로 세 클립의 혼합 비율을 계산했습니다. |

셰이더는 Effect 기반 구조에서 HLSL 셰이더를 직접 컴파일하고 단계별로 바인딩하는 구조로 바꿨습니다. 그래픽스와 컴퓨트 셰이더의 실행을 구분하고, 버퍼와 텍스처, 렌더 타깃의 생성 및 바인딩은 공통 코드로 묶었습니다. 그림자 맵, 인스턴싱, 블룸도 별도로 구현했습니다.

## 코드 둘러보기

- [Framework](Framework): Win32 실행 구조, Direct3D 11 렌더링 코드와 GPU 리소스 관리
- [_Shaders](_Shaders): 그래픽스 및 컴퓨트 셰이더
- [UnitTest/Execute](UnitTest/Execute): 렌더링 데모
- [UnitTest/Main.cpp](UnitTest/Main.cpp): Win32 진입점과 데모 선택. 기본 선택은 `DelaunayTriangleDemo`입니다.

Visual Studio 2022용 솔루션은 [U2411_DX.sln](U2411_DX.sln)입니다. 솔루션에는 x86 구성이 있으며, 실행 프로젝트는 `UnitTest`입니다.

> 영상과 측정값은 촬영 당시 기록입니다. 포트폴리오에서 참조한 소스 버전과 동일한 빌드에서 나온 결과인지는 확인하지 않았습니다.
