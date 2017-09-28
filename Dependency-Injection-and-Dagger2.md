## **Dependency Injection**

Any class should not be aware of its dependency creation. Dependency creation should be provided from outside world.

## SharedPreferences With Dagger2

1. @Component
2. @Module
3. @Inject

### Application
public class LRApplication extends Application implements HasActivityInjector{

    @Inject
    DispatchingAndroidInjector<Activity> dispatchingActivityInjector;


    @Override
    public void onCreate() {
        super.onCreate();
        DaggerDAppComponent.builder().application(this).build().inject(this);
    }

    @Override
    public AndroidInjector<Activity> activityInjector() {
        return dispatchingActivityInjector;
    }
}

### Component
@Singleton
@Component(modules = {AndroidInjectionModule.class, DAppModule.class, DLoginModule.class, ProfileActivityModule.class})
public interface DAppComponent {

    @Component.Builder
    interface Builder {
        @BindsInstance
        Builder application(Application application);
        DAppComponent build();
    }

    void inject(LRApplication application);

}

### App Module 
@Module
public class DAppModule {

    @Singleton
    @Provides
    public SharedPreferences providesSharedPreferences(Application application) {
        return PreferenceManager.getDefaultSharedPreferences(application);
    }

    @Singleton
    @Provides
    public SharedPreferenceManager provideSharedPreferenceManager
            (SharedPreferences sharedPreferences) {
        return new SharedPreferenceManager(sharedPreferences);
    }

}

### ActivityModule
@Module(subcomponents = ProfileActivitySubcomponent.class)
public abstract class ProfileActivityModule {
    @Binds
    @IntoMap
    @ActivityKey(ProfileActivity.class)
    abstract AndroidInjector.Factory<? extends Activity>
    bindYourActivityInjectorFactory(ProfileActivitySubcomponent.Builder builder);
}

### ActivitySubComponent
@Subcomponent()
public interface ProfileActivitySubcomponent extends AndroidInjector<ProfileActivity> {

    @Subcomponent.Builder
    public abstract class Builder extends AndroidInjector.Builder<ProfileActivity> {}

}

###  AndroidInjection.inject(this);