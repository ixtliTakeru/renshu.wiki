1. Failed to find byte code for android/hardware/fingerprint/FingerprintManager$AuthenticationCallback
(failing is: :app:transformDexWithInstantRunDependenciesApkForDebug)   
**Ans: this is a bug from android studio 3.1. disable instant run**

2. java.lang.RuntimeException: Unable to start activity ComponentInfo{com.xxx.Activity}:    
java.lang.IllegalArgumentException: Missing either @GET URL or @Url parameter.for method a.b   
java.lang.IllegalArgumentException: Missing either @GET URL or @Url parameter.   
**Ans: add @keep to all api** [(Reference)](https://stackoverflow.com/questions/48191327/retrofit2-missing-either-get-url-or-url-parameter-proguard)

3. Crashlytic deobfuscate setup   
**Ans: add below code to proguard-rules** [(Reference)](https://docs.fabric.io/android/crashlytics/dex-and-proguard.html)
``` shell
-keepattributes *Annotation*
-keepattributes SourceFile,LineNumberTable
-keep class com.crashlytics.** {*;}
-dontwarn com.crashlytics.**
```  


4. RxJava internal error: NoSuchFieldException: producerIndex   
**Ans: add below code to proguard-rules** [(Reference)](ref:https://github.com/ReactiveX/RxJava/issues/3097)
``` shell
-keepclassmembers class rx.internal.util.unsafe.*ArrayQueue*Field* {
    long producerIndex;
    long consumerIndex;
}
-keepclassmembers class rx.internal.util.unsafe.BaseLinkedQueueProducerNodeRef {
    rx.internal.util.atomic.LinkedQueueNode producerNode;
}
-keepclassmembers class rx.internal.util.unsafe.BaseLinkedQueueConsumerNodeRef {
    rx.internal.util.atomic.LinkedQueueNode consumerNode;
}
-dontwarn sun.misc.Unsafe
``` 

5. Api response error   
**Ans: keep data model avoid NPE (for json mapping of api usage)**
