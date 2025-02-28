This page tracks which Direct3D 9 API functions and interfaces have their
functionality implemented in the Basalt gfx API and d3d9 backend.

~~Strikethrough text~~ signals that this functionality won't be made accessible
through the gfx API.

# Functions
* [ ] D3DPERF_BeginEvent
* [ ] D3DPERF_EndEvent
* [ ] D3DPERF_GetStatus
* [x] ~~D3DPERF_QueryRepeatFrame~~
* [ ] D3DPERF_SetMarker
* [ ] D3DPERF_SetOptions
* [x] ~~D3DPERF_SetRegion~~
* [x] Direct3DCreate9

# Interfaces
## IDirect3D9
* [ ] CheckDepthStencilMatch
  * [x] Adapter
  * [x] DeviceType
    * [x] ~~D3DDEVTYPE_NULLREF~~
    * [x] ~~D3DDEVTYPE_REF~~
    * [x] ~~D3DDEVTYPE_SW~~
  * [x] AdapterFormat
  * [ ] RenderTargetFormat
    * [x] ~~D3DFMT_UNKNOWN~~
    * [x] ~~D3DFMT_R8G8B8~~
    * [x] D3DFMT_A8R8G8B8
    * [x] D3DFMT_X8R8G8B8
    * [x] D3DFMT_R5G6B5
    * [x] D3DFMT_X1R5G5B5
    * [x] D3DFMT_A1R5G5B5
    * [ ] D3DFMT_A4R4G4B4
    * [x] ~~D3DFMT_R3G3B2~~
    * [ ] D3DFMT_A8
    * [x] ~~D3DFMT_A8R3G3B2~~
    * [x] ~~D3DFMT_X4R4G4B4~~
    * [ ] D3DFMT_A2B10G10R10
    * [x] ~~D3DFMT_A8B8G8R8~~
    * [ ] D3DFMT_X8B8G8R8
    * [ ] D3DFMT_G16R16
    * [x] D3DFMT_A2R10G10B10
    * [ ] D3DFMT_A16B16G16R16
    * [x] ~~D3DFMT_A8P8~~
    * [x] ~~D3DFMT_P8~~
    * [ ] D3DFMT_L8
    * [x] ~~D3DFMT_A8L8~~
    * [x] ~~D3DFMT_A4L4~~
    * [x] ~~D3DFMT_V8U8~~
    * [x] ~~D3DFMT_L6V5U5~~
    * [x] ~~D3DFMT_X8L8V8U8~~
    * [ ] D3DFMT_Q8W8V8U8
    * [x] ~~D3DFMT_V16U16~~
    * [x] ~~D3DFMT_A2W10V10U10~~
    * [x] ~~D3DFMT_UYVY~~
    * [x] ~~D3DFMT_R8G8_B8G8~~
    * [x] ~~D3DFMT_YUY2~~
    * [x] ~~D3DFMT_G8R8_G8B8~~
    * [x] ~~D3DFMT_DXT1~~
    * [x] ~~D3DFMT_DXT2~~
    * [x] ~~D3DFMT_DXT3~~
    * [x] ~~D3DFMT_DXT4~~
    * [x] ~~D3DFMT_DXT5~~
    * [ ] D3DFMT_L16
    * [x] ~~D3DFMT_VERTEXDATA~~
    * [x] ~~D3DFMT_INDEX16~~
    * [x] ~~D3DFMT_INDEX32~~
    * [ ] D3DFMT_Q16W16V16U16
    * [x] ~~D3DFMT_MULTI2_ARGB8~~
    * [ ] D3DFMT_R16F
    * [ ] D3DFMT_G16R16F
    * [ ] D3DFMT_A16B16G16R16F
    * [ ] D3DFMT_R32F
    * [ ] D3DFMT_G32R32F
    * [ ] D3DFMT_A32B32G32R32F
    * [x] ~~D3DFMT_CxV8U8~~
  * [ ] DepthStencilFormat
    * [ ] D3DFMT_D16_LOCKABLE
    * [x] ~~D3DFMT_D32~~
    * [x] ~~D3DFMT_D15S1~~
    * [x] D3DFMT_D24S8
    * [x] D3DFMT_D24X8
    * [x] ~~D3DFMT_D24X4S4~~
    * [x] D3DFMT_D16
    * [ ] D3DFMT_D32F_LOCKABLE
    * [x] ~~D3DFMT_D24FS8~~
* [ ] CheckDeviceFormat
  * [x] Adapter
  * [x] DeviceType
    * [x] ~~D3DDEVTYPE_NULLREF~~
    * [x] ~~D3DDEVTYPE_REF~~
    * [x] ~~D3DDEVTYPE_SW~~
  * [x] AdapterFormat
  * [ ] Usage
    * [ ] D3DUSAGE_AUTOGENMIPMAP
    * [x] D3DUSAGE_DEPTHSTENCIL
    * [ ] D3DUSAGE_DMAP
    * [ ] D3DUSAGE_DYNAMIC
    * [ ] D3DUSAGE_RENDERTARGET
    * [x] ~~D3DUSAGE_SOFTWAREPROCESSING~~
    * [ ] D3DUSAGE_QUERY_FILTER
    * [ ] D3DUSAGE_QUERY_LEGACYBUMPMAP
    * [ ] D3DUSAGE_QUERY_POSTPIXELSHADER_BLENDING
    * [ ] D3DUSAGE_QUERY_SRGBREAD
    * [ ] D3DUSAGE_QUERY_SRGB_WRITE
    * [ ] D3DUSAGE_QUERY_VERTEXTEXTURE
    * [ ] D3DUSAGE_QUERY_WRAPANDMIP
  * [ ] RType
    * [x] D3DRTYPE_SURFACE
    * [ ] D3DRTYPE_VOLUME
    * [ ] D3DRTYPE_TEXTURE
    * [ ] D3DRTYPE_VOLUMETEXTURE
    * [ ] D3DRTYPE_CUBETEXTURE
    * [x] ~~D3DRTYPE_VERTEXBUFFER~~
    * [x] ~~D3DRTYPE_INDEXBUFFER~~
  * [ ] CheckFormat
    * [x] ~~D3DFMT_UNKNOWN~~
    * [ ] D3DFMT_R8G8B8
    * [ ] D3DFMT_A8R8G8B8
    * [ ] D3DFMT_X8R8G8B8
    * [ ] D3DFMT_R5G6B5
    * [ ] D3DFMT_X1R5G5B5
    * [ ] D3DFMT_A1R5G5B5
    * [ ] D3DFMT_A4R4G4B4
    * [ ] D3DFMT_R3G3B2
    * [ ] D3DFMT_A8
    * [ ] D3DFMT_A8R3G3B2
    * [ ] D3DFMT_X4R4G4B4
    * [ ] D3DFMT_A2B10G10R10
    * [ ] D3DFMT_A8B8G8R8
    * [ ] D3DFMT_X8B8G8R8
    * [ ] D3DFMT_G16R16
    * [ ] D3DFMT_A2R10G10B10
    * [ ] D3DFMT_A16B16G16R16
    * [ ] D3DFMT_A8P8
    * [ ] D3DFMT_P8
    * [ ] D3DFMT_L8
    * [ ] D3DFMT_A8L8
    * [ ] D3DFMT_A4L4
    * [ ] D3DFMT_V8U8
    * [ ] D3DFMT_L6V5U5
    * [ ] D3DFMT_X8L8V8U8
    * [ ] D3DFMT_Q8W8V8U8
    * [ ] D3DFMT_V16U16
    * [ ] D3DFMT_A2W10V10U10
    * [ ] D3DFMT_UYVY
    * [ ] D3DFMT_R8G8_B8G8
    * [ ] D3DFMT_YUY2
    * [ ] D3DFMT_G8R8_G8B8
    * [ ] D3DFMT_DXT1
    * [ ] D3DFMT_DXT2
    * [ ] D3DFMT_DXT3
    * [ ] D3DFMT_DXT4
    * [ ] D3DFMT_DXT5
    * [ ] D3DFMT_D16_LOCKABLE
    * [x] D3DFMT_D32
    * [x] D3DFMT_D15S1
    * [x] D3DFMT_D24S8
    * [x] D3DFMT_D24X8
    * [x] D3DFMT_D24X4S4
    * [x] D3DFMT_D16
    * [ ] D3DFMT_D32F_LOCKABLE
    * [x] D3DFMT_D24FS8
    * [ ] D3DFMT_L16
    * [x] ~~D3DFMT_VERTEXDATA~~
    * [x] ~~D3DFMT_INDEX16~~
    * [x] ~~D3DFMT_INDEX32~~
    * [ ] D3DFMT_Q16W16V16U16
    * [ ] D3DFMT_MULTI2_ARGB8
    * [ ] D3DFMT_R16F
    * [ ] D3DFMT_G16R16F
    * [ ] D3DFMT_A16B16G16R16F
    * [ ] D3DFMT_R32F
    * [ ] D3DFMT_G32R32F
    * [ ] D3DFMT_A32B32G32R32F
    * [ ] D3DFMT_CxV8U8
* [ ] CheckDeviceFormatConversion
  * [ ] Adapter
  * [ ] DeviceType
  * [ ] SourceFormat
  * [ ] TargetFormat
* [ ] CheckDeviceMultiSampleType
  * [x] Adapter
  * [x] DeviceType
    * [x] ~~D3DDEVTYPE_NULLREF~~
    * [x] ~~D3DDEVTYPE_REF~~
    * [x] ~~D3DDEVTYPE_SW~~
  * [ ] SurfaceFormat
    * [x] ~~D3DFMT_UNKNOWN~~
    * [x] ~~D3DFMT_R8G8B8~~
    * [x] D3DFMT_A8R8G8B8
    * [x] D3DFMT_X8R8G8B8
    * [x] D3DFMT_R5G6B5
    * [x] D3DFMT_X1R5G5B5
    * [x] D3DFMT_A1R5G5B5
    * [ ] D3DFMT_A4R4G4B4
    * [x] ~~D3DFMT_R3G3B2~~
    * [ ] D3DFMT_A8
    * [x] ~~D3DFMT_A8R3G3B2~~
    * [x] ~~D3DFMT_X4R4G4B4~~
    * [ ] D3DFMT_A2B10G10R10
    * [x] ~~D3DFMT_A8B8G8R8~~
    * [ ] D3DFMT_X8B8G8R8
    * [ ] D3DFMT_G16R16
    * [x] D3DFMT_A2R10G10B10
    * [ ] D3DFMT_A16B16G16R16
    * [x] ~~D3DFMT_A8P8~~
    * [x] ~~D3DFMT_P8~~
    * [ ] D3DFMT_L8
    * [x] ~~D3DFMT_A8L8~~
    * [x] ~~D3DFMT_A4L4~~
    * [x] ~~D3DFMT_V8U8~~
    * [x] ~~D3DFMT_L6V5U5~~
    * [x] ~~D3DFMT_X8L8V8U8~~
    * [ ] D3DFMT_Q8W8V8U8
    * [x] ~~D3DFMT_V16U16~~
    * [x] ~~D3DFMT_A2W10V10U10~~
    * [x] ~~D3DFMT_UYVY~~
    * [x] ~~D3DFMT_R8G8_B8G8~~
    * [x] ~~D3DFMT_YUY2~~
    * [x] ~~D3DFMT_G8R8_G8B8~~
    * [x] ~~D3DFMT_DXT1~~
    * [x] ~~D3DFMT_DXT2~~
    * [x] ~~D3DFMT_DXT3~~
    * [x] ~~D3DFMT_DXT4~~
    * [x] ~~D3DFMT_DXT5~~
    * [ ] D3DFMT_D16_LOCKABLE
    * [x] ~~D3DFMT_D32~~
    * [x] ~~D3DFMT_D15S1~~
    * [x] D3DFMT_D24S8
    * [x] D3DFMT_D24X8
    * [x] ~~D3DFMT_D24X4S4~~
    * [x] D3DFMT_D16
    * [ ] D3DFMT_D32F_LOCKABLE
    * [x] ~~D3DFMT_D24FS8~~
    * [ ] D3DFMT_L16
    * [x] ~~D3DFMT_VERTEXDATA~~
    * [x] ~~D3DFMT_INDEX16~~
    * [x] ~~D3DFMT_INDEX32~~
    * [ ] D3DFMT_Q16W16V16U16
    * [x] ~~D3DFMT_MULTI2_ARGB8~~
    * [ ] D3DFMT_R16F
    * [ ] D3DFMT_G16R16F
    * [ ] D3DFMT_A16B16G16R16F
    * [ ] D3DFMT_R32F
    * [ ] D3DFMT_G32R32F
    * [ ] D3DFMT_A32B32G32R32F
    * [x] ~~D3DFMT_CxV8U8~~
  * [x] Windowed
  * [ ] MultiSampleType
    * [x] D3DMULTISAMPLE_NONE
    * [ ] D3DMULTISAMPLE_NONMASKABLE
    * [x] D3DMULTISAMPLE_2_SAMPLES
    * [x] D3DMULTISAMPLE_3_SAMPLES
    * [x] D3DMULTISAMPLE_4_SAMPLES
    * [x] D3DMULTISAMPLE_5_SAMPLES
    * [x] D3DMULTISAMPLE_6_SAMPLES
    * [x] D3DMULTISAMPLE_7_SAMPLES
    * [x] D3DMULTISAMPLE_8_SAMPLES
    * [x] D3DMULTISAMPLE_9_SAMPLES
    * [x] D3DMULTISAMPLE_10_SAMPLES
    * [x] D3DMULTISAMPLE_11_SAMPLES
    * [x] D3DMULTISAMPLE_12_SAMPLES
    * [x] D3DMULTISAMPLE_13_SAMPLES
    * [x] D3DMULTISAMPLE_14_SAMPLES
    * [x] D3DMULTISAMPLE_15_SAMPLES
    * [x] D3DMULTISAMPLE_16_SAMPLES
  * [x] ~~qQualityLevels~~
* [x] CheckDeviceType
  * [x] DeviceType
    * [x] ~~D3DDEVTYPE_NULLREF~~
    * [x] ~~D3DDEVTYPE_REF~~
    * [x] ~~D3DDEVTYPE_SW~~
* [ ] CreateDevice
  * [x] Adapter
  * [x] DeviceType
    * [x] ~~`D3DDEVTYPE_NULLREF`~~
    * [x] ~~`D3DDEVTYPE_REF`~~
    * [x] ~~`D3DDEVTYPE_SW`~~
  * [x] hFocusWindow
  * [ ] BehaviorFlags
    * [x] ~~`D3DCREATE_FPU_PRESERVE`~~
    * [ ] `D3DCREATE_MULTITHREADED`
    * [ ] `D3DCREATE_PUREDEVICE`
    * [x] ~~`D3DCREATE_SOFTWARE_VERTEXPROCESSING`~~
    * [x] `D3DCREATE_HARDWARE_VERTEXPROCESSING`
    * [x] ~~`D3DCREATE_MIXED_VERTEXPROCESSING`~~
    * [x] ~~`D3DCREATE_DISABLE_DRIVER_MANAGEMENT`~~
    * [ ] `D3DCREATE_ADAPTERGROUP_DEVICE`
    * [x] ~~`D3DCREATE_DISABLE_DRIVER_MANAGEMENT_EX`~~
    * [ ] `D3DCREATE_NOWINDOWCHANGES`
  * [ ] pPresentationParameters
    * [x] BackBufferWidth
    * [x] BackBufferHeight
    * [x] BackBufferFormat
    * [ ] BackBufferCount
    * [ ] MultiSampleType
      * [x] `D3DMULTISAMPLE_NONE`
      * [ ] `D3DMULTISAMPLE_NONMASKABLE`
      * [x] `D3DMULTISAMPLE_2_SAMPLES`
      * [x] `D3DMULTISAMPLE_3_SAMPLES`
      * [x] `D3DMULTISAMPLE_4_SAMPLES`
      * [x] `D3DMULTISAMPLE_5_SAMPLES`
      * [x] `D3DMULTISAMPLE_6_SAMPLES`
      * [x] `D3DMULTISAMPLE_7_SAMPLES`
      * [x] `D3DMULTISAMPLE_8_SAMPLES`
      * [x] `D3DMULTISAMPLE_9_SAMPLES`
      * [x] `D3DMULTISAMPLE_10_SAMPLES`
      * [x] `D3DMULTISAMPLE_11_SAMPLES`
      * [x] `D3DMULTISAMPLE_12_SAMPLES`
      * [x] `D3DMULTISAMPLE_13_SAMPLES`
      * [x] `D3DMULTISAMPLE_14_SAMPLES`
      * [x] `D3DMULTISAMPLE_15_SAMPLES`
      * [x] `D3DMULTISAMPLE_16_SAMPLES`
    * [x] ~~MultiSampleQuality~~
    * [ ] SwapEffect
      * [x] `D3DSWAPEFFECT_DISCARD`
      * [ ] `D3DSWAPEFFECT_FLIP`
      * [ ] `D3DSWAPEFFECT_COPY`
    * [x] hDeviceWindow
    * [x] Windowed
    * [x] EnableAutoDepthStencil
    * [ ] AutoDepthStencilFormat
      * [ ] `D3DFMT_D16_LOCKABLE`
      * [x] `D3DFMT_D32`
      * [x] `D3DFMT_D15S1`
      * [x] `D3DFMT_D24S8`
      * [x] `D3DFMT_D24X8`
      * [x] `D3DFMT_D24X4S4`
      * [x] `D3DFMT_D16`
      * [ ] `D3DFMT_D32F_LOCKABLE`
      * [x] `D3DFMT_D24FS8`
    * [ ] Flags
      * [ ] `D3DPRESENTFLAG_LOCKABLE_BACKBUFFER`
      * [x] `D3DPRESENTFLAG_DISCARD_DEPTHSTENCIL`
      * [ ] `D3DPRESENTFLAG_DEVICECLIP`
      * [x] ~~`D3DPRESENTFLAG_VIDEO`~~
    * [x] FullScreen_RefreshRateInHz
    * [ ] PresentationInterval
      * [ ] `D3DPRESENT_INTERVAL_DEFAULT`
      * [x] `D3DPRESENT_INTERVAL_ONE`
      * [ ] `D3DPRESENT_INTERVAL_TWO`
      * [ ] `D3DPRESENT_INTERVAL_THREE`
      * [ ] `D3DPRESENT_INTERVAL_FOUR`
      * [ ] `D3DPRESENT_INTERVAL_IMMEDIATE`
* [x] EnumAdapterModes
* [x] GetAdapterCount
* [x] GetAdapterDisplayMode
* [x] GetAdapterIdentifier
  * [x] ~~Flags~~
  * [x] pIdentifier
    * [x] ~~DeviceName~~
    * [x] ~~WHQLLevel~~
* [x] GetAdapterModeCount
* [ ] GetAdapterMonitor
* [ ] GetDeviceCaps
  * [x] ~~DeviceType~~
  * [x] ~~AdapterOrdinal~~
  * [ ] Caps
    * [ ] `D3DCAPS_READ_SCANLINE`
  * [ ] Caps2
    * [ ] `D3DCAPS2_FULLSCREENGAMMA`
    * [x] ~~`D3DCAPS2_CANCALIBRATEGAMMA`~~
    * [x] ~~`D3DCAPS2_CANMANAGERESOURCE`~~
    * [ ] `D3DCAPS2_DYNAMICTEXTURES`
    * [ ] `D3DCAPS2_CANAUTOGENMIPMAP`
  * [ ] Caps3
    * [ ] `D3DCAPS3_ALPHA_FULLSCREEN_FLIP_OR_DISCARD`
    * [ ] `D3DCAPS3_LINEAR_TO_SRGB_PRESENTATION`
    * [ ] `D3DCAPS3_COPY_TO_VIDMEM`
    * [ ] `D3DCAPS3_COPY_TO_SYSTEMMEM`
  * [ ] PresentationIntervals
    * [x] `D3DPRESENT_INTERVAL_ONE`
    * [ ] `D3DPRESENT_INTERVAL_TWO`
    * [ ] `D3DPRESENT_INTERVAL_THREE`
    * [ ] `D3DPRESENT_INTERVAL_FOUR`
    * [ ] `D3DPRESENT_INTERVAL_IMMEDIATE`
  * [ ] CursorCaps
    * [ ] `D3DCURSORCAPS_COLOR`
    * [x] ~~`D3DCURSORCAPS_LOWRES`~~
  * [ ] DevCaps
    * [ ] `D3DDEVCAPS_EXECUTESYSTEMMEMORY`
    * [ ] `D3DDEVCAPS_EXECUTEVIDEOMEMORY`
    * [ ] `D3DDEVCAPS_TLVERTEXSYSTEMMEMORY`
    * [ ] `D3DDEVCAPS_TLVERTEXVIDEOMEMORY`
    * [x] ~~`D3DDEVCAPS_TEXTURESYSTEMMEMORY`~~
    * [ ] `D3DDEVCAPS_TEXTUREVIDEOMEMORY`
    * [ ] `D3DDEVCAPS_DRAWPRIMTLVERTEX`
    * [ ] `D3DDEVCAPS_CANRENDERAFTERFLIP`
    * [ ] `D3DDEVCAPS_TEXTURENONLOCALVIDMEM`
    * [x] `D3DDEVCAPS_DRAWPRIMITIVES2`
    * [x] ~~`D3DDEVCAPS_SEPARATETEXTUREMEMORIES`~~
    * [x] `D3DDEVCAPS_DRAWPRIMITIVES2EX`
    * [x] `D3DDEVCAPS_HWTRANSFORMANDLIGHT`
    * [ ] `D3DDEVCAPS_CANBLTSYSTONONLOCAL`
    * [x] `D3DDEVCAPS_HWRASTERIZATION`
    * [ ] `D3DDEVCAPS_PUREDEVICE`
    * [x] ~~`D3DDEVCAPS_QUINTICRTPATCHES`~~
    * [x] ~~`D3DDEVCAPS_RTPATCHES`~~
    * [x] ~~`D3DDEVCAPS_RTPATCHHANDLEZERO`~~
    * [x] ~~`D3DDEVCAPS_NPATCHES`~~
  * [ ] PrimitiveMiscCaps
    * [x] `D3DPMISCCAPS_MASKZ`
    * [x] `D3DPMISCCAPS_CULLNONE`
    * [x] `D3DPMISCCAPS_CULLCW`
    * [x] `D3DPMISCCAPS_CULLCCW`
    * [ ] `D3DPMISCCAPS_COLORWRITEENABLE`
    * [x] ~~`D3DPMISCCAPS_CLIPPLANESCALEDPOINTS`~~
    * [x] ~~`D3DPMISCCAPS_CLIPTLVERTS`~~
    * [x] `D3DPMISCCAPS_TSSARGTEMP`
    * [x] `D3DPMISCCAPS_BLENDOP`
    * [x] ~~`D3DPMISCCAPS_NULLREFERENCE`~~
    * [ ] `D3DPMISCCAPS_INDEPENDENTWRITEMASKS`
    * [x] `D3DPMISCCAPS_PERSTAGECONSTANT`
    * [x] `D3DPMISCCAPS_FOGANDSPECULARALPHA`
    * [ ] `D3DPMISCCAPS_SEPARATEALPHABLEND`
    * [ ] `D3DPMISCCAPS_MRTINDEPENDENTBITDEPTHS`
    * [ ] `D3DPMISCCAPS_MRTPOSTPIXELSHADERBLENDING`
    * [ ] `D3DPMISCCAPS_FOGVERTEXCLAMPED`
  * [ ] RasterCaps
    * [x] `D3DPRASTERCAPS_DITHER`
    * [x] `D3DPRASTERCAPS_ZTEST`
    * [x] `D3DPRASTERCAPS_FOGVERTEX`
    * [x] `D3DPRASTERCAPS_FOGTABLE`
    * [ ] `D3DPRASTERCAPS_MIPMAPLODBIAS`
    * [x] ~~`D3DPRASTERCAPS_ZBUFFERLESSHSR`~~
    * [x] `D3DPRASTERCAPS_FOGRANGE`
    * [ ] `D3DPRASTERCAPS_ANISOTROPY`
    * [x] ~~`D3DPRASTERCAPS_WBUFFER`~~
    * [x] `D3DPRASTERCAPS_WFOG`
    * [x] `D3DPRASTERCAPS_ZFOG`
    * [ ] `D3DPRASTERCAPS_COLORPERSPECTIVE`
    * [ ] `D3DPRASTERCAPS_SCISSORTEST`
    * [ ] `D3DPRASTERCAPS_SLOPESCALEDEPTHBIAS`
    * [ ] `D3DPRASTERCAPS_DEPTHBIAS`
    * [ ] `D3DPRASTERCAPS_MULTISAMPLE_TOGGLE`
  * [x] ZCmpCaps
  * [ ] SrcBlendCaps
    * [x] `D3DPBLENDCAPS_ZERO`
    * [x] `D3DPBLENDCAPS_ONE`
    * [x] `D3DPBLENDCAPS_SRCCOLOR`
    * [x] `D3DPBLENDCAPS_INVSRCCOLOR`
    * [x] `D3DPBLENDCAPS_SRCALPHA`
    * [x] `D3DPBLENDCAPS_INVSRCALPHA`
    * [ ] `D3DPBLENDCAPS_DESTALPHA`
    * [ ] `D3DPBLENDCAPS_INVDESTALPHA`
    * [ ] `D3DPBLENDCAPS_DESTCOLOR`
    * [ ] `D3DPBLENDCAPS_INVDESTCOLOR`
    * [ ] `D3DPBLENDCAPS_SRCALPHASAT`
    * [x] ~~`D3DPBLENDCAPS_BOTHSRCALPHA`~~
    * [x] ~~`D3DPBLENDCAPS_BOTHINVSRCALPHA`~~
    * [x] `D3DPBLENDCAPS_BLENDFACTOR`
  * [ ] DestBlendCaps
    * [x] `D3DPBLENDCAPS_ZERO`
    * [x] `D3DPBLENDCAPS_ONE`
    * [x] `D3DPBLENDCAPS_SRCCOLOR`
    * [x] `D3DPBLENDCAPS_INVSRCCOLOR`
    * [x] `D3DPBLENDCAPS_SRCALPHA`
    * [x] `D3DPBLENDCAPS_INVSRCALPHA`
    * [ ] `D3DPBLENDCAPS_DESTALPHA`
    * [ ] `D3DPBLENDCAPS_INVDESTALPHA`
    * [ ] `D3DPBLENDCAPS_DESTCOLOR`
    * [ ] `D3DPBLENDCAPS_INVDESTCOLOR`
    * [ ] `D3DPBLENDCAPS_SRCALPHASAT`
    * [x] ~~`D3DPBLENDCAPS_BOTHSRCALPHA`~~
    * [x] ~~`D3DPBLENDCAPS_BOTHINVSRCALPHA`~~
    * [x] `D3DPBLENDCAPS_BLENDFACTOR`
  * [x] AlphaCmpCaps
  * [x] ShadeCaps
  * [ ] TextureCaps
    * [x] D3DPTEXTURECAPS_PERSPECTIVE
    * [x] ~~`D3DPTEXTURECAPS_POW2`~~
    * [x] D3DPTEXTURECAPS_ALPHA
    * [x] D3DPTEXTURECAPS_SQUAREONLY
    * [ ] D3DPTEXTURECAPS_TEXREPEATNOTSCALEDBYSIZE
    * [x] ~~`D3DPTEXTURECAPS_ALPHAPALETTE`~~
    * [x] ~~`D3DPTEXTURECAPS_NONPOW2CONDITIONAL`~~
    * [x] D3DPTEXTURECAPS_PROJECTED
    * [x] D3DPTEXTURECAPS_CUBEMAP
    * [x] D3DPTEXTURECAPS_VOLUMEMAP
    * [x] D3DPTEXTURECAPS_MIPMAP
    * [x] D3DPTEXTURECAPS_MIPVOLUMEMAP
    * [x] D3DPTEXTURECAPS_MIPCUBEMAP
    * [x] ~~`D3DPTEXTURECAPS_CUBEMAP_POW2`~~
    * [x] ~~`D3DPTEXTURECAPS_VOLUMEMAP_POW2`~~
    * [ ] D3DPTEXTURECAPS_NOPROJECTEDBUMPENV
  * [x] TextureFilterCaps
    * [x] ~~`D3DPTFILTERCAPS_MINFPYRAMIDALQUAD`~~
    * [x] ~~`D3DPTFILTERCAPS_MINFGAUSSIANQUAD`~~
    * [x] ~~`D3DPTFILTERCAPS_MAGFPYRAMIDALQUAD`~~
    * [x] ~~`D3DPTFILTERCAPS_MAGFGAUSSIANQUAD`~~
  * [x] CubeTextureFilterCaps
    * [x] ~~`D3DPTFILTERCAPS_MINFPYRAMIDALQUAD`~~
    * [x] ~~`D3DPTFILTERCAPS_MINFGAUSSIANQUAD`~~
    * [x] ~~`D3DPTFILTERCAPS_MAGFPYRAMIDALQUAD`~~
    * [x] ~~`D3DPTFILTERCAPS_MAGFGAUSSIANQUAD`~~
  * [x] VolumeTextureFilterCaps
    * [x] ~~`D3DPTFILTERCAPS_MINFPYRAMIDALQUAD`~~
    * [x] ~~`D3DPTFILTERCAPS_MINFGAUSSIANQUAD`~~
    * [x] ~~`D3DPTFILTERCAPS_MAGFPYRAMIDALQUAD`~~
    * [x] ~~`D3DPTFILTERCAPS_MAGFGAUSSIANQUAD`~~
  * [x] TextureAddressCaps
  * [x] VolumeTextureAddressCaps
  * [ ] LineCaps
    * [ ] `D3DLINECAPS_TEXTURE`
    * [ ] `D3DLINECAPS_ZTEST`
    * [ ] `D3DLINECAPS_BLEND`
    * [ ] `D3DLINECAPS_ALPHACMP`
    * [ ] `D3DLINECAPS_FOG`
    * [x] ~~`D3DLINECAPS_ANTIALIAS`~~
  * [ ] MaxTextureWidth
  * [ ] MaxTextureHeight
  * [ ] MaxVolumeExtent
  * [ ] MaxTextureRepeat
  * [ ] MaxTextureAspectRatio
  * [ ] MaxAnisotropy
  * [ ] MaxVertexW
  * [ ] GuardBandLeft
  * [ ] GuardBandTop
  * [ ] GuardBandRight
  * [ ] GuardBandBottom
  * [ ] ExtentsAdjust
  * [x] StencilCaps
  * [ ] FVFCaps
    * [ ] `D3DFVFCAPS_DONOTSTRIPELEMENTS`
    * [ ] `D3DFVFCAPS_PSIZE`
    * [x] `D3DFVFCAPS_TEXCOORDCOUNTMASK`
  * [x] TextureOpCaps
    * [x] ~~`D3DTEXOPCAPS_SELECTARG2`~~
  * [x] MaxTextureBlendStages
  * [x] MaxSimultaneousTextures
  * [ ] VertexProcessingCaps
    * [ ] `D3DVTXPCAPS_TEXGEN`
    * [x] `D3DVTXPCAPS_MATERIALSOURCE7`
    * [x] `D3DVTXPCAPS_DIRECTIONALLIGHTS`
    * [x] `D3DVTXPCAPS_POSITIONALLIGHTS`
    * [x] `D3DVTXPCAPS_LOCALVIEWER`
    * [ ] `D3DVTXPCAPS_TWEENING`
    * [ ] `D3DVTXPCAPS_TEXGEN_SPHEREMAP`
    * [ ] `D3DVTXPCAPS_NO_TEXGEN_NONLOCALVIEWER`
  * [x] MaxActiveLights
  * [ ] MaxUserClipPlanes
  * [ ] MaxVertexBlendMatrices
  * [ ] MaxVertexBlendMatrixIndex
  * [ ] MaxPointSize
  * [ ] MaxPrimitiveCount
  * [ ] MaxVertexIndex
  * [ ] MaxStreams
  * [ ] MaxStreamStride
  * [ ] VertexShaderVersion
  * [ ] MaxVertexShaderConst
  * [ ] PixelShaderVersion
  * [ ] PixelShader1xMaxValue
  * [ ] DevCaps2
    * [x] D3DDEVCAPS2_STREAMOFFSET
    * [x] ~~D3DDEVCAPS2_DMAPNPATCH~~
    * [x] ~~D3DDEVCAPS2_ADAPTIVETESSRTPATCH~~
    * [x] ~~D3DDEVCAPS2_ADAPTIVETESSNPATCH~~
    * [ ] D3DDEVCAPS2_CAN_STRETCHRECT_FROM_TEXTURES
    * [ ] D3DDEVCAPS2_PRESAMPLEDDMAPNPATCH
    * [ ] D3DDEVCAPS2_VERTEXELEMENTSCANSHARESTREAMOFFSET
  * [ ] MaxNpatchTessellationLevel
  * [ ] MasterAdapterOrdinal
  * [ ] AdapterOrdinalInGroup
  * [ ] NumberOfAdaptersInGroup
  * [ ] DeclTypes
    * [ ] `D3DDTCAPS_UBYTE4`
    * [ ] `D3DDTCAPS_UBYTE4N`
    * [ ] `D3DDTCAPS_SHORT2N`
    * [ ] `D3DDTCAPS_SHORT4N`
    * [ ] `D3DDTCAPS_USHORT2N`
    * [ ] `D3DDTCAPS_USHORT4N`
    * [ ] `D3DDTCAPS_UDEC3`
    * [ ] `D3DDTCAPS_DEC3N`
    * [ ] `D3DDTCAPS_FLOAT16_2`
    * [ ] `D3DDTCAPS_FLOAT16_4`
  * [ ] NumSimultaneousRTs
  * [ ] StretchRectFilterCaps
    * [ ] `D3DPTFILTERCAPS_MINFPOINT`
    * [ ] `D3DPTFILTERCAPS_MAGFPOINT`
    * [ ] `D3DPTFILTERCAPS_MINFLINEAR`
    * [ ] `D3DPTFILTERCAPS_MAGFLINEAR`
  * [ ] VS20Caps
    * [ ] Caps
      * [ ] `D3DVS20CAPS_PREDICATION`
    * [ ] DynamicFlowControlDepth
    * [ ] NumTemps
    * [ ] StaticFlowControlDepth
  * [ ] PS20Caps
    * [ ] Caps
      * [ ] `D3DPS20CAPS_ARBITRARYSWIZZLE`
      * [ ] `D3DPS20CAPS_GRADIENTINSTRUCTIONS`
      * [ ] `D3DPS20CAPS_PREDICATION`
      * [ ] `D3DPS20CAPS_NODEPENDENTREADLIMIT`
      * [ ] `D3DPS20CAPS_NOTEXINSTRUCTIONLIMIT`
    * [ ] DynamicFlowControlDepth
    * [ ] NumTemps
    * [ ] StaticFlowControlDepth
    * [ ] NumInstructionSlots
  * [ ] VertexTextureFilterCaps
    * [ ] D3DPTFILTERCAPS_MINFPOINT
    * [ ] D3DPTFILTERCAPS_MINFLINEAR
    * [x] ~~D3DPTFILTERCAPS_MINFANISOTROPIC~~
    * [x] ~~D3DPTFILTERCAPS_MINFPYRAMIDALQUAD~~
    * [x] ~~D3DPTFILTERCAPS_MINFGAUSSIANQUAD~~
    * [x] ~~D3DPTFILTERCAPS_MIPFPOINT~~
    * [x] ~~D3DPTFILTERCAPS_MIPFLINEAR~~
    * [ ] D3DPTFILTERCAPS_MAGFPOINT
    * [ ] D3DPTFILTERCAPS_MAGFLINEAR
    * [x] ~~D3DPTFILTERCAPS_MAGFANISOTROPIC~~
    * [x] ~~D3DPTFILTERCAPS_MAGFPYRAMIDALQUAD~~
    * [x] ~~D3DPTFILTERCAPS_MAGFGAUSSIANQUAD~~
  * [ ] MaxVShaderInstructionsExecuted
  * [ ] MaxPShaderInstructionsExecuted
  * [ ] MaxVertexShader30InstructionSlots
  * [ ] MaxPixelShader30InstructionSlots
* [x] ~~RegisterSoftwareDevice~~

## IDirect3DDevice9
* [x] BeginScene
* [ ] BeginStateBlock
* [ ] Clear
  * [ ] Count
  * [ ] pRects
  * [x] Flags
  * [x] Color
  * [x] Z
  * [x] Stencil
* [ ] ColorFill
* [ ] CreateAdditionalSwapChain
* [ ] CreateCubeTexture
* [ ] CreateDepthStencilSurface
* [ ] CreateIndexBuffer
  * [x] Length
  * [ ] Usage
    * [x] `0`
    * [ ] `D3DUSAGE_DONOTCLIP`
    * [ ] `D3DUSAGE_DYNAMIC`
    * [x] ~~`D3DUSAGE_NPATCHES`~~
    * [ ] `D3DUSAGE_POINTS`
    * [x] ~~`D3DUSAGE_RENDERTARGET`~~
    * [x] ~~`D3DUSAGE_RTPATCHES`~~
    * [x] ~~`D3DUSAGE_SOFTWAREPROCESSING`~~
    * [ ] `D3DUSAGE_WRITEONLY`
  * [x] Format
  * [ ] Pool
    * [ ] `D3DPOOL_DEFAULT`
    * [x] `D3DPOOL_MANAGED`
    * [ ] `D3DPOOL_SYSTEMMEM`
    * [x] ~~`D3DPOOL_SCRATCH`~~
  * [x] ppIndexBuffer
  * [x] ~~pSharedHandle~~
* [ ] CreateOffscreenPlainSurface
* [ ] CreatePixelShader
* [ ] CreateQuery
* [ ] CreateRenderTarget
* [ ] CreateStateBlock
* [ ] CreateTexture
* [ ] CreateVertexBuffer
  * [x] Length
  * [ ] Usage
    * [x] `0`
    * [ ] `D3DUSAGE_DONOTCLIP`
    * [ ] `D3DUSAGE_DYNAMIC`
    * [x] ~~`D3DUSAGE_NPATCHES`~~
    * [ ] `D3DUSAGE_POINTS`
    * [x] ~~`D3DUSAGE_RENDERTARGET`~~
    * [x] ~~`D3DUSAGE_RTPATCHES`~~
    * [x] ~~`D3DUSAGE_SOFTWAREPROCESSING`~~
    * [ ] `D3DUSAGE_WRITEONLY`
  * [ ] FVF
    * [ ] `0`
    * *See SetFVF*
  * [ ] Pool
    * [ ] `D3DPOOL_DEFAULT`
    * [x] `D3DPOOL_MANAGED`
    * [ ] `D3DPOOL_SYSTEMMEM`
    * [x] ~~`D3DPOOL_SCRATCH`~~
  * [x] ppVertexBuffer
  * [x] ~~pSharedHandle~~
* [ ] CreateVertexDeclaration
* [ ] CreateVertexShader
* [ ] CreateVolumeTexture
* [ ] DeletePatch
* [x] DrawIndexedPrimitive
* [x] ~~DrawIndexedPrimitiveUP~~
* [x] DrawPrimitive
* [x] ~~DrawPrimitiveUP~~
* [ ] DrawRectPatch
* [ ] DrawTriPatch
* [x] EndScene
* [ ] EndStateBlock
* [ ] EvictManagedResources
* [ ] GetAvailableTextureMem
* [x] ~~GetBackBuffer~~
* [ ] GetClipPlane
* [ ] GetClipStatus
* [x] ~~GetCreationParameters~~
* [ ] GetCurrentTexturePalette
* [x] ~~GetDepthStencilSurface~~
* [ ] GetDeviceCaps
  * *See IDirect3D::GetDeviceCaps*
* [x] ~~GetDirect3D~~
* [x] ~~GetDisplayMode~~
* [x] ~~GetFrontBufferData~~
* [x] ~~GetFVF~~
* [x] ~~GetGammaRamp~~
* [x] ~~GetIndices~~
* [x] ~~GetLight~~
* [x] ~~GetLightEnable~~
* [x] ~~GetMaterial~~
* [ ] GetNPatchMode
* [ ] GetNumberOfSwapChains
* [x] ~~GetPaletteEntries~~
* [x] ~~GetPixelShader~~
* [x] ~~GetPixelShaderConstantB~~
* [x] ~~GetPixelShaderConstantF~~
* [x] ~~GetPixelShaderConstantI~~
* [x] ~~GetRasterStatus~~
* [x] ~~GetRenderState~~
* [x] ~~GetRenderTarget~~
* [ ] GetRenderTargetData
* [x] ~~GetSamplerState~~
* [x] ~~GetScissorRect~~
* [x] ~~GetSoftwareVertexProcessing~~
* [x] ~~GetStreamSource~~
* [x] ~~GetStreamSourceFreq~~
* [ ] GetSwapChain
  * [ ] iSwapChain
* [x] ~~GetTexture~~
* [x] ~~GetTextureStageState~~
* [x] ~~GetTransform~~
* [x] ~~GetVertexDeclaration~~
* [x] ~~GetVertexShader~~
* [x] ~~GetVertexShaderConstantB~~
* [x] ~~GetVertexShaderConstantF~~
* [x] ~~GetVertexShaderConstantI~~
* [x] ~~GetViewport~~
* [x] LightEnable
* [ ] MultiplyTransform
* [x] ~~Present~~
* [ ] ProcessVertices
* [ ] Reset
  * [x] BackBufferWidth
  * [x] BackBufferHeight
  * [x] BackBufferFormat
  * [ ] BackBufferCount
  * [ ] MultiSampleType
    * [x] D3DMULTISAMPLE_NONE
    * [ ] D3DMULTISAMPLE_NONMASKABLE
    * [x] D3DMULTISAMPLE_2_SAMPLES
    * [x] D3DMULTISAMPLE_3_SAMPLES
    * [x] D3DMULTISAMPLE_4_SAMPLES
    * [x] D3DMULTISAMPLE_5_SAMPLES
    * [x] D3DMULTISAMPLE_6_SAMPLES
    * [x] D3DMULTISAMPLE_7_SAMPLES
    * [x] D3DMULTISAMPLE_8_SAMPLES
    * [x] D3DMULTISAMPLE_9_SAMPLES
    * [x] D3DMULTISAMPLE_10_SAMPLES
    * [x] D3DMULTISAMPLE_11_SAMPLES
    * [x] D3DMULTISAMPLE_12_SAMPLES
    * [x] D3DMULTISAMPLE_13_SAMPLES
    * [x] D3DMULTISAMPLE_14_SAMPLES
    * [x] D3DMULTISAMPLE_15_SAMPLES
    * [x] D3DMULTISAMPLE_16_SAMPLES
  * [x] ~~MultiSampleQuality~~
  * [ ] SwapEffect
    * [x] `D3DSWAPEFFECT_DISCARD`
    * [ ] `D3DSWAPEFFECT_FLIP`
    * [ ] `D3DSWAPEFFECT_COPY`
  * [x] hDeviceWindow
  * [x] Windowed
  * [x] EnableAutoDepthStencil
  * [ ] AutoDepthStencilFormat
    * [ ] `D3DFMT_D16_LOCKABLE`
    * [x] `D3DFMT_D32`
    * [x] `D3DFMT_D15S1`
    * [x] `D3DFMT_D24S8`
    * [x] `D3DFMT_D24X8`
    * [x] `D3DFMT_D24X4S4`
    * [x] `D3DFMT_D16`
    * [ ] `D3DFMT_D32F_LOCKABLE`
    * [x] `D3DFMT_D24FS8`
  * [ ] Flags
    * [ ] `D3DPRESENTFLAG_LOCKABLE_BACKBUFFER`
    * [x] `D3DPRESENTFLAG_DISCARD_DEPTHSTENCIL`
    * [ ] `D3DPRESENTFLAG_DEVICECLIP`
    * [x] ~~`D3DPRESENTFLAG_VIDEO`~~
  * [x] FullScreen_RefreshRateInHz
  * [ ] PresentationInterval
    * [ ] `D3DPRESENT_INTERVAL_DEFAULT`
    * [x] `D3DPRESENT_INTERVAL_ONE`
    * [ ] `D3DPRESENT_INTERVAL_TWO`
    * [ ] `D3DPRESENT_INTERVAL_THREE`
    * [ ] `D3DPRESENT_INTERVAL_FOUR`
    * [ ] `D3DPRESENT_INTERVAL_IMMEDIATE`
* [ ] SetClipPlane
* [ ] SetClipStatus
* [ ] SetCurrentTexturePalette
* [ ] SetCursorPosition
* [ ] SetCursorProperties
* [ ] SetDepthStencilSurface
* [x] ~~SetDialogBoxMode~~
* [ ] SetFVF
  * [ ] FVF
    * [x] `D3DFVF_XYZ`
    * [x] `D3DFVF_XYZRHW`
    * [ ] `D3DFVF_XYZB1`
    * [ ] `D3DFVF_XYZB2`
    * [ ] `D3DFVF_XYZB3`
    * [ ] `D3DFVF_XYZB4`
    * [ ] `D3DFVF_XYZB5`
    * [ ] `D3DFVF_XYZW`
    * [x] `D3DFVF_NORMAL`
    * [x] `D3DFVF_PSIZE`
    * [x] `D3DFVF_DIFFUSE`
    * [x] `D3DFVF_SPECULAR`
    * [x] `D3DFVF_TEX0`
    * [x] `D3DFVF_TEX1`
    * [x] `D3DFVF_TEX2`
    * [x] `D3DFVF_TEX3`
    * [x] `D3DFVF_TEX4`
    * [x] `D3DFVF_TEX5`
    * [x] `D3DFVF_TEX6`
    * [x] `D3DFVF_TEX7`
    * [x] `D3DFVF_TEX8`
    * [x] `D3DFVF_TEXCOORDSIZE1`
    * [x] `D3DFVF_TEXCOORDSIZE2`
    * [x] `D3DFVF_TEXCOORDSIZE3`
    * [x] `D3DFVF_TEXCOORDSIZE4`
    * [ ] `D3DFVF_LASTBETA_UBYTE4`
    * [ ] `D3DFVF_LASTBETA_D3DCOLOR`
* [ ] SetGammaRamp
* [x] SetIndices
* [x] SetLight
* [x] SetMaterial
* [ ] SetNPatchMode
* [ ] SetPaletteEntries
* [ ] SetPixelShader
* [ ] SetPixelShaderConstantB
* [ ] SetPixelShaderConstantF
* [ ] SetPixelShaderConstantI
* [ ] SetRenderState
  * [ ] State
    * [x] `D3DRS_ZENABLE`
    * [x] `D3DRS_FILLMODE`
    * [x] `D3DRS_SHADEMODE`
    * [x] `D3DRS_ZWRITEENABLE`
    * [x] `D3DRS_ALPHATESTENABLE`
    * [ ] `D3DRS_LASTPIXEL`
    * [ ] `D3DRS_SRCBLEND`
      * [x] `D3DBLEND_ZERO`
      * [x] `D3DBLEND_ONE`
      * [x] `D3DBLEND_SRCCOLOR`
      * [x] `D3DBLEND_INVSRCCOLOR`
      * [x] `D3DBLEND_SRCALPHA`
      * [x] `D3DBLEND_INVSRCALPHA`
      * [ ] `D3DBLEND_DESTALPHA`
      * [ ] `D3DBLEND_INVDESTALPHA`
      * [ ] `D3DBLEND_DESTCOLOR`
      * [ ] `D3DBLEND_INVDESTCOLOR`
      * [ ] `D3DBLEND_SRCALPHASAT`
      * [x] ~~`D3DBLEND_BOTHSRCALPHA`~~
      * [x] ~~`D3DBLEND_BOTHINVSRCALPHA`~~
      * [x] `D3DBLEND_BLENDFACTOR`
      * [x] `D3DBLEND_INVBLENDFACTOR`
    * [ ] `D3DRS_DESTBLEND`
      * [x] `D3DBLEND_ZERO`
      * [x] `D3DBLEND_ONE`
      * [x] `D3DBLEND_SRCCOLOR`
      * [x] `D3DBLEND_INVSRCCOLOR`
      * [x] `D3DBLEND_SRCALPHA`
      * [x] `D3DBLEND_INVSRCALPHA`
      * [ ] `D3DBLEND_DESTALPHA`
      * [ ] `D3DBLEND_INVDESTALPHA`
      * [ ] `D3DBLEND_DESTCOLOR`
      * [ ] `D3DBLEND_INVDESTCOLOR`
      * [ ] `D3DBLEND_SRCALPHASAT`
      * [x] ~~`D3DBLEND_BOTHSRCALPHA`~~
      * [x] ~~`D3DBLEND_BOTHINVSRCALPHA`~~
      * [x] `D3DBLEND_BLENDFACTOR`
      * [x] `D3DBLEND_INVBLENDFACTOR`
    * [x] `D3DRS_CULLMODE`
    * [x] `D3DRS_ZFUNC`
    * [x] `D3DRS_ALPHAREF`
    * [x] `D3DRS_ALPHAFUNC`
    * [x] `D3DRS_DITHERENABLE`
    * [x] `D3DRS_ALPHABLENDENABLE`
    * [x] `D3DRS_FOGENABLE`
    * [x] `D3DRS_SPECULARENABLE`
    * [x] `D3DRS_FOGCOLOR`
    * [x] `D3DRS_FOGTABLEMODE`
    * [x] `D3DRS_FOGSTART`
    * [x] `D3DRS_FOGEND`
    * [x] `D3DRS_FOGDENSITY`
    * [x] `D3DRS_RANGEFOGENABLE`
    * [x] `D3DRS_STENCILENABLE`
    * [x] `D3DRS_STENCILFAIL`
    * [x] `D3DRS_STENCILZFAIL`
    * [x] `D3DRS_STENCILPASS`
    * [x] `D3DRS_STENCILFUNC`
    * [x] `D3DRS_STENCILREF`
    * [x] `D3DRS_STENCILMASK`
    * [x] `D3DRS_STENCILWRITEMASK`
    * [x] `D3DRS_TEXTUREFACTOR`
    * [ ] `D3DRS_WRAP0`
    * [ ] `D3DRS_WRAP1`
    * [ ] `D3DRS_WRAP2`
    * [ ] `D3DRS_WRAP3`
    * [ ] `D3DRS_WRAP4`
    * [ ] `D3DRS_WRAP5`
    * [ ] `D3DRS_WRAP6`
    * [ ] `D3DRS_WRAP7`
    * [ ] `D3DRS_CLIPPING`
    * [x] `D3DRS_LIGHTING`
    * [ ] `D3DRS_AMBIENT`
    * [x] `D3DRS_FOGVERTEXMODE`
    * [x] `D3DRS_COLORVERTEX`
    * [ ] `D3DRS_LOCALVIEWER`
    * [x] `D3DRS_NORMALIZENORMALS`
    * [x] `D3DRS_DIFFUSEMATERIALSOURCE`
    * [x] `D3DRS_SPECULARMATERIALSOURCE`
    * [x] `D3DRS_AMBIENTMATERIALSOURCE`
    * [x] `D3DRS_EMISSIVEMATERIALSOURCE`
    * [ ] `D3DRS_VERTEXBLEND`
    * [ ] `D3DRS_CLIPPLANEENABLE`
    * [ ] `D3DRS_POINTSIZE`
    * [ ] `D3DRS_POINTSIZE_MIN`
    * [ ] `D3DRS_POINTSPRITEENABLE`
    * [ ] `D3DRS_POINTSCALEENABLE`
    * [ ] `D3DRS_POINTSCALE_A`
    * [ ] `D3DRS_POINTSCALE_B`
    * [ ] `D3DRS_POINTSCALE_C`
    * [ ] `D3DRS_MULTISAMPLEANTIALIAS`
    * [ ] `D3DRS_MULTISAMPLEMASK`
    * [ ] `D3DRS_PATCHEDGESTYLE`
    * [ ] `D3DRS_DEBUGMONITORTOKEN`
    * [ ] `D3DRS_POINTSIZE_MAX`
    * [ ] `D3DRS_INDEXEDVERTEXBLENDENABLE`
    * [ ] `D3DRS_COLORWRITEENABLE`
    * [ ] `D3DRS_TWEENFACTOR`
    * [ ] `D3DRS_BLENDOP`
      * [x] `D3DBLENDOP_ADD`
      * [x] `D3DBLENDOP_SUBTRACT`
      * [x] `D3DBLENDOP_REVSUBTRACT`
      * [ ] `D3DBLENDOP_MIN`
      * [ ] `D3DBLENDOP_MAX`
    * [ ] `D3DRS_POSITIONDEGREE`
    * [ ] `D3DRS_NORMALDEGREE`
    * [ ] `D3DRS_SCISSORTESTENABLE`
    * [ ] `D3DRS_SLOPESCALEDEPTHBIAS`
    * [ ] `D3DRS_ANTIALIASEDLINEENABLE`
    * [ ] `D3DRS_MINTESSELLATIONLEVEL`
    * [ ] `D3DRS_MAXTESSELLATIONLEVEL`
    * [ ] `D3DRS_ADAPTIVETESS_X`
    * [ ] `D3DRS_ADAPTIVETESS_Y`
    * [ ] `D3DRS_ADAPTIVETESS_Z`
    * [ ] `D3DRS_ADAPTIVETESS_W`
    * [ ] `D3DRS_ENABLEADAPTIVETESSELLATION`
    * [x] `D3DRS_TWOSIDEDSTENCILMODE`
    * [x] `D3DRS_CCW_STENCILFAIL`
    * [x] `D3DRS_CCW_STENCILZFAIL`
    * [x] `D3DRS_CCW_STENCILPASS`
    * [x] `D3DRS_CCW_STENCILFUNC`
    * [ ] `D3DRS_COLORWRITEENABLE1`
    * [ ] `D3DRS_COLORWRITEENABLE2`
    * [ ] `D3DRS_COLORWRITEENABLE3`
    * [x] `D3DRS_BLENDFACTOR`
    * [ ] `D3DRS_SRGBWRITEENABLE`
    * [ ] `D3DRS_DEPTHBIAS`
    * [ ] `D3DRS_WRAP8`
    * [ ] `D3DRS_WRAP9`
    * [ ] `D3DRS_WRAP10`
    * [ ] `D3DRS_WRAP11`
    * [ ] `D3DRS_WRAP12`
    * [ ] `D3DRS_WRAP13`
    * [ ] `D3DRS_WRAP14`
    * [ ] `D3DRS_WRAP15`
    * [ ] `D3DRS_SEPARATEALPHABLENDENABLE`
    * [ ] `D3DRS_SRCBLENDALPHA`
    * [ ] `D3DRS_DESTBLENDALPHA`
    * [ ] `D3DRS_BLENDOPALPHA`
  * [ ] Value
    * `D3DRS_ZENABLE`
      * [x] ~~`D3DZB_USEW`~~
    * `D3DRS_SHADEMODE`
      * [x] ~~`D3DSHADE_PHONG`~~
* [ ] SetRenderTarget
* [ ] SetSamplerState
  * [x] Sampler
  * [ ] Type
    * [x] `D3DSAMP_ADDRESSU`
    * [x] `D3DSAMP_ADDRESSV`
    * [x] `D3DSAMP_ADDRESSW`
    * [x] `D3DSAMP_BORDERCOLOR`
    * [x] `D3DSAMP_MAGFILTER`
    * [x] `D3DSAMP_MINFILTER`
    * [x] `D3DSAMP_MIPFILTER`
    * [ ] `D3DSAMP_MIPMAPLODBIAS`
    * [ ] `D3DSAMP_MAXMIPLEVEL`
    * [x] `D3DSAMP_MAXANISOTROPY`
    * [ ] `D3DSAMP_SRGBTEXTURE`
    * [ ] `D3DSAMP_ELEMENTINDEX`
    * [ ] `D3DSAMP_DMAPOFFSET`
  * [ ] Value
    * [x] ~~`D3DTEXF_PYRAMIDALQUAD`~~
    * [x] ~~`D3DTEXF_GAUSSIANQUAD`~~
* [ ] SetScissorRect
* [x] ~~SetSoftwareVertexProcessing~~
* [ ] SetStreamSource
  * [ ] StreamNumber
    * [x] `0`
    * [ ] others
  * [x] pStreamData
  * [x] OffsetInBytes
  * [ ] Stride
    * [x] FVF stride
    * [ ] non FVF stride
* [ ] SetStreamSourceFreq
* [x] SetTexture
* [ ] SetTextureStageState
  * [x] Stage
  * [ ] Type & Value
    * [x] `D3DTSS_COLOROP`
      * [x] ~~`D3DTOP_SELECTARG2`~~
    * [x] `D3DTSS_COLORARG1`
    * [x] `D3DTSS_COLORARG2`
    * [x] `D3DTSS_ALPHAOP`
      * [x] ~~`D3DTOP_SELECTARG2`~~
      * [x] ~~`D3DTOP_DOTPRODUCT3`~~
    * [x] `D3DTSS_ALPHAARG1`
    * [x] `D3DTSS_ALPHAARG2`
    * [x] `D3DTSS_BUMPENVMAT00`
    * [x] `D3DTSS_BUMPENVMAT01`
    * [x] `D3DTSS_BUMPENVMAT10`
    * [x] `D3DTSS_BUMPENVMAT11`
    * [ ] `D3DTSS_TEXCOORDINDEX`
      * [x] `0-7`
      * [x] `D3DTSS_TCI_PASSTHRU`
      * [x] `D3DTSS_TCI_CAMERASPACENORMAL`
      * [x] `D3DTSS_TCI_CAMERASPACEPOSITION`
      * [x] `D3DTSS_TCI_CAMERASPACEREFLECTIONVECTOR`
      * [ ] `D3DTSS_TCI_SPHEREMAP`
    * [x] `D3DTSS_BUMPENVLSCALE`
    * [x] `D3DTSS_BUMPENVLOFFSET`
    * [x] `D3DTSS_TEXTURETRANSFORMFLAGS`
    * [x] `D3DTSS_COLORARG0`
    * [x] `D3DTSS_ALPHAARG0`
    * [x] `D3DTSS_RESULTARG`
    * [x] `D3DTSS_CONSTANT`
* [ ] SetTransform
  * [ ] State
    * [x] `D3DTS_VIEW`
    * [x] `D3DTS_PROJECTION`
    * [x] `D3DTS_TEXTURE0`
    * [x] `D3DTS_TEXTURE1`
    * [x] `D3DTS_TEXTURE2`
    * [x] `D3DTS_TEXTURE3`
    * [x] `D3DTS_TEXTURE4`
    * [x] `D3DTS_TEXTURE5`
    * [x] `D3DTS_TEXTURE6`
    * [x] `D3DTS_TEXTURE7`
    * [x] `D3DTS_WORLDMATRIX` (0)
    * [ ] `D3DTS_WORLDMATRIX` (1-255)
  * [x] pMatrix
* [ ] SetVertexDeclaration
* [ ] SetVertexShader
* [ ] SetVertexShaderConstantB
* [ ] SetVertexShaderConstantF
* [ ] SetVertexShaderConstantI
* [ ] SetViewport
* [ ] ShowCursor
* [ ] StretchRect
* [ ] TestCooperativeLevel
* [ ] UpdateSurface
* [ ] UpdateTexture
* [ ] ValidateDevice

## IDirect3DSwapChain9
* [ ] GetBackBuffer
* [ ] GetDevice
* [ ] GetDisplayMode
* [ ] GetFrontBufferData
* [ ] GetPresentParameters
  * [x] BackBufferWidth
  * [x] BackBufferHeight
  * [x] BackBufferFormat
  * [ ] BackBufferCount
  * [ ] MultiSampleType
    * [x] D3DMULTISAMPLE_NONE
    * [ ] D3DMULTISAMPLE_NONMASKABLE
    * [x] D3DMULTISAMPLE_2_SAMPLES
    * [x] D3DMULTISAMPLE_3_SAMPLES
    * [x] D3DMULTISAMPLE_4_SAMPLES
    * [x] D3DMULTISAMPLE_5_SAMPLES
    * [x] D3DMULTISAMPLE_6_SAMPLES
    * [x] D3DMULTISAMPLE_7_SAMPLES
    * [x] D3DMULTISAMPLE_8_SAMPLES
    * [x] D3DMULTISAMPLE_9_SAMPLES
    * [x] D3DMULTISAMPLE_10_SAMPLES
    * [x] D3DMULTISAMPLE_11_SAMPLES
    * [x] D3DMULTISAMPLE_12_SAMPLES
    * [x] D3DMULTISAMPLE_13_SAMPLES
    * [x] D3DMULTISAMPLE_14_SAMPLES
    * [x] D3DMULTISAMPLE_15_SAMPLES
    * [x] D3DMULTISAMPLE_16_SAMPLES
  * [x] ~~MultiSampleQuality~~
  * [ ] SwapEffect
    * [x] `D3DSWAPEFFECT_DISCARD`
    * [ ] `D3DSWAPEFFECT_FLIP`
    * [ ] `D3DSWAPEFFECT_COPY`
  * [x] hDeviceWindow
  * [x] Windowed
  * [x] EnableAutoDepthStencil
  * [ ] AutoDepthStencilFormat
    * [ ] `D3DFMT_D16_LOCKABLE`
    * [x] `D3DFMT_D32`
    * [x] `D3DFMT_D15S1`
    * [x] `D3DFMT_D24S8`
    * [x] `D3DFMT_D24X8`
    * [x] `D3DFMT_D24X4S4`
    * [x] `D3DFMT_D16`
    * [ ] `D3DFMT_D32F_LOCKABLE`
    * [x] `D3DFMT_D24FS8`
  * [ ] Flags
    * [ ] `D3DPRESENTFLAG_LOCKABLE_BACKBUFFER`
    * [x] `D3DPRESENTFLAG_DISCARD_DEPTHSTENCIL`
    * [ ] `D3DPRESENTFLAG_DEVICECLIP`
    * [x] ~~`D3DPRESENTFLAG_VIDEO`~~
  * [x] FullScreen_RefreshRateInHz
  * [ ] PresentationInterval
    * [ ] `D3DPRESENT_INTERVAL_DEFAULT`
    * [x] `D3DPRESENT_INTERVAL_ONE`
    * [ ] `D3DPRESENT_INTERVAL_TWO`
    * [ ] `D3DPRESENT_INTERVAL_THREE`
    * [ ] `D3DPRESENT_INTERVAL_FOUR`
    * [ ] `D3DPRESENT_INTERVAL_IMMEDIATE`
* [ ] GetRasterStatus
* [ ] Present
  * [ ] pSourceRect
  * [ ] pDestRect
  * [x] ~~hDestWindowOverride~~
  * [ ] pDirtyRegion
  * [ ] dwFlags
    * [ ] `D3DPRESENT_DONOTWAIT`
    * [x] ~~`D3DPRESENT_LINEAR_CONTENT`~~

## IDirect3DResource9
* [ ] FreePrivateData
* [ ] GetDevice
* [ ] GetPriority
* [ ] GetPrivateData
* [ ] GetType
* [ ] PreLoad
* [ ] SetPriority
* [ ] SetPrivateData

## IDirect3DSurface9
* [ ] GetContainer
* [ ] GetDC
* [ ] GetDesc
* [ ] LockRect
* [ ] ReleaseDC
* [ ] UnlockRect

## IDirect3DBaseTexture9
* [ ] GenerateMipSubLevels
* [ ] GetAutGenFilterType
* [ ] GetLevelCount
* [ ] GetLOD
* [ ] SetAutGenFilterType
* [ ] SetLOD

## IDirect3DTexture9
* [ ] AddDirtyRect
* [ ] GetLevelDesc
* [ ] GetSurfaceLevel
* [ ] LockRect
* [ ] UnlockRect

## IDirect3DVertexBuffer9
* [x] GetDesc
* [ ] Lock
  * [x] OffsetToLock
  * [x] SizeToLock
  * [x] ppbData
  * [ ] Flags
    * [ ] `D3DLOCK_DISCARD`
    * [x] ~~`D3DLOCK_NO_DIRTY_UPDATE`~~
    * [ ] `D3DLOCK_NOOVERWRITE`
    * [ ] `D3DLOCK_NOSYSLOCK`
    * [ ] `D3DLOCK_READONLY`
* [x] Unlock

## IDirect3DIndexBuffer9
* [x] GetDesc
* [ ] Lock
  * [x] OffsetToLock
  * [x] SizeToLock
  * [x] ppbData
  * [ ] Flags
    * [ ] `D3DLOCK_DISCARD`
    * [x] ~~`D3DLOCK_NO_DIRTY_UPDATE`~~
    * [ ] `D3DLOCK_NOOVERWRITE`
    * [ ] `D3DLOCK_NOSYSLOCK`
    * [ ] `D3DLOCK_READONLY`
* [x] Unlock

## IDirect3DCubeTexture9
TODO

## IDirect3DVolumeTexture9
TODO

## IDirect3DStateBlock9
TODO

## IDirect3DQuery9
TODO

## IDirect3DVertexDeclaration9
TODO

## IDirect3DVertexShader9
TODO

## IDirect3DPixelShader9
TODO
