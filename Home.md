Welcome to the AndroidCommonLib wiki!


1.关于主题颜色设置

      开发者在布局中，无需关注主题颜色的设置。如需要设置某个控件的颜色，有两种方式

      1.在布局中：设置颜色属性：?attr/colorPrimary 

      2.在代码中：设置颜色属性：如：textview.setTextColor(ThemeUtils.getColorPrimary(this));

 

2.关于横屏的问题

     横屏需要分别在activity的清单文件中配置，请加入如下代码：

     android:screenOrientation="portrait"   //禁止横屏

     一般需要加此代码。除非需要横屏操作的activity

 

3.关于条目的style：

    一个长条形条目，请使用统一的style：

    @style/BaseLongItemDefault
 

6.关于Edittext

      请用XEditText ，此控件可以灵活实现清除、密码可见与否的功能。详情见自定义attr的属性

 

7.关于异常

      所有的捕获到的exception，一定要用统一的处理方式
      AppExceptionHandler.doHandle(e, "xxx发生的异常");   或者    AppExceptionHandler.doHandle(e);
      不要用e.printStackTrace();
 

8.关于主题

        在Library中创建了两套基本主题，一套是基本的带appbar的主题（BaseAppTheme），另一套是沉浸式状态栏的主题（BaseAppThemeTranslucentBars）。

        建议所有页面主题采用这两套主题。

        如果有特殊需求，再自行创建，自行创建主题，务必要继承这两套基本主题。

        极个别情况下，可以自行创建与基本主题无关联的主题。

 

9.新的Activity加入Bar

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
 

 

10.关于TextView的颜色和字号

        一般情况下，不需要手动设置TextView的字号、颜色。主题内部已经做了颜色处理。除非有特殊需求需要修改颜色和字号。

        默认：黑色字体、14sp字号。
        如果需要灰色字体，请将TextView设置Style：BaseTextViewStyleSecond

 

11.底部弹框选择器

      采用开源项目PickerView 

      项目地址：https://github.com/Bigkoo/Android-PickerView
 

12.关于dialog，采用新版，

     项目地址：https://github.com/afollestad/material-dialogs


 
20.启动WebView：

   1>启动一个简单的WebView，没有任何协议。

    new WebViewLauncher.Builder(MainActivity.this)

          .setTitle("Title")//注意：一般不需要手动设置Title，在需要时添加

          .setUrl("http://www.baidu.com")

          .build()

          .go();



   2>启动一个具有NA-WEB协议的WebView（重要！！）

      3.1-->在onCreate方法里注册RxBus：

      BusHelper.get().register(this);
      3.2–>在onDestroy方法里取消注册RxBus（防止内存泄漏）：

      BusHelper.get().unregister(this);
      3.3-->启动具有NA-WEB协议的WebView

        new WebViewLauncher.Builder(MainActivity.this)

             .setTitle("Title")//注意：一般不需要手动设置Title，在需要时添加

             .setUrl("http://www.baidu.com")

             .build()

             .goNaWeb(HydBusConstants.NA_WEB_INTERRUPT_URL);

     

     3.4-->订阅WebView的回传消息

      @Subscribe(thread = EventThread.MAIN_THREAD, tags = {@Tag(value = BusConstants.BUS_EVENT_NA_WEB_PARAMS)})

       public void onWebviewDataReceived(String s) {//这里的s就是WebView交互的数据

              WebViewHelper.parseParams(this,s);//必须有这行代码。这里处理了一些公用的协议数据

             //如果有特殊的协议，请在这里写：

             //code...你对协议的处理写在这里。

        }

 

    4>对外提供了一个公用的静态方法：

     WebViewHelper.ExitWebView();//退出WebView，可以在适当的时候调用。

    5>注意：

     WebView默认采用H5内部title标签里的内容作为title，如果需要写死title，请调用方法 .setTitle("Title")；或者通过intent方式传递.putExtra(WebViewConfig.KEY_TITLE, "自定义的Title")

    6.>提供了post请求的方式。

    只需要额外传递以一个postData的参数即可：

    采用build模式直接.setPostData(....);

    或者使用intent直接.putExtra(WebViewConfig.KEY_POST_DATA,"xxxx")。

 

     7>高级功能：

     如果现有的WebView页面功能无法满足你的需求，比如说，你需要自定义TitleBar，需要对WebView内部有一些特殊的处理。本库开放了自定义的方式。

     操作步骤如下：

      -1>创建一个自定义的Fragment，需要继承AgentWebFragment（或者间接父类是AgentWebFragment），并实现Serializable序列化：

           public class TestWebFragment extends AgentWebFragment implements Serializable ......   

           在此Fragment中你可以实现你自己的UI/逻辑等。

      -2>在此Fragment中创建getInstance的静态方法（注意，必须有此方法，且不能改方法名），例如。

 
       public static TestWebFragment getInstance(Bundle bundle) {
           TestWebFragment mBounceWebFragment = new TestWebFragment();
           if (mBounceWebFragment != null)
                mBounceWebFragment.setArguments(bundle);
 
           return mBounceWebFragment;
      }
      -3>启动WebView时候如下操作：

             new WebViewLauncher.Builder(MainActivity.this)

                 .setTitle("Title")//注意：一般不需要手动设置Title，在需要时添加

                 .setUrl("http://www.baidu.com")

                 .build()

                 .goCustom(TestWebFragment.class);//这里传入你的Fragment的class类

   

      -4>如果需要传入此Fragment你自定义的数据（需是一个对象，且实现了序列化），请如下：

           new WebViewLauncher.Builder(MainActivity.this)

               .setTitle("Title")//注意：一般不需要手动设置Title，在需要时添加

               .setUrl("http://www.baidu.com")

               .setExtraData(new TestBean("cs", 1000000009))

               .build()

               .goCustom(TestWebFragment.class);



             或者通过intent传入：

             i.putExtra(WebViewConfig.KEY_EXTRA_DATA,new XXXX());

             取出数据：

             Serializable serializable = WebViewHelper.getWebViewExtraData(this);//然后将serializable强转成为你需要的对象类型即可。

             或者：Serializable serializable = this.getArguments().getSerializable(WebViewConfig.KEY_EXTRA_DATA);

     -5>如果不想重写AgentWebFragment而需要更改WebView的主题，则可以通过setTheme传入一个主题即可。

     -6>如果需要设置TitleBar字体颜色和图标颜色为白色，请通过设置.setBarLightMode(true)即可。


 

23.隐私数据保护处理

对于一些敏感的、隐私数据的存取，请用如下方式：

地址：https://github.com/changshuai7/DataPrivacy

注意：数据大小不可超过250字节，在使用时，请确认数据大小后在使用。否则会报错，请格外注意。


24.新增XButton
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

 
<com.hengchang.common_lib.library_common.widget.XButton
 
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

 
<com.hengchang.common_lib.library_common.widget.XButton
 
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


 

24.新增自定义控件XToast和Xtip，根据情况使用。

   XToast：自定义的Toast（单纯的toast）

   XTip：自定义的dialog（和activity绑定的，无法在应用外显示）

  问：何时用XToast，何时用Xtip？

  答：如果获取不到activity，不是在activity中展示，或者说activity会在弹框消失前finish掉，那么用XToast，否则就用XTip。

         XTip规避掉了各种问题，比如重复点击导致的重复提示的问题。可以根据需求来选择使用。

  

25.新增自定义控件XLoadingView

   这是一个loading控件。具备两个属性：

 <attr name="loading_view_size" format="dimension" />更改loading大小
 <attr name="android:color" />更改颜色（默认是白色的）
26.Loading的展现与关闭

   打开loading

 XTipDialog dialog = XTip.loading(context);
   关闭loading

     XTip.dismiss(dialog);

打开和关闭具有对应关系

 

 27.为了适配当前流行的全面屏手机（18:9）

      请在 AndroidManifest.xml中添加如下配置：

 <meta-data
  android:name="android.max_aspect"
  android:value="2.1" />
 

 28.

如果需要更改TopBar（ToolBar）颜色：

在主题中覆盖如下属性

<item name="colorUITopBarBg" >#xxxxxx</item>
如果需要更改StatusBar（状态栏）颜色：

在主题中覆盖如下属性

<item name="colorUIStatusBarBg" >#xxxxxx</item>
29.设置状态栏字体颜色

设置深色：StatusBarUtils.setStatusBarLightMode(this);

 

30.启动OCR扫描的方法

  

      1>用startactivity的方式启动QRcode

 

 Intent i = new Intent(MainActivity.this,OcrIDCardActivity.class);
         i.putExtra(OcrConstants.OCR_START_FROM,"XXX");//传递这个参数，目的是为了防止多处订阅导致的bug。比如说A启动了OCR、B也启动了OCR、这个标识决定了从哪里启动的。

 startActivity(i);
 

    2>订阅RxBus的消息回传，收到OCR返回的数据。

         订阅字段为：BusConstants.BUS_EVENT_OCR_RESULT

//订阅OCR
@Subscribe(tags = {@Tag(value = BusConstants.BUS_EVENT_OCR_RESULT)})
public void ReceivedOcrResult(HashMap<String,Object> map) {

 Activity ac = (Activity) map.get(OcrConstants.OCR_RESULT_MAP_KEY_ACTIVITY);//获取到OCR的Activity
  OcrBean ocr = (OcrBean) map.get(OcrConstants.OCR_RESULT_MAP_KEY_OCRBEAN);//获取到扫描到的OCR数据
  String from = (String) map.get(OcrConstants.OCR_START_FROM);//获取到订阅消息的来源

  if ("XXX".equals(from)){//如果来源符合，则执行...
 //这里写你的逻辑。。。
  }
}
 注意：
 1.不要忘了在onCreate中初始化BusHelper：BusHelper.get().register(this);
               2.ocrBean中返回的sex是男/女。后台接口需要的是2/1，需要转一下。可以用方法AppLangUtils.transSexToNum()方法来实现转换。

               3.因为OCR扫描引擎是和包名、签名绑定的。所以单独调试插件的时候，OCR会提示失败，请合成到宿主中在进行OCR的相关逻辑调试。

               4.ocrBean对于姓名、地址提供了两个方法：比如姓名，提供了getName()和getModifyName()两个。分别代表：扫描出来的姓名、用户修改以后的姓名。请格外注意！！

               5.由于多处订阅OCR消息，则各处都能收到。为了防止多处订阅导致的bug，加入了来源的参数。只有来源符合的情况下，再处理相关逻辑，这点要格外注意。

               6.再订阅的消息中，OCR这个activity的类也会返回，便于启动loading、网络请求等操作。

     3>同时提供了关闭OCR扫描的方法：

     BusHelper.get().post(BusConstants.BUS_EVENT_CLOSE_OCR, "");

 



31.如果想单独调试插件，请务必更改一下applicationId为：com.hengchang.client。避免OCR出错。



32.添加简易版登录页面

Intent i = new Intent(MainActivity.this, SimpleLoginActivity.class);
startActivity(i);
 

33.关于Applicaiont中配置DEBUG

一般情况下，只要在开发阶段，Application中的AppConfig.ISDEBUG = true;是不变的。AppConfig.ISDEBUG = true的情况下，可以自行选择服务器环境（测试、UAT、生产）。

只有唯一的一种情况：上线发包时，才会将AppConfig.ISDEBUG 改为false。此时，log日志全部关闭，配置全部切换为正式。

33.关于版本升级

恒易贷情况下：

1.请求版本头信息：
HttpHeaders headers = new HttpHeaders();
headers.put(HCNetHelper.KEY_HEADERS, HCNetHelper.getHCCommonHeadersJson(MainActivity.this));
2.请求版本参数信息：
HttpParams params = new HttpParams();
params.put(HCNetHelper.KEY_JSONPARAMS,
        new HCNetHelper()
                .setParams("phoneSysType", "1")//传入参数
 .setParams("versionName", "1.1")//传入参数
 .setParams("userId", AppAccount.getInstance().getUserid())//传入参数
 .setCommonParams(HCNetHelper.getHCCommonParamsMap(MainActivity.this))//传入公参
 .build()
                .getJsonParams());
3.执行版本升级：

final VersionFacade<NetResponseEntity<T>> versionFacade = new DownVersionFacade<NetResponseEntity<T>>();
versionFacade.setRequestUrl(AppServer.getInstance().getMainServerUrl("/hyd/services/hydBusiness/versionUpdate"))
        .setHeaders(headers)
        .setParams(params).setCallback(new AppJsonCallback<NetResponseEntity<T>>(MainActivity.this) {
    @Override
 public void onSuccess(Response<NetResponseEntity<T>> response) {
        super.onSuccess(response);
        T test = response.body().getData();
        if (test.getIsUpgrade().equals("1")) {
            UIData uiData = UIData.create();
            uiData.setContent(test.getGradeDescription());
            uiData.setDownloadUrl(test.getGradeUrl());
            uiData.setTitle(test.getVersionName());
            uiData.setContext(MainActivity.this);
            if (test.getIsCompulsoryUpgrade().equals("0")) {
                versionFacade.setForceRedownload(false);
            } else if (test.getIsCompulsoryUpgrade().equals("1")) {
                versionFacade.setForceRedownload(true);
            }
            try {
                versionFacade.handlerUIData(uiData);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
}).excute(Activity.this);
 
34.MD5工具类
 * @param filePath 指定文件路径
 * @param targetMd5 目标md5
   1.MD5Utils.checkFileMatchMD5(String filePath, String targetMd5);//校验文件的MD5是否匹配。

 

 * @param filePath 指定文件路径
   2.MD5Utils.getFileMD5Sum(String filePath) ;//获取文件的MD5值



35.宿主需要有切换Tab的能力。

 

  宿主开发的同事请

  1>HomeActivity的启动模式定义为SingleTask

 

  2>在manifest中对HomeActivity额外添加一个Intent-Filter：

<intent-filter>
 <action android:name="com.hengchang.client.main" />
 <data android:scheme="hengchang"/>
 <category android:name="android.intent.category.DEFAULT" />
</intent-filter>
 

   3>在HomeActivity中写如下代码：

@Override
protected void onNewIntent(Intent intent) {
    super.onNewIntent(intent);
  Uri uri = intent.getData();
  String value = uri.toString();
  LogUtils.d("TAB_VALUE：" + value);
 
 if (AppSkipUtils.MAIN_TAB_1.equals(value)) {
        //切换到第一个Tab...

  } else if (AppSkipUtils.MAIN_TAB_2.equals(value)) {
        //切换到第二个Tab...

  } else if (AppSkipUtils.MAIN_TAB_3.equals(value)) {
        //切换到第三个Tab...
 }

}
 

其他开发者，如果需要切换到HomeActivity，则执行如下工具类，即可在任意位置跳转到主页的某个Tab页面：

AppSkipUtils.SkipToHydTab1(Context context);//跳转到第一个Tab
AppSkipUtils.SkipToHydTab2(Context context);//跳转到第二个Tab
AppSkipUtils.SkipToHydTab3(Context context);//跳转到第三个Tab
 

36.管理登录的订阅。

将来登录功能将位于宿主中，宿主中需要订阅登录的消息，执行登录。

@Subscribe(thread = EventThread.MAIN_THREAD, tags = {@Tag(value = BusConstants.BUS_EVENT_LOGIN)})
public void onLoginReceived(String s) {
      //执行登录
}
 

37.刻度尺控件

 

             Step 1：Add it in your root build.gradle at the end of repositories:

	allprojects {
		repositories {
			... maven { url 'https://www.jitpack.io' }
		}
	}
            Step 2.：Add the dependency

	dependencies {
	        compile 'com.github.changshuai7:RulerView:1.0'
	}
 

38.关于文件路径。

项目的文件存放路径请统一规范。

在StoragePathConfig这个类中定义了文件的统一路径：

API：

getBastPath();-->获取基本路径。目录位于：SDCard/HengYiDai/

getLogPath();--->获取日志路径。目录位于：SDCard/HengYiDai/log

getDetailLogPath();-->获取详细日志路径。目录位于：SDCard/HengYiDai/log/detail

getImagePath();-->获取图片存放路径。目录位于：SDCard/HengYiDai/image

getDownloadPath();–>获取下载路径。目录位于：SDCard/HengYiDai/download

 

 

39.关于ocr的调用



compile 'com.credithc:lib-ocr-bus:0.5.6-1'



调用方法：
Intent i = new Intent(this, OcrIDCardActivity.class);
        i.putExtra(OcrConstants.OCR_TYPE,1);//type;//实名认证类型1为新技术贷，2为新Q贷，3为超微贷，女神贷,4众易贷,5.智能金服
        i.putExtra(OcrConstants.LOAN_ID,"zsjwhlloadidbbbbbbbbt18500001111");
       startActivityForResult(i,requestCode);

回调方法：

 

protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
       //先判断requestCode是否是自己请求的Ocr所传的Code码

    switch (resultCode) {
          case RESULT_OK:
            //处理Ocr成功的回调
          break;
   }
}

 

40.关于人脸识别的调用

    compile 'com.credithc:lib-livenes-bus:0.5.6-1'
       eg ：    Intent intent = new Intent(this, AuthFacePlusActivity.class);

          intent.putExtra(LivenesConstants.LOAN_ID, "loanId");
          intent.putExtra(LivenesConstants.LOAN_TYPE, "loanType");
          intent.putExtra(LivenesConstants.FACE_TYPE,LivenesConstants.FACE_TYPE_JSD_PROGRESS);
          intent.putExtra(LivenesConstants.LIVING_BUSINESS_TYPE, LivenesConstants.LIVING_BUSINESS_TYPE_NEW);
          startActivity(intent);

