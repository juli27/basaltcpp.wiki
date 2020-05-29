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