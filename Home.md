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


重命名aab文件

app的build.gradle文件
defaultConfig {
        ……
        setProperty("archivesBaseName", "$versionName-$versionCode")
    }

### 