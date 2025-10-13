# |-- LEVEL21 --|  
### 🎯 Engine Hot Path Flow – *First 3D Color Models on Screen*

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
| **Windows** | `int WINAPI WinMain(_In_ HINSTANCE hInstance, _In_opt_ HINSTANCE hPrevInstance, _In_ LPSTR lpCmdLine, _In_ int nShowCmd)` | Standard Win32 entrypoint. Initializes window, DirectX device, and message loop. |
| **Linux** | `int main(int argc, char* argv[])` | Console-based entrypoint, uses X11 + OpenGL initialization. |
| **Android** | `void android_main(android_app* state)` | NativeActivity entrypoint; integrates with Android app lifecycle. |

All entrypoints converge into the **cross-platform core**:

```cpp
WOMA_APPLICATION_Initialize3D(pContext, Driver);

#if DX_ENGINE_LEVEL >= 21
// --- DEMO 1: Square model -----------------------------------------------------
ModelColorVertexType vertex = { 0 };
CREATE_VERTEXVECTOR_SQUAD_MODEL_OPTIMIZED(SquareColorVertexVector, X, Y, Z); // Step 1: Vertex positions

for (UINT i = 0; i < SquareColorVertexVector.size(); i++)                     // Step 2: Assign colors
{
    SquareColorVertexVector[i].r = color;   // Red
    SquareColorVertexVector[i].g = 0.6f;    // Green
    SquareColorVertexVector[i].b = 0.6f;    // Blue
}

CREATE_MODEL_IF_NOT_EXCEPTION(m_1stSquare3DColorModel, I_AM_3D, I_HAVE_NO_SHADOWS, I_HAVE_NO_SHADOWS);
m_1stSquare3DColorModel->LoadColor(pContext, TEXT("m_1stSquare3DColorModel"),
    m_Driver, SHADER_COLOR, &SquareColorVertexVector, &IndexSquarList);

// --- DEMO 2: Triangle model ---------------------------------------------------
ModelColorVertexType vertex2 = { 0 };
CREATE_VERTEXVECTOR_TRIANGLE_MODEL_OPTIMIZED(TriangleColorVertexVector, X, Y, Z);
for (UINT j = 0; j < TriangleColorVertexVector.size(); j++)
{
    TriangleColorVertexVector[j].r = 0.0f;
    TriangleColorVertexVector[j].g = 1.0f;
    TriangleColorVertexVector[j].b = 0.0f;
}

CREATE_MODEL_IF_NOT_EXCEPTION(m_1stTriangle3DColorModel, I_AM_3D, I_HAVE_NO_SHADOWS, I_HAVE_NO_SHADOWS);
m_1stTriangle3DColorModel->LoadColor(pContext, TEXT("m_1stTriangle3DColorModel"),
    m_Driver, SHADER_COLOR, &TriangleColorVertexVector, &IndexTriangleList);
#endif
```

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
