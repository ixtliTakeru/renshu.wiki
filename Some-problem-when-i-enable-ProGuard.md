1.  
Failed to find byte code for android/hardware/fingerprint/FingerprintManager$AuthenticationCallback
(failing is: :app:transformDexWithInstantRunDependenciesApkForDebug)

android studio 3.1 bug
disable instant run

2.
java.lang.RuntimeException: Unable to start activity ComponentInfo{com.emq.emqapp/com.emq.emqapp2.ui.tutorial.EntryActivity2}: java.lang.IllegalArgumentException: Missing either @GET URL or @Url parameter.for method a.b
java.lang.IllegalArgumentException: Missing either @GET URL or @Url parameter.
add @keep to api interface
Ref: https://stackoverflow.com/questions/48191327/retrofit2-missing-either-get-url-or-url-parameter-proguard

3. crashlytic deobfuscate setup 
Ref: https://docs.fabric.io/android/crashlytics/dex-and-proguard.html

4.
internal error: 
NoSuchFieldException: producerIndex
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

ref:https://github.com/ReactiveX/RxJava/issues/3097

