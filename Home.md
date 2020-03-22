## 1 开发准备

### 1.1 导入框架

```kotlin
implementation 'me.tiamosu:fly:1.0.0'

---------------------- 以下是扩展库 ----------------------

//想使用 Glide 请依赖 fly-imageloader-glide 扩展库
implementation 'me.tiamosu:fly-imageloader-glide:1.0.0' 

//想使用 FlyHttp（RxJava2 + Retrofit2 + OkHttp） 请依赖 fly-http 扩展库
implementation 'me.tiamosu:fly-http:1.0.0' 
```

### 1.2 配置 build.gradle

#### 1.2.1 使用 Lambda

* 在 app 的 build.gradle 中进行 Lambda 配置

```kotlin
android {
    compileOptions {
        targetCompatibility JavaVersion.VERSION_1_8
        sourceCompatibility JavaVersion.VERSION_1_8
    }

    //使用 kotlin 时，配置
    kotlinOptions {
        jvmTarget = "1.8"
    }
}
```

### 1.3 配置 AndroidManifest