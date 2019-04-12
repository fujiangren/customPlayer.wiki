第一步，重新认识
TextureView可以用来显示流内容，这样的流内容是一个video的实列或者是OpenGl的场景，流内容可以来自应用程序的进程也就是远程进程，TextureView仅仅使用在硬件加速的window，也就是说，TextureView是不负责画任何东西的，只是负责加速，这个加速起作用的前提是设备要支持硬件加速，也就是说是硬件加速的设备上渲染起到加速度的作用。

TextureView不创建单独的窗口，但是一个常规试图(有种哲学的味道)，和常规试图关键的区别是允许TextureView移动,动画,例如,myView.setAlpha(0.5f)

使用TextureView是简单的,你需要弄明白,用TextureView来呈现内容下面的列子演示了相机预览到的帧是怎么渲染到TextureView上的

 public class LiveCameraActivity extends Activity implements TextureView.SurfaceTextureListener {
       private Camera mCamera;
       private TextureView mTextureView;
 
       protected void onCreate(Bundle savedInstanceState) {
           super.onCreate(savedInstanceState);
 
           mTextureView = new TextureView(this);
           mTextureView.setSurfaceTextureListener(this);
 
           setContentView(mTextureView);
       }
 
       public void onSurfaceTextureAvailable(SurfaceTexture surface, int width, int height) {
          mCamera = Camera.open();
 
           try {
              mCamera.setPreviewTexture(surface);
               mCamera.startPreview();
           } catch (IOException ioe) {
               // Something bad happened
          }
       }
 
       public void onSurfaceTextureSizeChanged(SurfaceTexture surface, int width, int height) {
           // Ignored, Camera does all the work for us
       }
 
       public boolean onSurfaceTextureDestroyed(SurfaceTexture surface) {
           mCamera.stopPreview();
          mCamera.release();
           return true;
       }
 
       public void onSurfaceTextureUpdated(SurfaceTexture surface) {
           // Invoked every time there's a new Camera preview frame
       }
   }


TextureView's SurfaceTexture 可以通过调用getSurfaceTexture获得,或者通过SurfaceTextureListener
重要的是 只有在将TextureView附加到窗口之后，才可以使用SurfaceTexture,因此高度推荐你用一个listener通知SurfaceTexture可以用.

另外还有一点就是,久久一个生产者使用TextureView,例如,你用TextureView展示一个相机预览,你就不能同时画到TextureView