基本用法Wiki

### 1.关于屏幕适配 

屏幕适配到：480 x 800、720 x 1080、1080 x 1920（以此为基准1dp=3px）、1440 x 2560。各位在写布局的时候，需要检查是否cover住所有的屏幕。如出现屏幕问题，建议配套使用多个布局

| 密度级别| 主流分辨率| dpi范围| dp/px|
| :--- | :----: | ----: |----: |
| ldpi| 240x320 | ~120 | 0.75|
| mdpi| 320x480 | ~160| 1|
| hdpi| 480x800 | ~240| 1.5|
| xhdpi| 720x1280 | ~320| 2|
| xxhdpi| 1080x1920 | ~480| 3|
| xxxhdpi| 1440x2560 | ~640| 4|

去除ldpi，以google规定的mdpi-160dpi为1:1的基准，则比例 –>  2 : 3 : 4 : 6 : 8（1 : 1.5 : 2 : 3 : 4）

### 2.（建议）统一SDK版本：

    buildToolsVersion = "27.0.3"

    compileSdkVersion = 27

    minSdkVersion = 15

    targetSdkVersion = 25

    supportLibraryVersion = "27.0.2"

### 3.关于主题颜色设置

      开发者在布局中，无需关注主题颜色的设置。如需要设置某个控件的颜色，有两种方式

      1.在布局中：设置颜色属性：?attr/colorPrimary 

      2.在代码中：设置颜色属性：如：textview.setTextColor(ThemeUtils.getColorPrimary(this));

 

### 4.关于横屏的问题

     横屏需要分别在activity的清单文件中配置，请加入如下代码：

     android:screenOrientation="portrait"   //禁止横屏

     一般需要加此代码。除非需要横屏操作的activity

 

### 5.关于条目的style：

    一个长条形条目，请使用统一的style：

    @style/BaseLongItemDefault
 

### 6.关于Edittext

      请用XEditText ，此控件可以灵活实现清除、密码可见与否的功能。详情见自定义attr的属性

 

### 7.关于异常

      所有的捕获到的exception，一定要用统一的处理方式
      AppExceptionHandler.doHandle(e, "xxx发生的异常");或者AppExceptionHandler.doHandle(e);
      不要用e.printStackTrace();
 

### 8.关于主题

        在Library中创建了两套基本主题：

        1.一套是基本的带appbar的主题（BaseAppTheme）

        2.另一套是沉浸式状态栏的主题（BaseAppThemeTranslucentBars）。

        建议所有页面主题采用这两套主题。

        如果有特殊需求，再自行创建，自行创建主题，务必要继承这两套基本主题。

        极个别情况下，可以自行创建与基本主题无关联的主题。

 

### 9.新的Activity加入Bar

   步骤：

          1.在布局中include一个默认的ToolBar： <include layout="@layout/base_layout_toolbar_default" />

          2.在代码中初始化ToolBar：

                 Toolbar toolbar = findViewById(R.id.toolbar);
                 setSupportActionBar(toolbar);
                 TextView title = findViewById(R.id.toolbar_title);
                 title.setText("设置");
                 getSupportActionBar().setDisplayHomeAsUpEnabled(true);
                 getSupportActionBar().setDisplayShowTitleEnabled(false);
                 toolbar.setNavigationOnClickListener(new View.OnClickListener() {
                         @Override
                         public void onClick(View view) {
                             finish();
                         }
                  });
 

 

### 10.关于TextView的颜色和字号

        一般情况下，不需要手动设置TextView的字号、颜色。主题内部已经做了颜色处理。除非有特殊需求需要修改颜色和字号。

        默认：黑色字体、14sp字号。
        如果需要灰色字体，请将TextView设置Style：BaseTextViewStyleSecond

 

### 11.底部弹框选择器

      采用开源项目PickerView 

      项目地址：https://github.com/Bigkoo/Android-PickerView
 

### 12.关于dialog，采用新版，

     采用开源项目material-dialogs

     项目地址：https://github.com/afollestad/material-dialogs


 
### 13.启动WebView：

   1>启动一个简单的WebView，没有任何协议。

    new WebViewLauncher.Builder(MainActivity.this)

          .setTitle("Title")//注意：一般不需要手动设置Title，在需要时添加

          .setUrl("http://www.baidu.com")

          .build()

          .go();



   2>启动一个具有NA-WEB协议的WebView（重要！！）

      2.1-->在onCreate方法里注册RxBus：

      BusHelper.get().register(this);
      2.2–>在onDestroy方法里取消注册RxBus（防止内存泄漏）：

      BusHelper.get().unregister(this);
      2.3-->启动具有NA-WEB协议的WebView

        new WebViewLauncher.Builder(MainActivity.this)

             .setTitle("Title")//注意：一般不需要手动设置Title，在需要时添加

             .setUrl("http://www.baidu.com")

             .build()

             .goNaWeb("拦截关键字");

     

      2.4-->订阅WebView的回传消息

      @Subscribe(thread = EventThread.MAIN_THREAD, tags = {@Tag(value = BusConstants.BUS_EVENT_NA_WEB_PARAMS)})

       public void onWebviewDataReceived(String s) {//这里的s就是WebView交互的数据

              WebViewHelper.parseParams(this,s);//必须有这行代码。这里处理了一些公用的协议数据

             //如果有特殊的协议，请在这里写：

             //code...你对协议的处理写在这里。

        }

 

   4>对外提供了一个公用的静态方法：

     WebViewHelper.ExitWebView();//退出WebView，可以在适当的时候调用。

   5>注意：

     WebView默认采用H5内部title标签里的内容作为title，如果需要写死title，请调用方法 .setTitle("Title")；

   6>提供了post请求的方式。

    只需要额外传递以一个postData的参数即可：

    采用build模式直接.setPostData(....);


 

   7>高级功能：

     如果现有的WebView页面功能无法满足你的需求，比如说，你需要自定义TitleBar，需要对WebView内部有一些特殊的处理。本库开放了自定义的方式。

     操作步骤如下：

        7.1>创建一个自定义的Fragment，需要继承AgentWebFragment（或者间接父类是AgentWebFragment），并实现Serializable序列化：

           public class TestWebFragment extends AgentWebFragment implements Serializable ......   

           在此Fragment中你可以实现你自己的UI/逻辑等。

        7.2>在此Fragment中创建getInstance的静态方法（注意，必须有此方法，且不能改方法名），例如。

 
            public static TestWebFragment getInstance(Bundle bundle) {
                TestWebFragment mBounceWebFragment = new TestWebFragment();
                if (mBounceWebFragment != null)
                     mBounceWebFragment.setArguments(bundle);
 
                return mBounceWebFragment;
            }
        7.3>启动WebView时候如下操作：

             new WebViewLauncher.Builder(MainActivity.this)

                 .setTitle("Title")//注意：一般不需要手动设置Title，在需要时添加

                 .setUrl("http://www.baidu.com")

                 .build()

                 .goCustom(TestWebFragment.class);//这里传入你的Fragment的class类

   

        7.4>如果需要传入此Fragment你自定义的数据（需是一个对象，且实现了序列化），请如下：

           new WebViewLauncher.Builder(MainActivity.this)

               .setTitle("Title")//注意：一般不需要手动设置Title，在需要时添加

               .setUrl("http://www.baidu.com")

               .setExtraData(new TestBean("cs", 1000000009))

               .build()

               .goCustom(TestWebFragment.class);


             取出数据：

             Serializable serializable = WebViewHelper.getWebViewExtraData(this);//然后将serializable强转成为你需要的对象类型即可。

             或者：Serializable serializable = this.getArguments().getSerializable(WebViewConfig.KEY_EXTRA_DATA);

   8>如果不想重写AgentWebFragment而需要更改WebView的主题，则可以通过setTheme传入一个主题即可。

   9>如果需要设置TitleBar字体颜色和图标颜色为白色，请通过设置.setBarLightMode(true)即可。


 

### 14.隐私数据保护处理

对于一些敏感的、隐私数据的存取，请用如下方式：

地址：https://github.com/changshuai7/DataPrivacy

注意：数据大小不可超过250字节，在使用时，请确认数据大小后在使用。否则会报错，请格外注意。


### 15.新增XButton
属性介绍：

| Attribute| default value| xml | java |
| :--- | :----: | ----: |----: |
| normalTextColor（普通的文字颜色）| original text color | normalTextColor | setNormalTextColor(int color)|
| pressedTextColor（按下的文字颜色）| original text color | pressedTextColor| setPressedTextColor(int color)|
| unableTextColor（不可点击文字颜色）| original text color | unableTextColor| setUnableTextColor(int color)|
| strokeDashWidth（虚线宽度）| 0 | strokeDashWidth | setStrokeDash(int dashWidth, int dashGap)|
| strokeDashGap（虚线间隙）| 0 | strokeDashGap| setStrokeDash(int dashWidth, int dashGap)|
| normalStrokeWidth（普通的边缘宽度）| 0 | normalStrokeWidth| setNormalStrokeWidth(int widht)|
| pressedStrokeWidth（按下的边缘宽度）| 0 | pressedStrokeWidth| setPressedStrokeWidth(int widht)|
| unableStrokeWidth（不可选中的边缘宽度）| 0 | unableStrokeWidth| setUnableStrokeWidth(int widht)|
| normalStrokeColor（普通的边缘颜色）| 0 | normalStrokeColor| setNormalStrokeColor(int color)|
| pressedStrokeColor（按下的边缘颜色）| 0 | pressedStrokeColor| setPressedStrokeColor(int color)|
| unableStrokeColor（不可点击的边缘颜色）| 0 | unableStrokeColor| setUnableStrokeColor(int color)|
| normalBackgroundColor（普通的背景颜色）| 0 | normalBackgroundColor| setNormalBackgroundColor(int color)|
| pressedBackgroundColor（按下的背景颜色）| 0 | pressedBackgroundColor| setPressedBackgroundColor(int color)|
| unableBackgroundColor（不可选中的背景颜色）|0 | unableBackgroundColor| setUnableBackgroundColor(int color)|
| radius（边角幅度）| 0 | radius | setRadius(int radius) / setRadius(float[] radii)|
| round（按钮两侧是否是半圆形）| false | round| setRound(boolean round)|
| animationDuration（切换效果动画时长）| 0ms| animationDuration| setAnimationDuration(int duration)|

需要注意的是，在使用颜色的时候，如果样式要跟随主题的，请如下配置：

normal颜色用：?attr/colorPrimary

press颜色用：?attr/colorPrimaryDark

unable颜色用：R.color.colorButtonUnable

 

以下例子仅供参考，请根据UI和业务来设定按钮的样式！

例子1：默认的按钮示例：

    <com.shuai.android.common_lib.library_common.widget.XButton
    android:id="@+id/state_button"
    android:layout_width="match_parent"
    android:layout_height="44dp"
    android:layout_gravity="center_horizontal"
    android:layout_margin="10dp"
    android:padding="10dp"
    android:text="我是一个按钮"
    android:textColor="@color/colorWhite"
    android:textSize="18sp"
    app:radius="5dp"
    app:normalBackgroundColor="?attr/colorPrimary"
    app:pressedBackgroundColor="?attr/colorPrimaryDark"
    app:unableBackgroundColor="@color/colorButtonUnable"
    />


例子2：空心按钮示例：

    <com.shuai.android.common_lib.library_common.widget.XButton
    android:id="@+id/state_button1"
    android:layout_width="match_parent"
    android:layout_height="44dp"
    android:layout_gravity="center_horizontal"
    android:layout_margin="10dp"
    android:padding="10dp"
    android:text="我是一个按钮"
    android:textColor="?attr/colorPrimary"
    android:textSize="18sp"
    app:radius="5dp"
    app:normalStrokeWidth="1dp"
    app:normalStrokeColor="?attr/colorPrimary"
    app:pressedStrokeWidth="1dp"
    app:pressedStrokeColor="?attr/colorPrimaryDark"
    app:unableBackgroundColor="@color/colorButtonUnable"
    />

 

### 16.新增自定义控件XToast和Xtip，根据情况使用。

   XToast：自定义的Toast（单纯的toast）

   XTip：自定义的dialog（和activity绑定的，无法在应用外显示）

   问：何时用XToast，何时用Xtip？

   答：如果获取不到activity，不是在activity中展示，或者说activity会在弹框消失前finish掉，那么用XToast，否则就用XTip。

         XTip规避掉了各种问题，比如重复点击导致的重复提示的问题。可以根据需求来选择使用。

  

### 17.新增自定义控件XLoadingView

   这是一个loading控件。具备两个属性：

   `<attr name="loading_view_size" format="dimension" />更改loading大小`

   `<attr name="android:color" />更改颜色（默认是白色的）`

### 18.Loading的展现与关闭

   打开loading

   XTipDialog dialog = XTip.loading(context);
   关闭loading

   XTip.dismiss(dialog);

   打开和关闭具有对应关系

 

### 19.为了适配当前流行的全面屏手机（18:9）（如果你的targetSDK<=22）

     请在 AndroidManifest.xml中添加如下配置：

     <meta-data
     android:name="android.max_aspect"
     android:value="2.1" />
 

### 20.如果需要更改TopBar（ToolBar）颜色：

     在主题中覆盖如下属性

     <item name="colorUITopBarBg" >#xxxxxx</item>
  
### 21.如果需要更改StatusBar（状态栏）颜色：

     在主题中覆盖如下属性

     <item name="colorUIStatusBarBg" >#xxxxxx</item>

### 22.设置状态栏字体颜色

     设置深色：StatusBarUtils.setStatusBarLightMode(this);

 

### 23.MD5工具类
 * @param filePath 指定文件路径
 * @param targetMd5 目标md5
   1.MD5Utils.checkFileMatchMD5(String filePath, String targetMd5);//校验文件的MD5是否匹配
 。


 * @param filePath 指定文件路径
   2.MD5Utils.getFileMD5Sum(String filePath) ;//获取文件的MD5值


### 24.关于文件路径。

   项目的文件存放路径请统一规范。

   在StoragePathConfig这个类中定义了文件的统一路径：

   API：

   getBastPath();-->获取基本路径。目录位于：SDCard/MyApp/

   getLogPath();--->获取日志路径。目录位于：SDCard/MyApp/log

   getDetailLogPath();-->获取详细日志路径。目录位于：SDCard/MyApp/log/detail

   getImagePath();-->获取图片存放路径。目录位于：SDCard/MyApp/image

   getDownloadPath();–>获取下载路径。目录位于：SDCard/MyApp/download

   路径需要在Application的onCreate的方法之前做初始化
    /**
     * 设定文件存放路径
     */
    private void initPath() {

        StoragePathConfig.AppBathPath = Environment.getExternalStorageState().equals(Environment
                .MEDIA_MOUNTED) ?
                Environment.getExternalStorageDirectory().toString() + File.separator + "HengYiDai"
                :
                Environment.getDataDirectory().getPath() + File.separator + "HengYiDai";
    }

 关于版本升级---//todo 

