The **October** framework processes the MVP system through _Contract Interfaces_ and _Annotations_.
Having this in mind, it is proposed to define Interface classes for both _Views_ and _Presenters_, and implement those interfaces in regular classes.

In a nutshell, you must have the following list of classes for each MVP feature:
* **ISampleView**
* **ISamplePresenter**
* **SampleActivity** or **SampleFragment**
* **SamplePresenter**

> The interfaces only must contain those methods that can be accessed from each other.

Lets see how our SampleActivity looks like:

```java
/**
 * October will attach and detach automatically your presenter and view respectively.
 * It is only needed to provide the Presenter interface as a parameterized type.
 *
 * What you are doing here is delegating to your BaseActivity, which wraps OctoberActivity,
 * the processes and attachment of the Presenter provided by the parameterized argument. 
 * And you specify this View to inherits those operations defined in ISampleView.
 */
@ActivityComponent // Automatic Dagger component injection
public class SampleActivity extends BaseActivity<ISamplePresenter> 
    implements ISampleView {

    // October binds Butterknife automatically
    @Bind(R.id.sample_textview) TextView sampleTextView;

    // This is an example on how October let you inject any object 
    // without the need to initialize Dagger components manually.
    @Inject
    Context applicationContext;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Once the setContentView() method is executed, October will delegate a call to
        // your Presenter onCreate() and onViewCreated() methods.
        setContentView(R.layout.activity_sample);
    }

    // This demonstrate that the Presenter was currently attached automatically, and you can
    // call getPresenter() any time to delegate actions on the Presenter.
    @OnClick(R.id.sample_button)
    public void onClick(View view) {
        getPresenter().onSampleButtonClicked(); // Our ISamplePresenter has this operation defined already.
    }
}
```

Now lets see how our SamplePresenter looks like:

```java
/**
 * Presenters respect the Android lifecycle and convention methods.
 * Common lifecycle Activity methods are going to be delegated on the Presenter by October.
 */
@PerActivity // This object will be alive only while it's attached Activity stay alive.
public class SamplePresenter extends BasePresenter<ISampleView> 
    implements ISamplePresenter<ISampleView> {

    // Do not forget to annotate your constructor with @Inject!
    @Inject
    public SamplePresenter() {}

    // Once the View has called its onCreate() method, October will fire this method.
    @Override
    public void onCreate() {
        super.onCreate();

        // Setup or start some specific logic.
    }

    // Once the layout has been attached to the View, October will fire this method.
    @Override
    public void onViewCreated() {
        super.onViewCreated();

        // Start loading some data or other logic.
    }
}
```