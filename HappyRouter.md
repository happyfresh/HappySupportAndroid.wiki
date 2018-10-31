## HappyRouter

HappyRouter born to help android developer for mapping extras / arguments in each activity / fragment. This library similar to Navigation Component but slightly different. In old way to create activity with a certain extras like this
```java
public class MainActivity extends AppCompatActivity {
   
   public static Intent newInstance(Context context, String name) {
      Intent intent = new Intent(context, MainActivity.class);
      intent.putExtra("name", name);
      return intent;
   }

   protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      String name = getIntent().getStringExtra("name");
   }
}
```
If another activity / fragment want to open MainActivity, call `MainActivity.newInstance(context, "Happy");`.
And if we use HappyRouter, `MainActivity` could be like this
```java
@Route
public class MainActivity extends AppCompatActivity {
   
   @Extra(key = "name")
   String name;

   protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      Router.bind(this, getIntent().getExtras(), savedInstanceState);
   }
}
```
And if another activity / fragment want to open MainActivity, call `new MainActivityRouter("Happy").create(context)`.

***

The idea is HappyRouter will create class `MainActivityRouter` and `MainActivity_ExtrasBinding`. `MainActivityRouter` is a gateway to open `MainActivity`, so it will be to help us what data required to pass, and what data optional to pass. And `MainActivity_ExtrasBinding` is a class to help `MainActivity` to bind their extras / argument into their instance.

### How to use
1. Put `@Route` in activity / fragment class. With this annotation, the processor will create `ActivityRouter` / `FragmentRouter`.
2. Put `@Extra(key as String, required as Boolean)` in each field that you need in activity / fragment. And each field that contain `@Extra`, should not in private. With this annotation, the processor will create `Activity_ExtrasBinding` / `Fragment_ExtrasBinding`. `Required` default is true, if you want that field is optional, you can pass `false`

### How to get
```gradle
dependencies {
    implementation "com.github.happyfresh.HappySupportAndroid:happyrouter:$latest_version"
    annotationProcessor "com.github.happyfresh.HappySupportAndroid:happyrouter-processor:$latest_version"
}
```

***

## We support [Parceler](https://github.com/johncarl81/parceler)
For you using [Parceler](https://github.com/johncarl81/parceler), you can create TypeConverter like below
```java
public class PeopleTypeConverter extends TypeConverter<People, Parcelable>() {

    public People getOriginalValue(Parcelable extraValue) {
        return Parcels.unwrap<People>(extraValue)
    }
}
```
After that, each application create you should add TypeConverter into Router like this `Router.addTypeConverter(PeopleTypeConverter.class)`
