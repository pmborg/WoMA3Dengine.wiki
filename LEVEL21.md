# |-- LEVEL21 --|  
### 🎯 Engine Hot Path Flow – *First 3D Color Models on Screen*

<p align="center">
  <img src="https://raw.githubusercontent.com/pmborg/WoMA3Dengine/refs/heads/main/Image_Tutorial_Snapshot/DXEngine_021.png">
</p>

Welcome to <b>Level 21</b> of the <b>WoMA3Dengine</b> tutorial series.

---

## 🧭 Table of Contents
- [Multi-Platform Entry Points](#-multi-platform-entry-points)
- [Initialization Sequence](#-initialization-sequence)
- [Model Creation Flow](#-model-creation-flow)
- [Main Loop Execution Flow](#-main-loop-execution-flow)
- [Frame Summary](#-frame-summary)
- [Output – Level 21](#-output--level-21)

---

## 🪟🐧🤖 Multi-Platform Entry Points

| Platform | Entry Function | Description |
|-----------|----------------|--------------|
| **Windows** | `int WINAPI WinMain(...)` | Standard Win32 entrypoint. |
| **Linux** | `int main(int argc, char* argv[])` | X11 + OpenGL entrypoint. |
| **Android** | `void android_main(android_app* state)` | NativeActivity entrypoint. |

All entrypoints converge into the **cross-platform core**:

---

# 🔷 1. Geometry Creation (C++)
<details>
<summary><b>Click to expand — CPU-side object creation</b></summary>

```cpp
{
#if DX_ENGINE_LEVEL >= 21 // COLOR SHADER
	{
		float X = 4, Y = 4, Z = 0;
		ModelColorVertexType vertex = {0};
		CREATE_VERTEXVECTOR_SQUAD_MODEL_OPTIMIZED(SquareColorVertexVector, X,Y,Z);

		float color;
		float Start = static_cast<float>(rand()) / (static_cast<float>(RAND_MAX/1));
		float End   = static_cast<float>(rand()) / (static_cast<float>(RAND_MAX/1));

		for (UINT i = 0; i < SquareColorVertexVector.size(); i++)
		{
			if (i == 0 || i == 3)
				color = End;
			else
				color = Start;

			SquareColorVertexVector[i].r = color;
			SquareColorVertexVector[i].g = color;
			SquareColorVertexVector[i].b = 0.6f;
		}

		CREATE_MODEL_IF_NOT_EXCEPTION(m_1stSquare3DColorModel, I_AM_3D, I_HAVE_NO_SHADOWS, I_HAVE_NO_SHADOWS);
		ASSERT(m_1stSquare3DColorModel->LoadColor(pContext, TEXT("m_1stSquare3DColorModel"),
			m_Driver, SHADER_COLOR, &SquareColorVertexVector, &IndexSquarList));
	}
#endif

	{
		float X = 1, Y = 1, Z = 1;
		ModelColorVertexType vertex = {0};
		CREATE_VERTEXVECTOR_TRIANGLE_MODEL_OPTIMIZED(TriangleColorVertexVector, X, Y, Z);

		for (UINT i = 0; i < TriangleColorVertexVector.size(); i++)
		{
			TriangleColorVertexVector[i].r = 0.0f;
			TriangleColorVertexVector[i].b = 0.0f;
			TriangleColorVertexVector[i].g = 1.0f;
		}

		CREATE_MODEL_IF_NOT_EXCEPTION(m_1stTriangle3DColorModel, I_AM_3D, I_HAVE_NO_SHADOWS, I_HAVE_NO_SHADOWS);
		ASSERT(m_1stTriangle3DColorModel->LoadColor(pContext, TEXT("m_1stTriangle3DColorModel"),
			m_Driver, SHADER_COLOR, &TriangleColorVertexVector, &IndexTriangleList));
	}
}
```
</details>

---

# 🔷 2. Object Rendering (C++)
<details>
<summary><b>Click to expand — CPU-side render logic</b></summary>

```cpp
{
#if defined ROTATE_SQUARE
	m_1stSquare3DColorModel->translation(0, -3, 0);
	m_1stSquare3DColorModel->rotateY(rY);
#endif

	m_1stSquare3DColorModel->Render(pContext);

	m_1stTriangle3DColorModel->translation(0, 6, -3);
	m_1stTriangle3DColorModel->Render(pContext);
}
```

</details>

---

# 🎨 3. Pixel Shader (HLSL)
<details>
<summary><b>Click to expand — 021Color.hlsl</b></summary>

```hlsl
// --------------------------------------------------------------------------------------------
// Filename: 021Color.hlsl
// --------------------------------------------------------------------------------------------
...
float4 PS_Main(PSIn input) : SV_TARGET
{
    return input.color;
}
```

</details>


<hr>

```cpp
|--LEVEL21--|
| ENRYPOINT | 		int WINAPI WinMain(_In_ HINSTANCE hInstance, _In_opt_ HINSTANCE hPrevInstance, _In_ LPSTR lpCmdLine, _In_ int nShowCmd)
					int main(int argc, char* argv[])
					void android_main(android_app* state)
| COMMON APP |			APPLICATION_MAIN(argc, argv);
| SYSTEM CLASS |			demo.APPLICATION_INIT_SYSTEM()
| WinSystemClass |				WinSystemClass::APPLICATION_INIT_SYSTEM()
									SystemClass::LoadAllGraphicAssets(pContext)
| ApplicationClass |					m_Application->Initialize(pContext, m_Driver)
											WOMA_APPLICATION_Initialize3D(pContext, Driver)
											------------------------------------------------
											ModelColorVertexType vertex = {0};
											CREATE_VERTEXVECTOR_SQUAD_MODEL_OPTIMIZED(SquareColorVertexVector, X,Y,Z);
											CREATE_MODEL_IF_NOT_EXCEPTION(m_1stSquare3DColorModel, I_AM_3D, I_HAVE_NO_SHADOWS, I_HAVE_NO_SHADOWS);	// Allocate the MODEL
											ASSERT (m_1stSquare3DColorModel->LoadColor(pContext, TEXT("m_1stSquare3DColorModel"), m_Driver, SHADER_COLOR, &SquareColorVertexVector, &IndexSquarList));

											ModelColorVertexType vertex = { 0 };
											CREATE_VERTEXVECTOR_TRIANGLE_MODEL_OPTIMIZED(TriangleColorVertexVector, X, Y, Z);	// Step 1: Setup all vertices positions: X, Y, Z
											CREATE_MODEL_IF_NOT_EXCEPTION(m_1stTriangle3DColorModel, I_AM_3D, I_HAVE_NO_SHADOWS, I_HAVE_NO_SHADOWS);	// Allocate the MODEL
											ASSERT(m_1stTriangle3DColorModel->LoadColor(pContext, TEXT("m_1stTriangle3DColorModel"), m_Driver, SHADER_COLOR, &TriangleColorVertexVector, &IndexTriangleList));	// LOAD the Model //UINT IndexTriangleList[] = {0,1,2};


| COMMON APP |			APPLICATION_MAIN(argc, argv);
| dxWinSystemClass |		Command = demo.APPLICATION_MAIN_LOOP()
								WinSystemClass::ProcessFrame()
									m_Driver->BeginScene(monIdx)
										m_deviceContext->ClearRenderTargetView(DX11windowsArray[monitorWindow].m_renderTargetView, driver_ClearColor);	// Clear the "back buffer":
										ClearDepthBuffer(m_deviceContext); 
										SetBackBufferRenderTarget(m_deviceContext, monitorWindow);
									m_Application->RenderScene(mainCtx, monIdx, m_Driver)
										AppRender(monitorIndex, dayLightFade, mainCtx)
											SkyAndDemos(monitorIndex, fadeLight, pContext)
												m_Driver->SetRasterizerState(pContext, CULL_NONE, FILL_SOLID);
												m_Driver->TurnOffAlphaBlending(pContext);
												m_SkyModel->translation(0, 0, 0);
												m_SkyModel->scale(20, 20, 20);
												m_SkyModel->RenderSky(pContext, CAMERA_SKY, fadeLight); // Camera with fixed position: 0,0,0: (CAMERA_SKY)
									(g_contextDriver ? g_contextDriver : m_Driver)->EndScene(monIdx)
										DX11windowsArray[USE_MONITOR].m_swapChain1->Present((m_VSYNC_ENABLED == 0) ? 0 : 1, presentFlags)
									
```

```cpp
|-- LEVEL21 --|
| ENRYPOINT |
|   int WINAPI WinMain(...)
|   int main(...)
|   void android_main(...)

| COMMON APP |
|   APPLICATION_MAIN(argc, argv);
| SYSTEM CLASS |
|   demo.APPLICATION_INIT_SYSTEM()
|     WinSystemClass::APPLICATION_INIT_SYSTEM()
|       SystemClass::LoadAllGraphicAssets(pContext)
| ApplicationClass |
|       m_Application->Initialize(pContext, m_Driver)
|         WOMA_APPLICATION_Initialize3D(pContext, Driver)
|         ------------------------------------------------
|         ModelColorVertexType vertex = {0};
|         CREATE_VERTEXVECTOR_SQUAD_MODEL_OPTIMIZED(...)
|         ...
|         ASSERT(m_1stSquare3DColorModel->LoadColor(...))
|         ...
| COMMON APP |
|   APPLICATION_MAIN(argc, argv);
| dxWinSystemClass |
|   Command = demo.APPLICATION_MAIN_LOOP()
|     WinSystemClass::ProcessFrame()
|       m_Driver->BeginScene(monIdx)
|       m_Application->RenderScene(mainCtx, monIdx, m_Driver)
|          AppRender(monitorIndex, dayLightFade, mainCtx)
|             SkyAndDemos(monitorIndex, fadeLight, pContext)
|       m_Driver->EndScene(monIdx)
|       DX11windowsArray[USE_MONITOR].m_swapChain1->Present(...)
```
