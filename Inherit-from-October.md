There are four main classes your will inherit from in order to let **October** handle the MVP system.
<br>These classes are:
* [OctoberActivity](https://github.com/kuassivi/October/blob/master/october/src/main/java/com/kuassivi/october/mvp/OctoberActivity.java#L36)
* [OctoberCompatActivity](https://github.com/kuassivi/October/blob/master/october/src/main/java/com/kuassivi/october/mvp/OctoberCompatActivity.java#L39)
* [OctoberFragment](https://github.com/kuassivi/October/blob/master/october/src/main/java/com/kuassivi/october/mvp/OctoberFragment.java#L37)
* [OctoberPresenter](https://github.com/kuassivi/October/blob/master/october/src/main/java/com/kuassivi/october/mvp/OctoberPresenter.java#L19)

To be independent from the framework, you should create your own _Base_ classes that inherit from **October**. If you do so, later you will not have any problem in changing the framework or using another architecture.

> Also it is recommended creating those _Base_ classes, because you can implement or/and override some useful methods you will need later.

Lets see how a `BaseActivity` looks like:

```java
/**
 * This BaseActivity class should be the one for all of your Activity classes.
 * You will need to pass a Presenter Interface as a parameterized argument.
 */
public class BaseActivity<P extends Presentable> extends OctoberActivity<P> {

    @Override
    public void showMessage(@NonNull String msg) {
        // implement your own show message logic
    }

    @Override
    public void showError(@NonNull String msg) {
        // implement your own show error logic
    }

    @Override
    public void showWarning(@NonNull String msg) {
        // implement your own show warning logic
    }

    @Override
    public void showLoading() {
        // implement your own show loading logic
    }

    @Override
    public void hideLoading() {
        // implement your own show loading logic
    }
}
```

This is almost the same code for `BaseCompatActivity` and `BaseFragment`.

Lets see how a `BasePresenter` looks like:

```java
/**
 * This BasePresenter class should be the one for all of your Presenter classes.
 * You will need to pass a View Interface as a parameterized argument.
 */
public class BasePresenter<V extends Viewable> extends OctoberPresenter<V> {
    // initialize here any custom logic
}
```

<p align="right">
  <a href="https://github.com/kuassivi/October/wiki/First-MVP-Activity">>> Next</a>
</p>