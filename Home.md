### 构建已签名的App Bundle
https://zwc365.com/2020/11/20/androidbundle-build

https://developer.android.com/studio/command-line/bundletool#extract_apks

1、app的build.gradle中禁用优化（可选）：

    android {
       ......
       bundle {
          density {
            enableSplit true
          }
          abi {
            enableSplit true
          }
          language {
            enableSplit true
          }
        }
    }


2、命令行打包：生成aab包

debug 包构建：gradlew bundleDebug
 
release 构建：gradlew bundleRelease

3、
aab生成apks文件

java -jar bundletool-all-1.8.1.jar build-apks --bundle=[AabSourcePath] --output=[ApksTargetPath] --ks=xxx.keystore --ks-pass=pass:xxx --ks-key-alias=xxx --key-pass=pass:xxx

安装apks

java -jar bundletool-all-1.8.1.jar install-apks --apks=[ApksPath]

或者

java -jar bundletool-all-1.8.1.jar install-apks --apks=[ApksPath] --adb=[AdbPath]

获取手机配置的json文件

java -jar bundletool-all-1.8.1.jar get-device-spec --output=D:\dir\device.json --adb=E:\dir\adb.exe

根据手机配置生成相应的apk

java -jar bundletool-all-1.8.1.jar extract-apks --apks=[ApksSourcePath]  --output-dir=D:\dir\Release --device-spec=D:\dir\device.json

或者

java -jar bundletool-all-1.8.1.jar build-apks --bundle=[AabSourcePath] --output=[ApksTargetPath] --mode=universal --ks=dir\xxx.keystore --ks-pass=pass:xxx --ks-key-alias=xxx --key-pass=pass:xxx

安装多个apk

adb install-multiple dir\base-en.apk dir\base-master.apk dir\base-xxhdpi.apk


打包时重命名aab文件

app的build.gradle文件

    defaultConfig {
        ……
        setProperty("archivesBaseName", "$versionName-$versionCode")
    }

### UI

1、toolbar添加阴影
android:elevation="10dp"

2、虚线边框，drawable下创建shape文件

    <shape xmlns:android="http://schemas.android.com/apk/res/android"
        android:shape="rectangle">
        <corners android:radius="8dp"/>
        <stroke android:dashWidth="10px"  dashWidth:线段的长度
            android:dashGap="10px"  dashGap：线段之间的间隔
            android:color="#979797"
            android:width="1dp"/>  width:线段的粗细
    </shape>

3、设置字体

代码中

assets文件夹下新建font文件夹，将字体样式放入该文件夹下
Typeface type = Typeface.createFromAsset(mContext.getAssets(), "font/robotolight.ttf");
view.setTypeface(type);

静态设置

res文件夹下新建font文件夹，将文件夹放到里面
android:fontFamily="@font/robotolight.ttf"

4、代码中设置字体样式

    private SpannableString getComposeString(String itemText) {
        SpannableString spanableInfo = new SpannableString(itemText);
        int end = itemText.length();
        spanableInfo.setSpan(new ForegroundColorSpan(Color.BLACK), 0, end, Spanned.SPAN_EXCLUSIVE_EXCLUSIVE);
        return spanableInfo;
    }
5、主题样式


6、状态栏、toolbar、ActionMode

Action Bar是Android 3.0引入的导航栏功能，然而到5.0的时候，又推出了ToolBar，实际上这两个可以理解为同一个东西，ToolBar是对ActionBar的升级，使用起来也基本是一样的。只是因为ActionBar在实际使用过程中的各种问题，才推出了ToolBar来接替ActionBar。ActionBar通常翻译为操作栏，而到了ToolBar则翻译为工具栏，这里我们统称为工具栏。

在应用清单中，将 <application> 元素设置为使用 appcompat 的其中一个 NoActionBar 主题背景。使用其中一个主题背景可以防止应用使用原生 ActionBar 类提供应用栏。

    <application android:theme="@style/Theme.AppCompat.Light.NoActionBar"/>

    <androidx.appcompat.widget.Toolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        app:navigationIcon="@drawable/ic_arrow_back"
        android:layout_height="wrap_content"
        android:background="@color/color_transparent"
        android:minHeight="?attr/actionBarSize"
        app:title=" "
        app:titleTextAppearance="@style/ActionBar.TitleText"
        app:theme="@style/AppActionBarTheme">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:gravity="center"
            android:textStyle="bold"
            android:textSize="20sp" />
    </androidx.appcompat.widget.Toolbar>


7、有关res资源文件中的注解
(@LayoutRes int resource)-----R.layout.main
(@StringRes int textResId)-----R.string.text
(@DrawableRes int imgResId)-----R.drawable.ic_icon
(@ColorRes int colorResId)-----R.color.color_black
(@xxxRes int xxxResId)-----R.xxx.xxx


8、MenuItem
iconTint：icon的着色，设置可点击和不可点击时的颜色

9、动态设置布局中的drawable

    setCompoundDrawables：调用该方法前必须先给Drawable设置setBounds(x,y,width,height)，否则drawable不显示。
    Drawable myImage = ResourcesCompat.getDrawable(getResources(), R.drawable.ic_icon, null);
    myImage.setBounds(1, 1, 100, 100);
    textView.setCompoundDrawables(null, myImage, null, null);

    setCompoundDrawablesWithIntrinsicBounds：该方法调用前不需要给Drawable设置setBounds
    textView.setCompoundDrawables(null, ResourcesCompat.getDrawable(getResources(), R.drawable.ic_icon, null), null, null);


* 桌面角标
关于某些机型安装app后在桌面的logo右上角会默认显示通知个数，一般情况下这是系统的默认行为，app需要授予通知权限，即允许显示通知。另外，还与通知的样式有关，经过测试，如果是自定义样式的通知不会在app的右上角显示通知个数提示，需要系统默认样式通知，同时需要设置通知的icon， title， content三个属性。另外右上角角标受android版本以及机型的限制。另外，角标不消失的原因是通知是和前台service绑定，作为常驻通知。

### 混淆文件
混淆类：keywords.txt

混淆包名：packagekeywords.txt

### 生命周期

onNewIntent


### 规则

回调命名规则
接口名  StateChangeListener
抽象方法名 onStateChanged
注册回调方法名 setStateChangeListener

### 控件
1、popupwindow

使用方法

        final View popupView = View.inflate(getContext(), R.layout.popup_required_field, null);
        int width = LinearLayout.LayoutParams.WRAP_CONTENT;
        int height = LinearLayout.LayoutParams.WRAP_CONTENT;
        final PopupWindow popupWindow = new PopupWindow(popupView, width, height, true);
        popupWindow.setBackgroundDrawable(new BitmapDrawable());
        popupWindow.setOutsideTouchable(true);
        popupWindow.setTouchInterceptor((v, event) -> {
            if (event.getActionMasked() == MotionEvent.ACTION_DOWN) {
                popupWindow.dismiss();
                return true;
            }
            return false;
        });
        popupWindow.showAsDropDown(anchorView, 0, 0);

问题：Android 5 手机点击popupwindow外面，popupwindow不消失

5.0以下的系统在创建popup的时候会根据你是否通过调用popup的setBackgroundDrawable(Drawable background)方法来判断是否把你的popup放到一个PopupViewContainer里面，如果没有设置mBackground，那么就不会有PopupViewContainer的对象被创建，那么PopupWindow就不能监听到点击触摸事件。
解决方法：

    popupWindow.setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT));
    popupWindow.setOutsideTouchable(true);

2、下拉框Spinner

布局文件

<Spinner
        android:id="@+id/spinner_wifi_type"
        android:layout_width="match_parent"
        android:layout_height="24dp"
        android:layout_marginTop="12dp"
        android:background="@null"
        android:gravity="start"
        android:popupBackground="#fffafafa"
        android:spinnerMode="dropdown"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toBottomOf="@id/et_wifi_pwd" />

代码中

        ArrayAdapter<CharSequence> adapter = ArrayAdapter.createFromResource(getActivity(), R.array.wifi_type, R.layout.item_wifi_type_default);
        adapter.setDropDownViewResource(R.layout.item_wifi_type_drop_down);
        mTypeSp.setAdapter(adapter);
        mTypeSp.setOnItemSelectedListener(new AdapterView.OnItemSelectedListener() {
            @Override
            public void onItemSelected(AdapterView<?> parent, View view, int position, long id) {
                mCurrentWifiTypePos = position;
                if (mPwdEdit != null) {
                    if (position == 2) {
                        mPwdEdit.setText(null);
                        mPwdEdit.setVisibility(View.GONE);
                        mPwdEmptyIndicatorView.setVisibility(View.GONE);
                    } else {
                        mPwdEdit.setVisibility(View.VISIBLE);
                    }
                }
            }

            @Override
            public void onNothingSelected(AdapterView<?> parent) {

            }
        });

3、AlertDialog

默认样式（通过builder来实现）

    AlertDialog.Builder builder = new AlertDialog.Builder(activity);
    builder.setMessage(activity.getString(R.string.connect_wifi_dialog_tips, wifiResult.getSsid()))
        .setPositiveButton(R.string.connect_wifi_dialog_confirm, (dialog, which) -> {
             dialog.dismiss();
        })
        .setNegativeButton(R.string.cancel, null);
    builder.show();

自定义样式（需要通过builder.create创建AlertDialog 来实现）

    //CustomTipsDialogTheme设置背景透明，才能显示出layout中诸如圆角的布局
    androidx.appcompat.app.AlertDialog.Builder builder = new androidx.appcompat.app.AlertDialog.Builder(getActivity(), R.style.CustomTipsDialogTheme);
    View view = View.inflate(getContext(), R.layout.dialog_scan_tips, null);
    builder.setView(view);
    androidx.appcompat.app.AlertDialog alertDialog = builder.create();
    alertDialog.show();
    alertDialog.setCanceledOnTouchOutside(false);
    view.findViewById(R.id.tv_start).setOnClickListener(v -> alertDialog.dismiss());

4、Toast

Toast设置位置在Android11上不起作用，在Android11上：text toast 不允许自定义，调用 setGravity 和 setMargin 方法将不进行任何操作。如果想使用自定义的 toast ，需要调用 setView() 方法，但是setView() 方法被标记弃用。
Toast其他改动：1.禁止后台自定义 Toast 2.text toast 不允许自定义 3.setView() 被弃用  4.新增 Toast.Callback 回调（通知 Toast 显示和隐藏）

### 属性

* ImageView的scaleType
保持原图大小：
matrix：原图从ImageView的左上角开始绘制，不会进行缩放，超出ImageView的部分裁剪掉。
center：原图从ImageView的中心点开始绘制，不会进行缩放，超出ImageView的部分裁剪掉。

填充整个ImageView：
centerCrop：在中心点按比例缩放，填充整个ImageView，超出部分进行裁剪。
fitXY：拉伸图片直到填充整个ImageView，不保持原比例。

其他：
centerInside：当图片大于ImageView，按比例缩小，直到一个方向已经适应；当图片小于ImageView，则直接居中显示，不做其他处理。
fitCenter：按比例进行缩放，直到一个方向已经适应，居中心显示。
fitStart：按比例进行缩放，直到一个方向已经适应，居左上角显示。
fitEnd：按比例进行缩放，直到一个方向已经适应，居右下角显示。

* EditText
控制EditText中输入一行
singleLine属性已过时，官网推荐搭配使用inputType和maxLines两个属性。

* TextView
行间距
android:lineSpacingExtra = "10dp"：表示行间距值
android:lineSpacingMultiplier = "1.2" 设置行间距的倍数
这两个属性可以同时使用，同时使用时会先增加android:lineSpacingMultiplier设置的倍数，再加上android:lineSpacingExtra设置的额外间距
代码中使用setLineSpacing 

字间距
一般会用android:textScaleX可以设置文字间距，但是它是控制字体水平方向的缩放，即水平方向放大。并不是咱们所需要的字间距的放大


* 键盘中回车键的行为：imeOptions

### 框架

1、MMKV

https://github.com/Tencent/MMKV/blob/master/README_CN.md

https://juejin.cn/post/6985530735973105701


### AndroidStudio

- 相关文件夹的作用

build 主要包含一些在编译时自动生成的文件。

gradle 这个目录下包含了gradle wrapper的配置文件，使用gradle wrapper的放肆不需要提前将gradle下载好，而是会自动根据本地的缓存情况决定是否需要联网下载gradle。Android studio默认没有启用gradle wrapper的方式，如果需要打开，可以点击Android studio 导航栏-->file-->Settings-->Build，Execution，Deployment-->Gradle，进行配置更改。

.gitignore 这个文件是用来将指定的目录或文件排除在版本控制之外的。

gradle.properties这个文件是全局的gradle配置文件，在这里配置的属性将会影响到项目中所有的gradle编译脚本。

gradlew和gradlew.bat这两个文件是用来在命令行界面中执行gradle命令的，其中前者是在Linux或Mac系统中使用的，后者是在Windows中使用的。

MyApplication.iml  iml文件是所有intelliJ IDEA项目都会自定生成的一个文件（Android studio是基于IntelliJ IDEA开发的），用于标识这是一个intelliJ IDEA项目。

local.properties 这个文件用于指定本机中的Android SDK路径，通常内容都是自动生成的。

settings.gradle 用于指定项目中所有引入的模块。

- .gitignore文件

https://cloud.tencent.com/developer/article/1037418

https://www.toptal.com/developers/gitignore/api/androidstudio

https://www.cnblogs.com/kevingrace/p/5690241.html

- 导入moudle

1、File->New->Import Moudle，导入moudle后settings.gradle文件中会添加   include ':[moudleName]'

2、moudle中的build.gradle，将首行apply plugin: 'com.android.application' 改为依赖moudle  apply plugin: 'com.android.library'，并删除applicationId

3、要想在主moudle中能够调用到moudle中的代码，需要在主moudle的app层级的build.gradle的依赖中添加implementation project(':[moudleName]')


### 其他

* fragment之间的切换
自定义PagerAdapter继承FragmentStateAdapter，将所有的fragment放在数组或集合中传过去。


* TabLayout点使用

        ViewPager2 viewPager = findViewById(R.id.vp2_container);
        TabLayout mainTab = findViewById(R.id.main_tab);
        ScanQRFragment scanQRFragment = ScanQRFragment.newInstance();
        CreateQRFragment createQRFragment = CreateQRFragment.newInstance();
        Fragment[] fragments = new Fragment[]{scanQRFragment, createQRFragment};
        int[] tabTitleRes = new int[]{R.string.tab_scan, R.string.tab_create};
        MainPagerAdapter mainPagerAdapter = new MainPagerAdapter(this, fragments);
        viewPager.setAdapter(mainPagerAdapter);
        new TabLayoutMediator(mainTab, viewPager, (tab, position) -> tab.setText(tabTitleRes[position])).attach();

        <com.google.android.material.tabs.TabLayout
           android:id="@+id/main_tab"
           android:layout_width="match_parent"
           android:layout_height="56dp"
           android:layout_alignParentBottom="true" 
           android:background="@color/primary" 
           app:tabTextColor="@color/white" 
           app:tabTextAppearance="@style/MyTabTextAppearance"/> 

       <style name="MyTabTextAppearance" parent="TextAppearance.Design.Tab">
          <item name="android:textSize">14sp</item>
          <item name="android:textColor">?android:textColorSecondary</item>
          <item name="textAllCaps">false</item>
      </style>
    
* 点击时的波纹颜色：

     app:tabRippleColor="@color/tab_pressed"

## github

https://blog.csdn.net/yue200403/article/details/106453832