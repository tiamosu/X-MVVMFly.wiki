## 1 开发准备

### 1.1 导入框架

```gradle
implementation 'me.tiamosu:fly:{最新版}'

---------------------- 以下是扩展库 ----------------------

//想使用 Glide 请依赖 fly-imageloader-glide 扩展库
implementation 'me.tiamosu:fly-imageloader-glide:{最新版}' 

//想使用 FlyHttp ( RxJava2 + Retrofit2 + OkHttp ) 请依赖 fly-http 扩展库
implementation 'me.tiamosu:fly-http:{最新版}' 
```

### 1.2 配置 build.gradle

* 在 app 的 build.gradle 中进行 Lambda 配置

```gradle
android {
    compileOptions {
        targetCompatibility JavaVersion.VERSION_1_8
        sourceCompatibility JavaVersion.VERSION_1_8
    }
    kotlinOptions {
        jvmTarget = "1.8"
    }
}
```

### 1.3 配置 AndroidManifest

#### 1.3.1 添加权限

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
```

#### 1.3.2 指定 Application

> 本框架想要正常运行需要使用框架提供的 BaseFlyApplication, 当然您也可以自定义一个 Application 继承于它，也可以直接将  BaseFlyApplication 的代码复制到您自定义的 Application 中 (里面只有几行代码), 但是我并不推荐您使用后面的两种方式, 因为本框架已经向开发者提供了 [ConfigModule#injectAppLifecycle](#21-configmodule) 方法, 可以在运行时动态的向 BaseFlyApplication 的任意生命周期中插入任意代码, 这样即使您不需要自定义 Application, 也可以做到初始化自己的业务

```xml
<application 
    android:name="com.tiamosu.fly.base.BaseFlyApplication">
</application>
```

#### 1.3.3 配置框架自定义属性

> 本框架使用和 Glide v3.0 相同的方式来配置自定义属性, 需要在 AndroidManifest 中声明它, [详情](#21-configmodule)

```xml
<!-- fly 配置 -->
<application>
    <meta-data
        android:name="com.tiamosu.fly.module.common.config.GlobalConfiguration"
        android:value="ConfigModule" />
</application>
```

> 如果您想使用 Glide, 请看 [fly-imageloader-glide](#41-fly-imageloader-glide)

### 1.4 混淆
本框架已配置混淆，工程会自动传递混淆，使用时无需另行配置。
* fly: [consumer-rules.pro](https://github.com/tiamosu/X-MVVMFly/blob/master/fly/consumer-rules.pro)、
       [proguard-android-common.pro](https://github.com/tiamosu/X-MVVMFly/blob/master/fly/proguard-android-common.pro)
* fly-http：[consumer-rules.pro](https://github.com/tiamosu/X-MVVMFly/blob/master/fly-http/consumer-rules.pro)
* fly-imageloader-glide：[consumer-rules.pro](https://github.com/tiamosu/X-MVVMFly/blob/master/fly-imageloader-glide/consumer-rules.pro)

## 2 快速开始

### 2.1 ConfigModule

> ConfigModule 用来给框架配置各种自定义属性和功能, 配合 [GlobalConfigModule](#31-app-全局配置信息使用-dagger-注入) 使用, 功能非常强大

* 新建一个类实现 `ConfigModule` 接口, 并在 AndroidManifest 中声明

```kotlin
class GlobalConfiguration : ConfigModule {

    override fun applyOptions(context: Context, builder: GlobalConfigModule.Builder) {
        //使用 builder 可以为框架配置一些信息
    }

    override fun injectAppLifecycle(context: Context, lifecycles: MutableList<IFlyAppLifecycles>) {
        //向 Application 的生命周期中注入一些自定义逻辑
    }
}
```

```xml
<!-- fly 配置 -->
<application>
    <meta-data
        android:name="com.tiamosu.fly.module.common.config.GlobalConfiguration"
        android:value="ConfigModule" />
</application>
```

### 2.2 AppComponent

> Application 的生命周期和 App 是一致的, 所以适合提供一些单例对象, 本框架使用 Dagger2 管理, 使用 AppComponent 来提供全局所有的单例对象, 现在在 App 的任何地方, 都可通过 BaseFlyApplication (可自定义 Application, 实现 IFlyApp 接口即可) 的 getAppComponent() (非静态) 方法 (快捷方法 getAppComponent()), 拿到 AppComponent 里面声明的所有单例对象

```kotlin
@Singleton
@Component(modules = [AppModule::class, ClientModule::class, GlobalConfigModule::class])
interface AppComponent {

    /**
     * 用于管理网络请求层, 以及数据缓存层
     *
     * @return [IRepositoryManager]
     */
    fun repositoryManager(): IRepositoryManager

    /**
     * RxJava 错误处理管理类
     *
     * @return [RxErrorHandler]
     */
    fun rxErrorHandler(): RxErrorHandler

    /**
     * 图片加载管理器, 用于加载图片的管理类, 使用策略者模式, 可在运行时动态替换任何图片加载框架
     * 需要在 [com.tiamosu.fly.integration.ConfigModule.applyOptions] 中
     * 手动注册 [com.tiamosu.fly.http.imageloader.BaseImageLoaderStrategy], [ImageLoader] 才能正常使用
     */
    fun imageLoader(): ImageLoader

    /**
     * 网络请求框架
     *
     * @return [OkHttpClient]
     */
    fun okHttpClient(): OkHttpClient

    /**
     * @return [Retrofit]
     */
    fun retrofit(): Retrofit

    /**
     * Json 序列化库
     *
     * @return [Gson]
     */
    fun gson(): Gson

    /**
     * 缓存文件根目录 (Glide 的缓存都已经作为子文件夹放在这个根目录下), 应该将所有缓存都统一放到这个根目录下
     * 便于管理和清理, 可在 [com.tiamosu.fly.integration.ConfigModule.applyOptions] 中配置
     *
     * @return [File]
     */
    fun cacheFile(): File

    /**
     * 用来存取一些整个 App 公用的数据, 切勿大量存放大容量数据, 这里的存放的数据和 [Application] 的生命周期一致
     *
     * @return [Cache]
     */
    fun extras(): Cache<String, Any?>

    /**
     * 用于创建框架所需缓存对象的工厂
     *
     * @return [Cache.Factory]
     */
    fun cacheFactory(): Cache.Factory<String, Any?>

    /**
     * 返回一个全局公用的线程池,适用于大多数异步需求。
     * 避免多个线程池创建带来的资源消耗。
     *
     * @return [ExecutorService]
     */
    fun executorService(): ExecutorService

    fun inject(delegate: FlyAppDelegate)

    @Component.Builder
    interface Builder {
        @BindsInstance
        fun application(application: Application): Builder

        fun globalConfigModule(globalConfigModule: GlobalConfigModule): Builder

        fun build(): AppComponent
    }
}
```

### 2.3 RepositoryManager

> RepositoryManager 用来管理网络请求层

```kotlin
val apiService = getAppComponent().repositoryManager()
    .obtainRetrofitService(ApiService::class.java)
```

### 2.4 基础类使用

> ActivityAction、FragmentAction、ViewAction、LoadingAction、BundleAction、HandlerAction、KeyboardAction、NetAction 提供了相关 API，具体实现查看 [BaseFlyActivity](#241-baseflyactivity)、[BaseFlyFragment](#242-baseflyfragment)

```kotlin
interface ActivityAction : ViewAction, LoadingAction {

    /**
     * 可用于初始化前做相关处理，返回false则不进行
     */
    fun onCreateInit(savedInstanceState: Bundle?) = true

    /**
     * loading弹框配置
     */
    val loadingConfig: LoadingConfig
}
```

```kotlin
interface FragmentAction : ViewAction, LoadingAction {

    /**
     * loading弹框配置
     */
    val loadingConfig: LoadingConfig
}
```

```kotlin
interface ViewAction {

    /**
     * 上下文
     */
    fun getContext(): Context

    /**
     * 用于布局加载，如果[getLayoutId]返回0，则不会生产视图
     */
    fun getLayoutId(): Int

    /**
     * 生成布局视图
     */
    fun setContentView()

    /**
     * 用于初始化参数
     */
    fun initParameters(bundle: Bundle?)

    /**
     * 用于初始化 View
     */
    fun initView(rootView: View?)

    /**
     * 用于绑定事件
     */
    fun initEvent()

    /**
     * 创建观察者
     */
    fun createObserver()

    /**
     * 再次可见时，是否重新请求数据，默认为false则只请求一次数据
     */
    fun isNeedReload() = false

    /**
     * 用于加载数据、处理相关业务逻辑等（Fragment懒加载）
     */
    fun doBusiness()
}
```

```kotlin
interface LoadingAction {

    /**
     * 展示loading弹框
     */
    fun showLoading() {
        showLoading(null)
    }

    /**
     * 展示loading弹框
     */
    fun showLoading(config: LoadingConfig?)

    /**
     * 隐藏loading弹框
     */
    fun hideLoading()
}
```

```kotlin
interface BundleAction {
    val bundle: Bundle?

    fun getInt(name: String): Int {
        return getInt(name, 0)
    }

    fun getInt(name: String, defaultValue: Int): Int {
        val bundle = bundle ?: return defaultValue
        return bundle.getInt(name, defaultValue)
    }

    fun getLong(name: String): Long {
        return getLong(name, 0)
    }

    fun getLong(name: String, defaultValue: Long): Long {
        val bundle = bundle ?: return defaultValue
        return bundle.getLong(name, defaultValue)
    }

    fun getFloat(name: String): Float {
        return getFloat(name, 0f)
    }

    fun getFloat(name: String, defaultValue: Float): Float {
        val bundle = bundle ?: return defaultValue
        return bundle.getFloat(name, defaultValue)
    }

    fun getDouble(name: String): Double {
        return getDouble(name, 0.0)
    }

    fun getDouble(name: String, defaultValue: Double): Double {
        val bundle = bundle ?: return defaultValue
        return bundle.getDouble(name, defaultValue)
    }

    fun getBoolean(name: String): Boolean {
        return getBoolean(name, false)
    }

    fun getBoolean(name: String, defaultValue: Boolean): Boolean {
        val bundle = bundle ?: return defaultValue
        return bundle.getBoolean(name, defaultValue)
    }

    fun getString(name: String): String? {
        return getString(name, null)
    }

    fun getString(name: String, defaultValue: String?): String? {
        val bundle = bundle ?: return defaultValue
        return bundle.getString(name)
    }

    fun <P : Parcelable> getParcelable(name: String): P? {
        val bundle = bundle ?: return null
        return bundle.getParcelable(name)
    }

    @Suppress("UNCHECKED_CAST")
    fun <S : Serializable> getSerializable(name: String): S? {
        val bundle = bundle ?: return null
        return bundle.getSerializable(name) as? S
    }

    fun getStringArrayList(name: String): ArrayList<String>? {
        val bundle = bundle ?: return null
        return bundle.getStringArrayList(name)
    }

    fun getIntegerArrayList(name: String): ArrayList<Int>? {
        val bundle = bundle ?: return null
        return bundle.getIntegerArrayList(name)
    }
}
```

```kotlin
interface HandlerAction {

    /**
     * 获取 Handler
     */
    val handler get() = HANDLER

    /**
     * 延迟执行
     */
    fun post(r: Runnable?): Boolean {
        r ?: return false
        return postDelayed(r, 0)
    }

    /**
     * 延迟一段时间执行
     */
    fun postDelayed(r: Runnable?, delayMillis: Long): Boolean {
        r ?: return false
        var uptimeMillis = delayMillis
        if (uptimeMillis < 0) {
            uptimeMillis = 0
        }
        return postAtTime(r, SystemClock.uptimeMillis() + uptimeMillis)
    }

    /**
     * 在指定的时间执行
     */
    fun postAtTime(r: Runnable?, uptimeMillis: Long): Boolean {
        r ?: return false
        // 发送和当前对象相关的消息回调
        return HANDLER.postAtTime(r, this, uptimeMillis)
    }

    /**
     * 移除单个消息回调
     */
    fun removeCallbacks(r: Runnable?) {
        r?.let { HANDLER.removeCallbacks(it) }
    }

    /**
     * 移除全部消息回调
     */
    fun removeCallbacks() {
        // 移除和当前对象相关的消息回调
        HANDLER.removeCallbacksAndMessages(this)
    }

    companion object {
        val HANDLER = Handler(Looper.getMainLooper())
    }
}
```

```kotlin
interface KeyboardAction {

    /**
     * 显示软键盘
     */
    fun showKeyboard() {
        KeyboardUtils.showSoftInput()
    }

    /**
     * 显示软键盘
     */
    fun showKeyboard(activity: Activity) {
        KeyboardUtils.showSoftInput(activity)
    }

    /**
     * 显示软键盘
     */
    fun showKeyboard(view: View) {
        KeyboardUtils.showSoftInput(view)
    }

    /**
     * 隐藏软键盘
     */
    fun hideKeyboard(view: View) {
        KeyboardUtils.hideSoftInput(view)
    }

    /**
     * 隐藏软键盘
     */
    fun hideKeyboard(activity: Activity) {
        KeyboardUtils.hideSoftInput(activity)
    }

    /**
     * 隐藏软键盘
     */
    fun hideKeyboard(window: Window) {
        KeyboardUtils.hideSoftInput(window)
    }

    /**
     * 切换软键盘
     */
    fun toggleSoftInput() {
        KeyboardUtils.toggleSoftInput()
    }
}
```

```kotlin
interface NetAction {

    /**
     * 是否开启网络状态变化监听，默认不开启
     */
    fun isCheckNetChanged() = false

    /**
     * 网络状态变化监听，是否连接可用
     */
    fun onNetworkStateChanged(isConnected: Boolean) {}

    /**
     * 用于网络连接恢复后加载
     */
    fun onNetReConnect() {}
}
```

#### 2.4.1 [BaseFlyActivity](https://github.com/tiamosu/X-MVVMFly/blob/master/fly/src/main/java/com/tiamosu/fly/base/BaseFlyActivity.kt)

```kotlin
/**
 * 描述：生命周期调用顺序：[onCreate] → [initParameters] → [initView] → [createObserver]
 * → [initEvent] → [doBusiness] → [onStart] → [onResume] → [onPause] → [onStop] → [onDestroy]
 */
abstract class BaseFlyActivity : FlySupportActivity(),
    ActivityAction, BundleAction, HandlerAction, KeyboardAction, NetAction {

    private val networkDelegate by lazy { NetworkDelegate() }

    //是否在页面可见时加载数据，防止多次加载数据
    private var isVisibleLoadData = false

    final override val bundle
        get() = intent?.extras

    final override fun getContext() = this

    var rootView: View? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (!onCreateInit(savedInstanceState)) {
            return
        }
        initParameters(bundle)
        setContentView()
        initView(rootView)
        createObserver()
        initEvent()
        //添加网络状态监听
        networkDelegate.addNetworkObserve(this)
        tryLoadData(true)
    }

    override fun onResume() {
        super.onResume()
        if (isCheckNetChanged()) {
            networkDelegate.hasNetWork(this)
        }
        tryLoadData(false)
    }

    override fun onPause() {
        super.onPause()
        //隐藏软键盘，避免内存泄漏
        hideKeyboard(getContext())
    }

    override fun onDestroy() {
        super.onDestroy()
        isVisibleLoadData = false
        removeCallbacks()
        hideLoading()
    }

    override fun finish() {
        //隐藏软键盘，避免内存泄漏
        hideKeyboard(getContext())
        super.finish()
    }

    override fun onNewIntent(intent: Intent?) {
        super.onNewIntent(intent)
        //设置为当前的 Intent，避免 Activity 被杀死后重启 Intent 还是最原先的那个
        setIntent(intent)
    }

    override fun setContentView() {
        if (getLayoutId() > 0) {
            rootView = View.inflate(getContext(), getLayoutId(), null)
            setContentView(rootView)
            initSoftKeyboard()
        }
    }

    override val loadingConfig by lazy { LoadingConfig() }

    override fun showLoading(config: LoadingConfig?) {
        val newConfig = config ?: loadingConfig
        Loader.showLoading(newConfig.delayMillis, newConfig.dialog)
    }

    override fun hideLoading() {
        Loader.hideLoading()
    }

    /**
     * 初始化软键盘
     */
    protected open fun initSoftKeyboard() {
        //点击外部隐藏软键盘，提升用户体验
        getContentView()?.clickNoRepeat {
            //隐藏软键盘，避免内存泄漏
            hideKeyboard(getContext())
        }
    }

    /**
     * 和 setContentView 对应的方法
     */
    fun getContentView(): ViewGroup? {
        return findViewById(Window.ID_ANDROID_CONTENT)
    }

    private fun tryLoadData(isCreate: Boolean) {
        if (isCreate) {
            doBusiness()
        } else if (isNeedReload()) {
            if (isVisibleLoadData) {
                doBusiness()
            }
            isVisibleLoadData = true
        }
    }

    override fun dispatchKeyEvent(event: KeyEvent?): Boolean {
        val fragments = supportFragmentManager.fragments
        for (fragment in fragments) {
            //这个 Fragment 必须是 BaseFlyFragment 的子类，并且处于可见状态
            if (fragment !is BaseFlyFragment ||
                fragment.lifecycle.currentState != Lifecycle.State.RESUMED
            ) {
                continue
            }
            //将按键事件派发给 Fragment 进行处理
            if (fragment.dispatchKeyEvent(event)) {
                //如果 Fragment 拦截了这个事件，那么就不交给 Activity 处理
                return true
            }
        }
        return super.dispatchKeyEvent(event)
    }
}
```

#### 2.4.2 [BaseFlyFragment](https://github.com/tiamosu/X-MVVMFly/blob/master/fly/src/main/java/com/tiamosu/fly/base/BaseFlyFragment.kt)

```kotlin
/**
 * 描述：生命周期调用顺序：[onAttach] → [onCreate] → [initParameters] → [onCreateView]
 * → [onViewCreated] → [initView] → [createObserver] → [onActivityCreated] → [onResume]
 * → [initEvent] → [onFlySupportVisible] → [onFlyLazyInitView] → [doBusiness]
 * → [onPause] → [onFlySupportInvisible] → [onDestroyView] → [onDestroy] → [onDetach]
 */
abstract class BaseFlyFragment : FlySupportFragment(),
    FragmentAction, BundleAction, HandlerAction, KeyboardAction, NetAction {

    private val networkDelegate by lazy { NetworkDelegate() }

    //是否是第一次加载数据，防止多次加载数据
    private var isFirstLoadData = true

    //懒加载初始化优化，防止页面切换动画还未执行完毕时进行数据加载导致渲染卡顿现象
    private var hasCreateAnimation = false
    private var isLazyInitView = false
    private var isAnimationEnd = false

    var inflater: LayoutInflater? = null
    var container: ViewGroup? = null
    var rootView: View? = null

    final override val bundle
        get() = arguments

    final override fun getContext() = activity

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        initParameters(bundle)
    }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        this.inflater = inflater
        this.container = container
        setContentView()
        return rootView
    }

    override fun setContentView() {
        if (rootView == null) {
            if (getLayoutId() > 0) {
                rootView = inflater?.inflate(getLayoutId(), container, false)
            }
        } else {
            // 缓存的 rootView 需要判断是否已经被加过 parent，如果有 parent 需要从 parent 删除，
            // 要不然会发生这个 rootView 已经有 parent 的错误。
            (rootView?.parent as? ViewGroup)?.removeView(rootView)
        }
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        isFirstLoadData = true
        initView(rootView)
        createObserver()
    }

    override fun onDestroyView() {
        super.onDestroyView()
        rootView = null
    }

    override fun onDestroy() {
        super.onDestroy()
        removeCallbacks()
    }

    final override fun onLazyInitView() {
        super.onLazyInitView()
        isLazyInitView = true
        initEvent()
        //添加网络状态监听
        networkDelegate.addNetworkObserve(this)
    }

    final override fun onSupportVisible() {
        super.onSupportVisible()
        onFlySupportVisible()

        if (isCheckNetChanged()) {
            networkDelegate.hasNetWork(this)
        }
        if (isFirstLoadData) {
            if (!hasCreateAnimation || isAnimationEnd) {
                tryLazyLoad()
            }
        } else {
            if (isNeedReload()) {
                doBusiness()
            }
        }
    }

    final override fun onSupportInvisible() {
        super.onSupportInvisible()
        onFlySupportInvisible()
    }

    override fun onCreateAnimation(transit: Int, enter: Boolean, nextAnim: Int): Animation? {
        if (nextAnim <= 0) {
            isAnimationEnd = true
            return super.onCreateAnimation(transit, enter, nextAnim)
        }

        hasCreateAnimation = true
        return AnimationUtils.loadAnimation(context, nextAnim).apply {
            setAnimationListener(object : Animation.AnimationListener {
                override fun onAnimationStart(animation: Animation?) {}
                override fun onAnimationRepeat(animation: Animation?) {}
                override fun onAnimationEnd(animation: Animation?) {
                    isAnimationEnd = true
                    if (enter && isLazyInitView && isFirstLoadData) {
                        tryLazyLoad()
                    }
                }
            })
        }
    }

    override val loadingConfig by lazy { LoadingConfig() }

    override fun showLoading(config: LoadingConfig?) {
        val newConfig = config ?: loadingConfig
        (context as? BaseFlyActivity)?.showLoading(newConfig)
    }

    override fun hideLoading() {
        (context as? BaseFlyActivity)?.hideLoading()
    }

    private fun tryLazyLoad() {
        onFlyLazyInitView()
        doBusiness()
        isFirstLoadData = false
    }

    /**
     * Fragment 按键事件派发
     */
    internal fun dispatchKeyEvent(event: KeyEvent?): Boolean {
        val fragments = childFragmentManager.fragments
        for (fragment in fragments) {
            //这个子 Fragment 必须是 BaseFlyFragment 的子类，并且处于可见状态
            if (fragment !is BaseFlyFragment ||
                fragment.lifecycle.currentState != Lifecycle.State.RESUMED
            ) {
                continue
            }
            //将按键事件派发给子 Fragment 进行处理
            if (fragment.dispatchKeyEvent(event)) {
                //如果子 Fragment 拦截了这个事件，那么就不交给父 Fragment 处理
                return true
            }
        }
        return when (event?.action) {
            KeyEvent.ACTION_DOWN -> onKeyDown(event.keyCode, event)
            KeyEvent.ACTION_UP -> onKeyUp(event.keyCode, event)
            else -> false
        }
    }

    /**
     * 按键按下事件回调，默认不拦截按键事件
     */
    open fun onKeyDown(keyCode: Int, event: KeyEvent) = false

    /**
     * 按键抬起事件回调，默认不拦截按键事件
     */
    open fun onKeyUp(keyCode: Int, event: KeyEvent) = false
}
```

#### 2.4.3 ViewPager2 懒加载适配

> 详情查看：[FlySupportFragment](https://github.com/tiamosu/X-MVVMFly/blob/master/fly/src/main/java/com/tiamosu/fly/fragmentation/FlySupportFragment.kt)

```kotlin
open class FlySupportFragment : Fragment(), IFlySupportFragment {
    protected val fragmentTag by lazy { this.javaClass.simpleName }
    private val delegate by lazy { FlySupportFragmentDelegate(this) }
    internal lateinit var activity: AppCompatActivity

    override fun getSupportDelegate() = delegate

    override fun onAttach(context: Context) {
        super.onAttach(context)
        Log.d(fragmentTag, "onAttach")
        delegate.onAttach()
        activity = context as AppCompatActivity
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d(fragmentTag, "onCreate")
        delegate.onCreate(savedInstanceState)
    }

    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        delegate.onSaveInstanceState(outState)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        Log.d(fragmentTag, "onCreateView")
        super.onViewCreated(view, savedInstanceState)
        Log.d(fragmentTag, "onViewCreated")
    }

    override fun onActivityCreated(savedInstanceState: Bundle?) {
        super.onActivityCreated(savedInstanceState)
        Log.d(fragmentTag, "onActivityCreated")
        delegate.onActivityCreated()
    }

    override fun onResume() {
        super.onResume()
        Log.d(fragmentTag, "onResume")
        delegate.onResume()
    }

    override fun onPause() {
        super.onPause()
        Log.d(fragmentTag, "onPause")
        delegate.onPause()
    }

    override fun onDestroyView() {
        Log.d(fragmentTag, "onDestroyView")
        delegate.onDestroyView()
        super.onDestroyView()
    }

    override fun onDestroy() {
        super.onDestroy()
        Log.d(fragmentTag, "onDestroy")
    }

    override fun onDetach() {
        super.onDetach()
        Log.d(fragmentTag, "onDetach")
    }

    override fun onHiddenChanged(hidden: Boolean) {
        super.onHiddenChanged(hidden)
        Log.d(fragmentTag, "onHiddenChanged：$hidden")
        delegate.onHiddenChanged(hidden)
    }

    override fun onLazyInitView() {}
    override fun onSupportVisible() {}
    override fun onSupportInvisible() {}

    /**
     * 用于某些场景的懒加载，比如 FragmentAdapter 的懒加载、同级 Fragment 切换的懒加载
     */
    override fun onFlyLazyInitView() {
        Log.d(
            fragmentTag,
            "onFlyLazyInitView 用于某些场景的懒加载，比如 FragmentAdapter 的懒加载、同级 Fragment 切换的懒加载"
        )
    }

    /**
     * Fragment 对用户可见时
     */
    override fun onFlySupportVisible() {
        Log.d(fragmentTag, "onFlySupportVisible 真正的 Resume，开始相关操作")
    }

    /**
     * Fragment 对用户不可见时
     */
    override fun onFlySupportInvisible() {
        Log.d(fragmentTag, "onFlySupportInvisible 真正的 Pause，结束相关操作")
    }

    /**
     * 当 Fragment 对用户可见，执行 [onFlySupportVisible]
     */
    override fun isFlySupportVisible() = delegate.isSupportVisible()

    /**
     * 按返回键触发,前提是 [FlySupportActivity] 的 [FlySupportActivity.onBackPressed] 方法能被调用
     *
     * @return false 则继续向上传递，true 则消费掉该事件
     */
    override fun onBackPressedSupport() = delegate.onBackPressedSupport()
}
```

#### 2.4.4 Fragment 返回监听

> 重写函数 onBackPressedSupport() : Boolean 即可，示例请查看 [MainFragment](https://github.com/tiamosu/X-MVVMFly/blob/master/app/src/main/java/com/tiamosu/fly/demo/ui/fragments/MainFragment.kt)

#### 2.4.5 ViewPager2 动态刷新示例
> 详情请查看 [ViewPager2Fragment](https://github.com/tiamosu/X-MVVMFly/blob/master/app/src/main/java/com/tiamosu/fly/demo/ui/fragments/ViewPager2Fragment.kt)

### 2.5 MVVM

#### 2.5.1 ViewModel

> Demo 中提供了对于 ViewModel 的一些简单应用，支持延迟初始化加载。在 [BaseViewModel](https://github.com/tiamosu/X-MVVMFly/blob/master/easy-core/src/main/java/com/tiamosu/fly/core/base/BaseViewModel.kt) 中，添加了常用的一些 api 回调，比如：showToast()、showLoading()、hideLoading() 等，用户可自行配置。

```kotlin
 //支持入参
 private val viewModel: MainViewModel by lazyViewModel(vararg arguments: Any)
```

> Demo 中还实现了 Application 级的 [SharedViewModel](https://github.com/tiamosu/X-MVVMFly/blob/master/easy-core/src/main/java/com/tiamosu/fly/core/callback/SharedViewModel.kt) ，可用于页面间通信。

#### 2.5.2 LiveData

> 库中提供了 [EventLiveData](https://github.com/tiamosu/X-MVVMFly/blob/master/fly/src/main/java/com/tiamosu/fly/callback/EventLiveData.kt)，用于 callback 的情况，配合 MutableLiveData & SharedViewModel 的使用，发送完成后会把发送的对象自动销毁，防止内存增加

#### 2.5.3 DataBinding

> Demo 中提供了 [BaseVmDbActivity](https://github.com/tiamosu/X-MVVMFly/blob/master/easy-core/src/main/java/com/tiamosu/fly/core/base/BaseVmDbActivity.kt)、[BaseVmDbFragment](https://github.com/tiamosu/X-MVVMFly/blob/master/easy-core/src/main/java/com/tiamosu/fly/core/base/BaseVmDbFragment.kt)，具体用法：[查看示例](https://github.com/tiamosu/X-MVVMFly/blob/master/app/src/main/java/com/tiamosu/fly/demo/ui/fragments/MainFragment.kt)

```gradle
android {
    //AS4.0以下
    dataBinding {
        enabled = true
    }

    //AS4.0以上
    buildFeatures {
        dataBinding = true
    }
}
```

#### 2.5.4 Navigation 扩展
> 详细查看 [NavigationKt](https://github.com/tiamosu/X-MVVMFly/blob/master/fly/src/main/java/com/tiamosu/fly/integration/ext/NavigationKt.kt)

## 3 功能使用

> 可通过 getAppComponent() 拿到 AppComponent 中提供的相关实例。[AppComponent](https://github.com/tiamosu/X-MVVMFly/blob/master/fly/src/main/java/com/tiamosu/fly/di/component/AppComponent.kt)

### 3.1 App 全局配置信息(使用 Dagger 注入)

> GlobalConfigModule 使用建造者模式将 App 的全局配置信息封装进 Module (使用 Dagger 注入到需要配置信息的地方), 可以配置 CacheFile、Interceptor 等, 甚至于 Retrofit、Okhttp、Gson 都可以自定义配置, 因为使用的是建造者模式, 所以如您有其他配置信息需要使用 Dagger 注入, 直接就可以添加进 Builder, 并且不会影响到其他地方

* GlobalConfigModule 需依赖于 [ConfigModule](#21-configmodule) 使用

```kotlin
class GlobalConfiguration : ConfigModule {

    private val headers by lazy {
        HttpHeaders().apply {
            put(HttpHeaders.HEAD_KEY_ACCEPT, "*/*")
        }
    }

    override fun applyOptions(context: Context, builder: GlobalConfigModule.Builder) {
        //使用 builder 可以为框架配置一些信息
        builder
             //添加域名
            .baseurl(Api.APP_DOMAIN)
             //添加 okHttp 拦截器
            .addInterceptor(HeadersInterceptor(headers))
             //okHttp 参数配置
            .okhttpConfiguration(object : ClientModule.OkHttpConfiguration {
                override fun configOkHttp(context: Context, okHttpBuilder: OkHttpClient.Builder) {
                }
            })
             //Retrofit 参数配置
            .retrofitConfiguration(object : ClientModule.RetrofitConfiguration {
                override fun configRetrofit(context: Context, retrofitBuilder: Retrofit.Builder) {
                }
            })
             //Gson 参数配置
            .gsonConfiguration(object : AppModule.GsonConfiguration {
                override fun configGson(context: Context, builder: GsonBuilder) {
                }
            })
    }
}
```

### 3.2 全局捕捉 Http 请求和响应

> 在 [全局配置类](#31-app-全局配置信息使用-dagger-注入) 中通过 GlobalConfigModule.Builder.globalHttpHandler() 方法传入 GlobalHttpHandler

```kotlin
class GlobalConfiguration : ConfigModule {

    override fun applyOptions(context: Context, builder: GlobalConfigModule.Builder) {
        builder
            .globalHttpHandler(object : GlobalHttpHandler {
                /**
                 * 这里可以先客户端一步拿到每一次 Http 请求的结果, 可以先解析成 Json, 再做一些操作, 如检测到 token 过期后
                 * 重新请求 token, 并重新执行请求
                 *
                 * @param httpResult 服务器返回的结果 (已被框架自动转换为字符串)
                 * @param chain [Interceptor.Chain]
                 * @param response [Response]
                 * @return
                 */
                override fun onHttpResultResponse(
                    httpResult: String?,
                    chain: Interceptor.Chain,
                    response: Response
                ): Response {
                    return response
                }
                
                /**
                 * 这里可以在请求服务器之前拿到 [Request], 做一些操作比如给 [Request] 统一添加 token 或者 header 以及参数加密等操作
                 *
                 * @param chain [Interceptor.Chain]
                 * @param request [Request]
                 * @return
                 */
                override fun onHttpRequestBefore(
                    chain: Interceptor.Chain,
                    request: Request
                ): Request {
                    return request
                }
            })
    }
}
```

### 3.3 全局错误处理及发生错误时重新执行

> 如果需要使用 Rxjava 的全局错误处理, 需要在 [全局配置类](#31-app-全局配置信息使用-dagger-注入) 中通过 GlobalConfigModule.Builder.responseErroListener() 方法传入 ResponseErroListener, 并在 Rxjava 每次订阅调用 subscribe() 方法时, 传入 ErrorHandleSubscriber 实例, ErrorHandleSubscriber 实例的创建需要传入 AppComponent 中提供的 RxErrorHandler, ErrorHandleSubscriber 已经默认实现了 OnError 方法, 如想自定义可以重写 OnError 方法

```kotlin
class GlobalConfiguration : ConfigModule {

    override fun applyOptions(context: Context, builder: GlobalConfigModule.Builder) {
        //RxJava2 取消订阅后，抛出的异常无法捕获，将导致程序崩溃，处理方法如下：
        setRxJavaErrorHandler(object : RxJavaErrorHandlerCallback {
            override fun onCallback(throwable: Throwable?): Boolean {
                //自行拦截处理，默认返回 false； 若返回 true，则不继续往下执行
                return false
            }
        })

        builder.responseErrorListener(ResponseErrorListenerImpl())
    }
}
```

### 3.4 ImageLoader 如何扩展以及切换图片请求框架

> 本框架默认使用 Glide 实现图片加载功能, 使用 ImageLoader 为业务层提供统一的图片请求接口, ImageLoader 使用策略模式和建造者模式, 可以动态切换图片请求框架 (比如说切换成 Picasso), 并且加载图片时传入的参数也可以随意扩展 ( loadImage() 方法在需要扩展参数时, 调用端也不需要改动, 全部通过 Builder 扩展, 比如您想让内部的图片加载框架清除缓存，您只需要定义个 boolean 字段, 内部的图片加载框架根据这个字段 if|else 做不同的操作, 其他操作同理, 当需要切换图片请求框架或图片请求框架升级后变更了 Api 时, 这里可以将影响范围降到最低, 所以封装 ImageLoader 是为了屏蔽这个风险)

* 本框架默认提供了 GlideImageLoaderStrategy 和 ImageConfigImpl 简单实现了图片加载逻辑 (需要依赖 fly-imageloader-glide 扩展库, 并自行通过 GlobalConfigModule.Builder#imageLoaderStrategy(GlideImageLoaderStrategy()) 完成注册), 方便快速使用, 但开发中难免会遇到复杂的使用场景, 所以本框架推荐即使不切换图片请求框架继续使用 Glide, 也请按照下面的方法, 自行实现图片加载策略, 因为默认实现的 GlideImageLoaderStrategy 是直接打包进框架的, 如果是远程依赖, 当遇到满足不了需求的情况, 您将不能扩展里面的逻辑

* 使用 ImageLoader 必须传入一个实现了 BaseImageLoaderStrategy 接口的图片加载实现类从而实现动态切换, 所以首先要实现BaseImageLoaderStrategy, 实现时必须指定一个继承自 ImageConfig 的实现类, 使用建造者模式, 可以储存一些信息, 比如 URL、ImageView、Placeholder 等, 可以不断的扩展, 供图片加载框架使用

```kotlin
class PicassoImageLoaderStrategy : BaseImageLoaderStrategy<PicassoImageConfig> {

    override fun loadImage(
        context: Context,
        config: PicassoImageConfig
    ) {
        Picasso.with(context)
            .load(config.any)
            .into(config.imageView)
    }

    override fun clear(
        context: Context,
        config: PicassoImageConfig
    ) {
    }
}
```

* 实现 ImageConfig, 使用建造者模式 (创建新的 PicassoImageConfig 适用于新项目, 如果想重构之前的项目, 使用其他图片加载框架, 为了避免影响之前的代码, 请继续使用默认提供的 ImageConfigImpl 或者您之前自行实现的 ImageConfig, 继续扩展里面的属性)

```kotlin
class PicassoImageConfig private constructor(builder: Buidler) : ImageConfig() {

    init {
        this.any = builder.url
        this.imageView = builder.imageView
        this.placeholder = builder.placeholder
        this.error = builder.errorPic
    }

    class Buidler {
        var url: String? = null
        var imageView: ImageView? = null
        var placeholder = 0
        var errorPic = 0

        fun url(url: String?): Buidler {
            this.url = url
            return this
        }

        fun placeholder(placeholder: Int): Buidler {
            this.placeholder = placeholder
            return this
        }

        fun errorPic(errorPic: Int): Buidler {
            this.errorPic = errorPic
            return this
        }

        fun imageView(imageView: ImageView?): Buidler {
            this.imageView = imageView
            return this
        }

        fun build(): PicassoImageConfig {
            checkNotNull(url) { "url is required" }
            checkNotNull(imageView) { "imageView is required" }
            return PicassoImageConfig(this)
        }
    }

    companion object {

        @JvmStatic
        fun builder(): Buidler {
            return Buidler()
        }
    }
}
```

* 在 App 刚刚启动初始化时, 通过 [GlobalConfigModule](#31-app-全局配置信息使用-dagger-注入) 传入上面扩展的 PicassoImageLoaderStrategy, 也可以在 App 运行期间通过 AppComponent 拿到 ImageLoader 对象后, 调用 setLoadImgStrategy(PicassoImageLoaderStrategy()) 替换之前的实现 (默认使用 `Glide`)

```kotlin
方法一：通过 GlobalConfigModule 传入
class GlobalConfiguration : ConfigModule {
    
    override fun applyOptions(
        context: Context,
        builder: GlobalConfigModule.Builder
    ) {
        builder.imageLoaderStrategy(PicassoImageLoaderStrategy())
    }
}

方法二：拿到 AppComponent 中的 ImageLoader, 通过方法传入
getAppComponent().imageLoader()
    .setLoadImgStrategy(PicassoImageLoaderStrategy())

使用方法：
ImageLoader.loadImage(
    PicassoImageConfig
        .builder()
        .url(url)
        .imageView(iv)
        .build()
)
```

### 3.5 FlyAppDelegate(代理 Application 的生命周期)

> FlyAppDelegate 可以代理 Application 的生命周期, 在对应的生命周期, 执行对应的逻辑, 因为 Java 只能单继承, 所以当遇到某些三方库需要继承于它的 Application 的时候, 就只有自定义 Application 并继承于三方库的 Application, 这时就不用再继承 BaseFlyApplication, 只用在自定义 Application 中对应的生命周期调用 FlyAppDelegate 的对应方法 (Application 一定要实现 IFlyApp 接口), 框架就能照常运行, 并且 Application 中对应的生命周期可使用以下方式扩展

```kotlin
class GlobalConfiguration : ConfigModule {
    
    override fun injectAppLifecycle(
        context: Context,
        lifecycles: MutableList<IFlyAppLifecycles>
    ) {
        //AppLifecycles 的所有方法都会在基类 Application 对应的生命周期中被调用, 所以可以在对应的方法中扩展一些自己需要的逻辑
        lifecycles.add(object : IFlyAppLifecycles {
            override fun attachBaseContext(context: Context) {}
            override fun onCreate(application: Application) {}
            override fun onTerminate(application: Application) {}
            override fun onConfigurationChanged(configuration: Configuration) {}
            override fun onLowMemory() {}
            override fun onTrimMemory(level: Int) {}
        })
    }
}
```

## 4 Fly 扩展库

### 4.1 fly-imageloader-glide

> fly-imageloader-glide 扩展库中实现了基于 Glide 的 ImageLoaderStrategy, 如果想使用其他图片加载框架, 请自行实现 ImageLoaderStrategy, 关于 ImageLoaderStrategy 的介绍, 请看 [这里](#34-imageloader-如何扩展以及切换图片请求框架)

* 依赖 fly-imageloader-glide

```gradle
implementation 'me.tiamosu:fly-imageloader-glide:{最新版}' 
```

* 注册 GlideImageLoaderStrategy

```kotlin
class GlobalConfiguration : ConfigModule {
    
    override fun applyOptions(
        context: Context,
        builder: GlobalConfigModule.Builder
    ) {
        builder.imageLoaderStrategy(GlideImageLoaderStrategy())
    }
}
```

* 使用方式

```kotlin
ImageLoader.loadImage(
    ImageConfigImpl
        .builder()
        .load(url)
        .into(iv)
        .build()
)
```

### 4.2 fly-http

* 依赖 fly-http

```gradle
implementation 'me.tiamosu:fly-http:{最新版}' 
```

> 该库基于 [RxEasyHttp](https://github.com/zhou-you/RxEasyHttp) 实现的。主要功能：1、全局设置超时时间；2、支持请求错误重试相关参数，包括重试次数、重试延时时间；3、支持支持get、post、put、delete请求；4、支持支持自定义请求；5、支持文件上传、下载（支持断点下载）；6、支持全局公共请求头；7、支持全局公共参数；8、支持okHttp相关参数，包括拦截器；9、支持Retrofit相关参数；10、支持Cookie管理

#### 4.2.1 全局配置

```kotlin
class App : BaseApplication() {

    override fun onCreate() {
        super.onCreate()
        val httpHeaders = HttpHeaders()
        httpHeaders.put(HttpHeaders.HEAD_KEY_USER_AGENT, HttpHeaders.userAgent)
        FlyHttp.instance
            .debug("FlyHttp", BuildConfig.DEBUG)
            .setBaseUrl(Api.APP_DOMAIN)
            .setReadTimeOut(60 * 1000)
            .setWriteTimeOut(60 * 1000)
            .setConnectTimeout(60 * 1000)
            .setOkHttpProxy(Proxy.NO_PROXY)
            .setHostnameVerifier(HttpsUtils.DefaultHostnameVerifier())
            .setCertificates()
            .addInterceptor(CustomSignInterceptor())
            .setOkHttpConnectionPool(ConnectionPool())
            .setCallbackExecutor(getAppComponent().executorService())
            .addCommonHeaders(httpHeaders)
    }
}
```

> 配置优先级方面：BaseRequest > FlyHttp > GlobalConfiguration#applyOptions [全局配置类](#31-app-全局配置信息使用-dagger-注入)

#### 4.2.2 Callback回调

* 主要分为两大类：①、缓存回调 (CacheResultCallback)；②、非缓存回调 (ResultCallback)

> 缓存回调：主要实现对于字符串 string 进行缓存。其中提供了 StringCallback (返回字符串)、JsonCallback (返回Json数据) 两个回调，用户可自行继承 CacheResultCallback 实现功能。JsonCallback 构造函数提供入参回调 IGenericsSerializator，用户可自行针对 Json 数据进行处理。库中提供了 [JsonConvert](https://github.com/tiamosu/X-MVVMFly/blob/master/fly-http/src/main/java/com/tiamosu/fly/http/convert/JsonConvert.kt) 对于字符串转 Json 数据的一个简单实现。

> 非缓存回调：提供了 BitmapCallback (返回图片Bitmap)、FileCallback (返回文件类型数据)、FileContentCallback (返回文本内容数据) 三个回调，用户可自行继承 ResultCallback 实现功能。


## 5 结语

* 感谢本框架所使用到的所有三方库的 Author，感谢各位对本库的喜欢~~~
