Beauty. It's all about beauty. Well, and maintenance. And cooperation. 
<br/>
<br/>
<img src="https://www.sourcetrail.com/blog/images/story_of_coati/pie_chart.png"/>
<br/>
When working in a multi-person project the reality is that other people will have to use your code. Whether they will be modifying it or using the results, it becomes critical to have code that's easy to navigate. When working in a system like Android that has many elements that are common across functionality (concept of views, XML files, etc) it becomes important to have standards so that another user knows exactly where and what to look for. The above pie chart is real and our goal is to minimize it.
<br/>
<br/>
## XML
### View Naming
<br/>
Each View will have an Id associated with it. Id must meet the following criteria.
<br/>
+ The user should know exactly what view is being referenced when the name is read
<br/>
+ Append the type of view onto the end of the name (for common views, acronyms are allowed)
<br/>
Good:
`''XML
<TextView
    android::id="errorMesssageTv"
    ...
    </TextView
```
<br/>
Bad:
```XML
<TextView
    android::id="bottomMessage"
    ...
    </TextView
```