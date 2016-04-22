**October** encourage the use of Dependency Inversion through Dependency Injection using _Dagger2_.

By default, you will need to create three _Dagger2_ modules, each one per each strategic scope defined by **October**, which are [@Singleton](http://docs.oracle.com/javaee/6/api/javax/ejb/Singleton.html), [@PerActivity](https://github.com/kuassivi/October/blob/master/october-core/src/main/java/com/kuassivi/october/annotation/PerActivity.java) and [@PerFragment](https://github.com/kuassivi/October/blob/master/october-core/src/main/java/com/kuassivi/october/annotation/PerFragment.java).

To do that properly, it's recommended to create those files in a package like `~/di/module`.

For now, you can just copy the following codes of each classes and create them in your project packaging.

```java
@Module
public class ApplicationModule implements OctoberApplicationModule {
    // Provide only Singleton injections
}
```

```java
@Module
public class ActivityModule implements OctoberActivityModule {
    // Provide only Activity injections
}
```

```java
@Module
public class FragmentModule implements OctoberFragmentModule {
    // Provide only Fragment injections
}
```

> These classes are mandatory and you'll get some insight about them in next steps, but for now just keep reading.

Once these modules are created, you will need to annotate your Application class with an **October** annotation, and initialize the framework in the `onCreate()` method.

If you don't have created already an Application class, please create it. After that, your Application class should looks like this one:

```java
@ApplicationComponent(application = ApplicationModule.class,
                      fragment = FragmentModule.class,
                      activity = ActivityModule.class)
public class BaseApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        // Initializing the framework
        October.initialize(this);
    }
}
```

We have finished!, no more configurations needed. 
<br>Ideally you should be able now to work with October, but let continue and see some few more customization you can do.

<p align="right">
  <a href="https://github.com/kuassivi/October/wiki/Inherit-from-October">>> Next</a>
</p>