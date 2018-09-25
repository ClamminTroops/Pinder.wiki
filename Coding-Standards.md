Beauty. It's all about beauty. Well, and maintenance. And cooperation. 

![](https://www.sourcetrail.com/blog/images/story_of_coati/pie_chart.png)
When working in a multi-person project the reality is that other people will have to use your code. Whether they will be modifying it or using the results, it becomes critical to have code that's easy to navigate. When working in a system like Android that has many elements that are common across functionality (concept of views, XML files, etc) it becomes important to have standards so that another user knows exactly where and what to look for. The above pie chart is real and our goal is to minimize it. It may seem tedious to implement these standards, but when you spend two hours trying to understand someone else's function, you will know why they are important.

# XML
## View Naming

Each View will have an Id associated with it. Id must meet the following criteria.

+ The user should know exactly what view is being referenced when the name is read
+ Append the type of view onto the end of the name (for common views, acronyms or abbreviations are allowed, but let's try and use the same acronyms/abbreviations)

Good:
```XML
<TextView
    android::id="errorMesssageTv"
    ...
    </TextView>
```

Bad:
```XML
<TextView
    android::id="bottomMessage"
    ...
    </TextView>
```

## Attribute Ordering
For XML attributes, each should be on their own line. Order them based on the following:
* id
* style
* layout width and layout height
* other layout attributes, sorted alphabetically
* remaining attributes, sorted alphabetically

Or if you are lazy, use Crtl/Cmd+Shift+L periodically.

## Resources
### Strings
Strings should be named based on ```<location>_<description>``` where the location is the place where it is used, generally the activity. If it is a generic string, used multiple times throughout the app such as "Done" use "all" for the location. If used specifically 
Good:
```XML
<string name="all_save">Save</string>
<resource name="mainActivity_confirmStart">Are you sure you want to launch Pinder?"</string>
```
Bad:
```XML
<string name="areYouSurePopUpText">Are you sure you want to launch Pinder?"</string>
```

Strings should be organized alphabetically with a newline between locations.

### Other resources
Should you be working with other resources, reference [this](https://jeroenmols.com/blog/2016/03/07/resourcenaming/) document for styling.

# Java
## Exceptions
You should check for exceptions anywhere they might occur, even if the _shouldn't_ occur. The most common places for these are accessing data structures that could have null references and with I/O. The goal is to make it impossible for our program to crash.

### Handling Exceptions
**Never** just ignore exceptions. At a bare minimum log the error message. An equally grievous sin is catching generic exceptions. We want to catch and handle the exceptions we anticipate, but if another occurs, we want to it throw. I know I said our goal was to get our program not to crash, which is true, but we need to be able to find unknown issues.
Good:
```Java
try {
    // Some I/O code
}
catch ( IOException e ) {
  stream.close();
  log.e( e );
}
```
Extra Bad:
```Java
try {
    // Some I/O code
}
catch ( Exception e ) { }
```

## Code blocks
Use standard bracing. E.g. the opening brace of a block on the same line as the statement that opens it.

Good:
```Java
for (int i = 0; i < 10; i++) {
    ...
}
```
Bad:
```Java
for (int i = 0; i < 10; i++) 
{
    ...
}
```

## Naming conventions
When using acronyms, treat the whole thing as one word for camel casing guidelines.
Good:
```Java
class XmlHandler {
    ...
}
```
Bad:
```Java
class XMLHandler {
    ...
}
```
### Classes
All classes should be UpperCamelCased with ```<name><type>```. Again, make the names descriptive.

Good:

* TakeQuizActivity
* ConfirmChoiceFragment
* DatabaseInterface

Extra Bad:
* helperClass

### Functions
Functions should be lowerCamelCased. Event handlers are named as ```on<exact view id><event>```.
Good:
```Java
public void onStartGameBtnPressed(...) { ... }
public void onModeSelectSpinnerSelectionChanged(...) { ... }
```
Bad:
```Java
public void startGame(...) { ... }
public void newSelection(...) { ... }
```

### Variables
Variables should be lowerCamelCased. If variable is an instance of a view, it should share a name with that view Id unless it will be absolutely obvious which view it refers to.

Good:
```Java
EditText usernameEt = findViewById(R.id.usernameEt);
```
Acceptable:
```
EditText et = findViewById(R.id.usernameEt);
et.getText().toString();
// et is never used again
```
Bad:
```Java
EditText username = findViewById(R.id.usernameEt)
```

## Class Organization

Classes should be organized based on the following, with each section ordered alphabetically.
1. Constants
2. Fields
3. Constructors
4. Override methods and callbacks (public or private)
5. Public methods
6. Private methods
7. Inner classes or interfaces
```Java
public class MainActivity extends Activity {

    private static final String TAG = MainActivity.class.getSimpleName();

    private String mTitle;
    private TextView mTextViewTitle;

    @Override
    public void onCreate() {
        ...
    }

    public void setTitle(String title) {
    	mTitle = title;
    }

    private void setUpView() {
        ...
    }

    static class AnInnerClass {

    }

}
```
If your class is extending an Android component such as an Activity or a Fragment, it is a good practice to order the override methods so that they match the component's lifecycle. For example, if you have an Activity that implements onCreate(), onDestroy(), onPause() and onResume(), then the correct order is:
```Java
public class MainActivity extends Activity {

    //Order matches Activity lifecycle
    @Override
    public void onCreate() {}

    @Override
    public void onResume() {}

    @Override
    public void onPause() {}

    @Override
    public void onDestroy() {}

}
```