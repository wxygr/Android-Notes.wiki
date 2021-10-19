### 构建已签名的App Bundle
https://zwc365.com/2020/11/20/androidbundle-build

1、app的build.gradle中禁用优化：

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