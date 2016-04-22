October encourage the use of Dependency Inversion through Dependency Injection using Dagger 2.

By default you will need to create 3 Dagger modules, each one per strategic scope defined by October, which are `@Singleton` , `@PerActivity` and `@PerFragment`.

To do that it's recommended to create those files in a package like `~/di/module`.

You can just copy the following codes for each classes and create them in your project packaging.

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

These classes are mandatory and you'll get some insight about them in next steps, for now just keep reading.

Once these modules are created, you will need to annotate your Application class with an October annotation, and initialize the framework in the `onCreate()` method.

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

You have done!, there is no more setup needed. Ideally you should be able now to use October, but let continue and see some few more customization you can do.

<p align="right">
  <a href="https://github.com/kuassivi/October/wiki/">>> Next</a>
</p>