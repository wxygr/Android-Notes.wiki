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

// debug 包构建
gradlew bundleDebug
 
// release 构建
gradlew bundleRelease

3、

aab生成apks文件
java -jar bundletool-all-1.8.1.jar build-apks --bundle=D:\dir\app-release.aab --output=D:\dir\xxx.apks --ks=xxx.keystore --ks-pass=pass:xxx --ks-key-alias=xxx --key-pass=pass:xxx

安装apks
java -jar bundletool-all-1.8.1.jar install-apks --apks=D:\dir\xxx.apks
或者
java -jar bundletool-all-1.8.1.jar install-apks --apks=D:\dir\xxx.apks --adb=E:\dir\adb.exe

获取手机配置的json文件
java -jar bundletool-all-1.8.1.jar get-device-spec --output=D:\dir\device.json --adb=E:\dir\adb.exe

根据手机配置生成相应的apk
java -jar bundletool-all-1.8.1.jar extract-apks --apks=D:\dir\xxx.apks  --output-dir=D:\dir\Release --device-spec=D:\dir\device.json

java -jar bundletool-all-1.8.1.jar build-apks --bundle=dir\app-release.aab --output=dir\xxx.apks --mode=universal --ks=dir\xxx.keystore --ks-pass=pass:xxx --ks-key-alias=xxx --key-pass=pass:xxx


重命名aab文件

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
    <stroke android:dashWidth="10px"
        android:dashGap="10px"
        android:color="#979797"
        android:width="1dp"/>
</shape>

3、设置字体样式

代码中
assets文件夹下新建font文件夹，将字体样式放入该文件夹下
Typeface type = Typeface.createFromAsset(mContext.getAssets(), "font/robotolight.ttf");
view.setTypeface(type);

静态设置
res文件夹下新建font文件夹，将文件夹放到里面
android:fontFamily="@font/robotolight.ttf"

4、AlertDialog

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

5、主题样式


6、状态栏、toolbar、ActionMode


7、下拉框
<Spinner
        style="@style/SpinnerTheme"
        android:id="@+id/spinner"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="12dp"
        android:gravity="start"
        android:popupBackground="#fffafafa"
        android:spinnerMode="dropdown" />



###混淆文件

###生命周期

onNewIntent


###规则

回调命名规则
接口名  StateChangeListener
抽象方法名 onStateChanged
注册回调方法名 setStateChangeListener

popupwindow
Android5 手机点击popupwindow外面，popupwindow不消失
https://stackoverflow.com/questions/12232724/popupwindow-dismiss-when-clicked-outside