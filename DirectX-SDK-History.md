# August 2009
* D3D11 RTM (+ DXGI 1.1, D2D, DirectWrite)
* Effects 11
* Direct3D Compute Shader Extensions (D3DCSX)
* New Samples
  * Basic Samples (BasicHLSL11, EmptyProject11, SimpleSample11)
  * Shadow Techniques (CascadedShadowMaps11, ContactHardeningShadows11, VarianceShadows11)
  * Compute Shader (BasicCompute11, ComputeShaderSort11, NBodyGravityCS11, OIT11)
  * Tessellation (DetailTessellation11, PNTriangles11, SimpleBezier11)
  * BC6H/BC7 Texture Compression (BC6HBC7EncoderDecoder11)
  * DDS File Format (DDSWithoutD3DX11)
  * Direct3D 10.1 (HDAO10.1, TransparencyAA10.1)
  * Windows 7 Touch Messages (WindowsTouch)
  * Games for Windows Showcase S.6 (Direct3D 10 Sample) (10BitScanout10)
* Update Samples
  * DDSWithoutD3DX
* Games for Windows Technical and Test Requirements Update
* XNA Test Case Tool Update 
* XNAMath 2.01
* DirectX SDK Utilities Updates
  * texconv10 replaced by texconvex
  * DXERR9 removed in favor of DXERR

# February 2010
* Updated PIX
  * Improved D3D11 support
  * Mesh viewer CSV export
  * texture viewer support for:
    * DXGI_FORMAT_D24_UNORM_S8_UINT
    * DXGI_FORMAT_R24G8_TYPELESS
    * DXGI_FORMAT_BC1_UNORM_SRGB
    * DXGI_FORMAT_BC2_UNORM_SRGB
    * DXGI_FORMAT_BC3_UNORM_SRGB
* XNAMath 2.02
* Enhance XAudio2 voice reuse (see XAudio2VoiceReuse sample)
* XAudio2 reverb and mixing performance improvements

# June 2010
* Updated PIX
  * PIX object naming via SetPrivateData
  * other
* Updated XNAMath to 2.03
* Version-less naming of cross-runtime data types
* Added D3DCreateBlob function to D3dcompiler_43.dll
* Added GetThreadGroupSize to ID3D11ShaderReflection
* Updated HLSL
  * updated (frexp)
  * added (printf), (errorf), (abort)
  * removed left-hand-side casting
* updated HLSL compiler
  * (/Od) implies (/Gfp)
  * added (/compress), (/decompress)
  * added (/Ni)
  * added @command.option.file feature
* D3D11 HLSL format conversion functions