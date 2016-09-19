This is a fork of https://github.com/peyo-hd/device_brcm_rpi3, for the purpose
of supporting a 5 inch LCD panel with touch I bought from Amazon. 

Here is the info of the LCD panel http://www.waveshare.com/wiki/5inch_HDMI_LCD

##Usage
Screen resolution : 800x480
Keymap with generic PC keyboard
* F1 : Home
* F2 : Back
* F3 : Menu
* F11 : Volume Down
* F12 : Volume Up
* ADB connection
Boot the android image and connect wifi or ethernet.
Check IP address of the board at Settings->About->Status
At host do 'adb connect [IP address]' 

If you don't have a keyboard, use following command to simulate Back key
adb shell input keyevent 4

## Use HAL_PIXEL_FORMAT_BGRA_8888
Currently mesa3d vc4 build is supporting only HAL_PIXEL_FORMAT_BGRA_8888. 
it does not support HAL_PIXEL_FORMAT_RGBX_8888 either, we shall do some
hack to make sure color is correct and both 2D and 3D work
apply following patch under frameworks/native

    libs/gui/GraphicBufferAlloc.cpp
    @@ -33,6 +33,7 @@ GraphicBufferAlloc::~GraphicBufferAlloc() {
    
     sp<GraphicBuffer> GraphicBufferAlloc::createGraphicBuffer(uint32_t width,
             uint32_t height, PixelFormat format, uint32_t usage, status_t* error) {
    +    if (format == HAL_PIXEL_FORMAT_RGBX_8888) format = HAL_PIXEL_FORMAT_RGBA_8888;
         sp<GraphicBuffer> graphicBuffer(
                 new GraphicBuffer(width, height, format, usage));
         status_t err = graphicBuffer->initCheck();

and
 
    opengl/libs/EGL/eglApi.cpp
    @@ -478,7 +478,7 @@ EGLSurface eglCreateWindowSurface(  EGLDisplay dpy, EGLConfig config,
             cnx->egl.eglGetConfigAttrib(iDpy, config, EGL_ALPHA_SIZE, &a);
             if (a > 0) {
                 // alpha-channel requested, there's really only one suitable format
    -            format = HAL_PIXEL_FORMAT_RGBA_8888;
    +            format = HAL_PIXEL_FORMAT_BGRA_8888;
             } else {
                 EGLint r, g, b;
                 r = g = b = 0;
    @@ -489,7 +489,7 @@ EGLSurface eglCreateWindowSurface(  EGLDisplay dpy, EGLConfig config,
                 if (colorDepth <= 16) {
                     format = HAL_PIXEL_FORMAT_RGB_565;
                 } else {
    -                format = HAL_PIXEL_FORMAT_RGBX_8888;
    +                format = HAL_PIXEL_FORMAT_RGBA_8888;
                 }
             }
     
    @@ -1841,7 +1841,7 @@ EGLClientBuffer eglCreateNativeClientBufferANDROID(const EGLint *attrib_list)
         // Validate format.
         if (red_size == 8 && green_size == 8 && blue_size == 8) {
             if (alpha_size == 8) {
    -            format = HAL_PIXEL_FORMAT_RGBA_8888;
    +            format = HAL_PIXEL_FORMAT_BGRA_8888;
             } else {
                 format = HAL_PIXEL_FORMAT_RGB_888;
             }

## Enable GLSurfaceView
Currently mesa3d vc4 build is supporting only following formats.
* RGB 565, Alpha 0, Depth 24 or 0, Stencil 8 or 0
* RGB 565, Alpha 0, Depth 24 or 0, Stencil 8 or 0

Then apply following patch under frameworks/base, to modify default EGL config.

    opengl/java/android/opengl/GLSurfaceView.java
    @@ line 976 @@ public class GLSurfaceView extends SurfaceView implements SurfaceHolder.Callback
             public SimpleEGLConfigChooser(boolean withDepthBuffer) {
    -            super(8, 8, 8, 0, withDepthBuffer ? 16 : 0, 0);
    +            super(8, 8, 8, 8, withDepthBuffer ? 24 : 0, 0);
             }

Some app will check allocated buffer with EGL config, this hack is needed for them

    opengl/java/android/opengl/GLSurfaceView.java
    @@ -951,8 +951,9 @@ public class GLSurfaceView extends SurfaceView implements SurfaceHolder.Callback
                                   EGL10.EGL_BLUE_SIZE, 0);
                         int a = findConfigAttrib(egl, display, config,
                                 EGL10.EGL_ALPHA_SIZE, 0);
                         if ((r == mRedSize) && (g == mGreenSize)
    -                            && (b == mBlueSize) && (a == mAlphaSize)) {
    +                            && (b == mBlueSize) && (a >= mAlphaSize)) {
                             return config;
                         }
                     }

## Enable SW video decoder
HW video decoder is not ready yet. SW mode could be used by applying following patch
under frameworks/av - with limited size & performance.

    media/libstagefright/colorconversion/SoftwareRenderer.cpp
    @@ line 113 @@ void SoftwareRenderer::resetFormatIfChanged(const sp<AMessage> &format) {
         case OMX_TI_COLOR_FormatYUV420PackedSemiPlanar:
         {
    -            halFormat = HAL_PIXEL_FORMAT_YV12;
    -            bufWidth = (mCropWidth + 1) & ~1;
    -            bufHeight = (mCropHeight + 1) & ~1;
             break;
         }

