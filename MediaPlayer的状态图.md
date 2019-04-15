状态图在工程项目中，现在重点理解播放器的状态。

1、MediaPlayer由状态机进行管理，弧线表示播放器控制且驱动MediaPlayer状态进行过渡。有两种类型的弧，单箭头表示的是同步函数调用，双箭头表示的异步函数调用。

2、Idle状态及End状态
在MediaPlayer创建实例或者reset函数之后,播放器就被创建了,播放器就处于Idle状态,调用release函数后,就会变成End状态,在这两种状态之间就是MediaPlayer的生命周期。

3、新构造的MediaPlayer对象与调用reset()后的MediaPlayer对象之间有一个细微但重要的区别，在Idle状态()
getCurrentPosition(), getDuration(), getVideoHeight(), getVideoWidth(), setAudioAttributes(android.media.AudioAttributes), setLooping(boolean), setVolume(float, float), pause(), start(), stop(), seekTo(long, int), prepare() or prepareAsync() 如果在构造MediaPlayer对象之后立即调用了这些方法中的任何一个，用户提供的回调方法OnErrorListener.onError()不会被内部播放器引擎调用，对象状态保持不变;但是，如果在reset()之后立即调用这些方法，则由内部播放器引擎调用用户提供的回调方法OnErrorListener.onError()，对象将被转移到错误状态。

一旦不再使用MediaPlayer，就需要调用release函数，以便MediaPlayer资源得到合理释放，
当MediaPalyer处于End状态时，它将不能再被使用，这时候不能在回到MediaPalyer的其他状态，因为本次的生命周期已经结束。

由于支持的音视频格式分辨率过高，输入数据流超时，或者其他各种各样的原因导致播放失败。在这种错误的条件下，如果用户事先通过setOnListener注册过OnErrorListener，当player内部调用OnErrorKistener.OnError回调的时候，将会返回错误信息。一旦有错误，MediaPlayer会进入Error状态，为了重新使用MediaPlayer，调用reset函数，这时候将重新恢复到Idle状态，所以需要给MediaPlayer设置监听，出错后就要从播放器内部找到错误原因。


4、Initialized状态
当调用setDataSource(FileDescriptor)、setDataSource(String)、setDataSource(Contex,Uri)、setDataSource(FileDescriptor,long,long)其中一个构造函数，将MediaPlayer的Idle状态变成Initialized状态,如果setDataSource在非Idle状态时候调用,会抛出IllegalStateException异常,当重载setDataSource时,需要抛出LllegalArgumentExcption和IOException这两个异常


