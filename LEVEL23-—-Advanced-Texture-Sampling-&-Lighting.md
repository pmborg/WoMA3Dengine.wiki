# LEVEL 23 — Advanced Texture Sampling & Per-Pixel Lighting

<p align="center">
  <img src="https://raw.githubusercontent.com/pmborg/WoMA3Dengine/refs/heads/main/Image_Tutorial_Snapshot/DXEngine_023_WIN.png" width="900">
</p>

<h1 align="center">LEVEL 23 — Advanced Texture Sampling & Per-Pixel Lighting</h1>

Welcome to <b>Level 23</b> of the <b>WoMA3Dengine</b> tutorial series.


Welcome to **Level 23** of the WoMA3Dengine tutorial series.  
In this level you will:

- Create textured geometry (quad + triangle)
- Generate UV coordinates procedurally
- Compute per-triangle normals
- Implement per-pixel diffuse lighting
- Compare GPU hardware sampler vs software sampling
- Benchmark filtering performance
- Prepare for future PBR materials

---

# 🔷 Demo Overview

This demo renders **two objects**:

1. **A textured quad**  
   - Demonstrates 5 texture sampling modes  
     (Nearest, Bilinear, Trilinear, Cubic, Hardware)

2. **A textured + lit triangle**  
   - Uses per-pixel diffuse lighting  
   - Shows how normals affect shading  
   - Uses the texture from LEVEL22

---

# 🔽 1. Geometry Creation (C++)

<details><summary><b>Click to expand — CPU-side object creation</b></summary>

```cpp
#if DX_ENGINE_LEVEL >= 23
void ApplicationClass::initLightDemo(void* pContext)
{
    womalog("initLightDemo: DEMO-1\n");

    // ------------------------------------------------------------
    // TEXTURED QUAD (Square)
    // ------------------------------------------------------------
    {
        ModelTextureVertexType vertex;
        float X = 2.0f, Y = 1.0f, Z = 0;

        if (WOMA::AppSettings->DRIVER != DRIVER_GL3)
            CREATE_VERTEXVECTOR_SQUAD_MODEL_VERTICAL(My3thModelVertexVector1, X, Y, Z);
        else
            CREATE_VERTEXVECTOR_SQUAD_MODEL(My3thModelVertexVector1, X, Y, Z);

        MAP_XYtoUV_vertical(My3thModelVertexVector1, X, Y, Z);

        initLoadTexture3D(
            m_3th3DModel1,
            TEXT("engine/data/basics/Earth_Diffuse-LO2.png"),
            My3thModelVertexVector1,
            IndexSquarList2,
            SHADER_TEXTURE
        );
    }

    // ------------------------------------------------------------
    // TEXTURED + LIT TRIANGLE
    // ------------------------------------------------------------
    womalog("initLightDemo: DEMO-2\n");

    {
        float X = 1, Y = 1, Z = 1;
        ModelTextureLightVertexType vertex = { 0 };

        CREATE_VERTEXVECTOR_TRIANGLE_MODEL_OPTIMIZED(TriangLeLightVertexVector, X, Y, Z);
        MAP_XYtoUV(TriangLeLightVertexVector, X, Y, Z);

        // Compute normal once per triangle
        WOMA::vec3 normal = CalcNormals(&TriangLeLightVertexVector[0]);

        for (UINT i = 0; i < TriangLeLightVertexVector.size(); i++)
        {
            TriangLeLightVertexVector[i].nx = normal.x;
            TriangLeLightVertexVector[i].ny = -normal.y;
            TriangLeLightVertexVector[i].nz = normal.z;
        }

        initLoadTextureLight3D(
            m_3th3DModel2,
            LEVEL22_DEMO_TEXTURE,
            TriangLeLightVertexVector,
            IndexTriangleList,
            SHADER_TEXTURE_LIGHT
        );

        m_3th3DModel2->scale(3, 3, 3);
    }
}
#endif
```

</details>

---

# 🔽 2. Object Rendering (C++)

<details><summary><b>Click to expand — CPU-side render logic</b></summary>

```cpp
// LIGHT TUTORIAL DEMO:
#if DX_ENGINE_LEVEL >= 23 && defined SCENE_TEXTURE_LIGHT

{
    // Square:
    if (m_3th3DModel1)
    {
        if (m_Driver->RenderfirstTime)
        {
            float w = 8.0f;
            float h = w / 1.39f;
            m_3th3DModel1->Identity();
            m_3th3DModel1->scale(w, h, 1);
            m_3th3DModel1->translation(0, 0, -5);
        }

        m_3th3DModel1->Render(pContext);
    }

    // Triangle:
    if (m_3th3DModel2)
    {
        if (m_Driver->RenderfirstTime)
        {
            m_3th3DModel2->translation(0, 10, 0);
            m_3th3DModel2->scale(3, 3, 3);
        }

        m_3th3DModel2->Render(pContext);
    }
}
#endif
```

</details>

---

# 🎨 3. Pixel Shader (HLSL)

<details><summary><b>Click to expand — 023Light.hlsl</b></summary>

```hlsl
#include "TextureSampling.hlsli"

// Filtering modes:
// 0 = nearest
// 1 = bilinear
// 2 = trilinear
// 3 = cubic
// 4 = hardware (default)

float4 GetShaderTexture(Texture2D tex, float2 texCoords, uint mip, int mode)
{
    switch(mode)
    {
        case 0: return NearestInterpolation(SampleType, tex, texCoords);
        case 1: return BilinearInterpolation(SampleType, tex, texCoords);
        case 2: return TrilinearInterpolation(SampleType, tex, texCoords, mip);
        case 3: return CubicInterpolation(SampleType, tex, texCoords);
        default: return tex.Sample(SampleType, texCoords);
    }
}

float4 PS_Main(PSIn input) : SV_TARGET
{
    int mode = int(saturate(input.texCoords.x) * 5.0); // 0..4
    float4 texColor = GetShaderTexture(shaderTexture, input.texCoords, 0, mode);

    float lightIntensity = PSLightFunc2(input.normal);

    texColor.rgb *= saturate(emissiveColor + ambientColor + (lightIntensity * diffuseColor));
    texColor.a = 1;

    return texColor;
}
```

</details>

---

# 🧪 4. Texture Filtering Comparison

Each vertical strip uses a different sampler:

| Column | Filter Type           | Description |
|-------|------------------------|-------------|
| 1     | **Nearest**            | Pixelated, sharp edges |
| 2     | **Bilinear**           | Smooth, best balance |
| 3     | **Trilinear**          | Smooth across mip levels |
| 4     | **Cubic**              | Very smooth, best quality |
| 5     | **Hardware Sampler**   | GPU default (usually bilinear) |

### 📌 Visual Example (final render)

*(You will insert your engine screenshot here)*

---

# 🚀 5. Performance Benchmark

| Mode     | FULL HD FPS | 4K FPS |
|----------|-------------|--------|
| Nearest  | **13111**   | 8949   |
| Bilinear | **12945**   | 9334   |
| Trilinear| **12989**   | 8913   |
| Cubic    | **13141**   | 9940   |

### 🔍 Observations

- All software samplers run **extremely fast** due to optimized HLSL scalar math
- Cubic is surprisingly as fast as nearest → thanks to fused GPU ops
- Hardware sampler = similar to bilinear by default

---

# 📘 Level Summary

✔ Procedural quad + triangle generation  
✔ Auto UV mapping (XY or vertical mapping)  
✔ Per-triangle normals → per-pixel lighting  
✔ Software texture sampling (4 modes)  
✔ Hardware sampler comparison  
✔ Performance benchmark  
✔ Foundation for **PBR**, **normal mapping**, and **mipchain preview** in next levels  

---

# ▶️ Next Steps

### **LEVEL 24 — Normal Mapping (Tangent Space)**  
- Generate tangents/bitangents  
- Apply normal maps  
- Rewrite lighting in tangent space  

---

_Authored by Pedro Borges — WoMA3Dengine 2025_  
GitHub: https://github.com/pmborg/WoMA3Dengine
