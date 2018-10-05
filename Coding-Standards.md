Beauty. It's all about beauty. Well, and maintenance. And cooperation. 

![](https://www.sourcetrail.com/blog/images/story_of_coati/pie_chart.png)
When working in a multi-person project the reality is that other people will have to use your code. Whether they will be modifying it or using the results, it becomes critical to have code that's easy to navigate. When working in a system like Android that has many elements that are common across functionality (concept of views, XML files, etc) it becomes important to have standards so that another user knows exactly where and what to look for. The above pie chart is real and our goal is to minimize it. It may seem tedious to implement these standards, but when you spend two hours trying to understand someone else's function, you will know why they are important.

# Table of Contents
1. [XML](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#xml)  
    [Views](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#views)  
    [Attribute Ordering](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#attribute-ordering)  
    [Resources](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#resources)  
2. [Java](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#java)  
    [Exceptions](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#exceptions)  
    [Code Blocks](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#code-blocks)  
    [Naming Conventions](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#naming-conventions)  
    [Class Organization](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#class-organization)  
    [Function and Line Length](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#function-and-line-length)  
    [Documentation](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#documentation)
3. [Git](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#git)  
    [Branch Naming](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#branch-naming)  
    [Commit Messages](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#commit-messages)  
    [Pull Requests](https://github.com/ClamminTroops/Pinder/wiki/Coding-Standards#pull-requests)

# XML
## Views
### Closing tags
Use self closing tags.

Good:
```XML
<Button
    ...
    />
```
Bad:
```XML
<Button
    ...
    >
</Button>
```
### Id Names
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
    />
```

## Attribute Ordering
For XML attributes, each should be on their own line. Order them based on the following:
1. id
2. style
3. layout width and layout height
4. other layout attributes, sorted alphabetically
5. remaining attributes, sorted alphabetically

Or if you are lazy, use Crtl/Cmd+Shift+L periodically.

## Resources
### Strings
Strings should be named based on ```<location>_<description>``` where the location is the place where it is used, generally the activity. If it is a generic string, used multiple times throughout the app such as "Done" use "all" for the location. If used specifically 
Good:
```XML
<string name="all_save">Save</string>
<string name="mainActivity_confirmStart">Are you sure you want to launch Pinder?"</string>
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

## Function and Line Length
### Functions
Functions should not be more than 30 lines long. If you go over, it is a good sign you need to extract your code into more functions. 
### Lines
Just because it all _can_ go on one line doesn't mean it _should_. If it looks obnoxiously long, it probably is. Consider a wrap or splitting the code into multiple lines. When splitting parameters or lists, wrap after the comma.
Good:
```Java
public int calculateScore(Context context, SpaceShip ship, int multiplier,
                              int healthRemaining, Player player) { ... }
```
Bad:
```Java
login(this, ((EditText) findViewById(R.id.usernameEt)).getText().toString(), ((EditText) findViewById(R.id.passwordEt)).getText().toString();
```

## Documentation
### Methods
All methods which are not Overrides or event handlers need doc strings. For our project, simple descriptions will suffice. No need for parameter list or return value.
### Other
Use comments for tricky spots or to explain why a solution was used, but you don't need to fill you code with them.

# Git
## Branch Naming
**NOTE: Always run ```git pull``` before you start a new branch**

All branches should be named according to ```feature/<featureDesc>```.

Good:
* adt8/createDatabase
* jpb29/fixMainActivityRecyclerDisplayError

Bad:
* fixes_stuff
* databasedStuff

## Commit Messages
**Always** have a commit message. Make them short and descriptive. Bonus points for imperative voice. If you need more descriptive messages or instructions for reviewing, use the comment of the pull request.

Good:
```Add pictures of pets to PetSelection recycler```

Bad:
```Fixed counting bug```

## Pull Requests
### Naming
Use the name of the branch. If it makes a bad descriptor of your pull request, it was a bad branch name. Sorry bro.

### Philosophy and Length
Each pull request should specifically address one thing. In general, pull requests should never have more than ~100 lines of code. If you go over this, it is a good sign you tried to do too much within one pull request. If you see an error in a section of you are not working in, you may fix it if it is trivial, if it is not, fix it in another pull request.
Descriptions of good PRs:
```Add FAB to add new pets to PetList
Rename variables in MainActivity```
Descriptions of bad PRs:
```Add FAB to add new pets to PetList, renamed variables in MainActivity, and other small fixes
Anything with the word "other"
```
### Pre-submission checklist
Here are some good questions to ask about your code before you submit a PR. You want to minimize the work for the reviewer:
1. Does my code work exactly the way I want it to?
2. Have I tried to break it?
3. Do I have any extraneous log statements or other debugging items?
4. Is my code up to standard?
5. Have I called my parents this week?
6. Have I completed all documentation?

### The Dependant Pull Request Problem
You may ask "What if I want to to work on multiple features that are dependant on each other?" Yeah... that's tough. In an ideal world, someone will review your PR immediately and give you feedback so you can get your code to master and branch from there. Unfortunately that's not reality so two things to note:
1. Try not to work on features that are dependant on each other sequentially. This will allow for someone to get to your pull request before you need to work on that code with another feature.
2. This will not be possible all of the time. In such case, _branch off of your brach_ and continue working. In your PR description mention the PR that needs to be completed before this one. **NOTE:** By doing this, you are risking having to rework multiple PRs based on feedback given on an earlier one.

### Reviewing 
Take code reviews seriously! Make sure each PR passes the following checklist.
1. You can download it and run it as expected with the new feature/fix. **Don't assume it works**
2. You can read the code and least have a basic understanding of how it works. This doubly makes sure the code is readable and gets you at least slightly familiar should you ever need to work with it.
3. Code is up to standards.
