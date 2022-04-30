* Formula fields, the powerful tool that gives you control of how your data is displayed.
 Formula fields can be added to 
 - Page Layout 
 - Reports and 
 - List views for instant access.

You can create custom formula fields on any standard or custom object/
Formulas are case sensitive. Pay attention to capitalization of field and object names.

Find Distinct Objects Using the Power of One
to count the number of unique objects in a report 

You can use the Power of One on any object
\Adding hyperlinks to page layouts helps your users access important information quickly from the detail pages

**Roll-Up Summary Fields** : Count, Sum, MIn, Max
While formula fields calculate values using fields within a single record, roll-up summary fields calculate values from a set of related records, such as those in a related list. You can create roll-up summary fields that automatically display a value on a master record based on the values of records in a detail record. These detail records must be directly related to the master through a master-detail relationship.

example, you might want:
A custom account field that calculates the total of all related pending opportunities.
A custom order field that sums the unit prices of products that contain a description you specify.

roll-up summary fields are based on master-detail relationships
When the validation rule returns a value of "True", this confirms that the data entered by the user contains an invalid value.master record controls specific behaviors of the detail and subdetail record.

-Number, currency, and percent fields are available when you select SUM as the roll-up type.
-Number, currency, percent, date, and date/time fields are available when you select MIN or MAX as the roll-up type.

A validation rule can contain a formula or expression that evaluates the data in one or more fields and returns a value of “True” or “False.”
When the validation rule returns a value of "True", this confirms that the data entered by the user contains an invalid value.

Salesforce supports several different types of objects. There are standard objects, custom objects, external objects, platform events, and BigObjects
Identity, system, and name fields are standard on every object in Salesforce. 

Object relationships are a special field type that connects two objects together
There are two main types of object relationships: lookup and master-detail.


A lookup relationship essentially links two objects together so that you can “look up” one object from the related items on another object.
Lookup relationships can be one-to-one or one-to-many. The Account to Contact relationship is one-to-many 

Master-Detail Relationships
The master object controls certain behaviors of the detail object, like who can view the detail’s data.

Typically, you use lookup relationships when objects are only related in some cases. Sometimes a contact is associated with a specific account, but sometimes it’s just a contact. Objects in lookup relationships usually work as stand-alone objects and have their own tabs in the user interface.

In a master-detail relationship, the detail object doesn’t work as a stand-alone. It’s highly dependent on the master. In fact, if a record on the master object is deleted, all its related detail records are deleted as well. When you’re creating master-detail relationships, you always create the relationship field on the detail object.

Hierarchical relationships are a special type of lookup relationship. The main difference between the two is that hierarchical relationships are only available on the User object. You can use them for things like creating management chains between users.

**Schema Builder** is a tool that lets you visualize and edit your data model
It’s useful for designing and understanding complex data models

Schema Builder is a handy tool for introducing your Salesforce customizations to a co-worker or explaining the way data flows throughout your system.
Schema Builder 
 - Create a schema for a given object model.
 - Add a custom object to your schema.
 - Add a custom field to your schema

Developing without code is known as declarative development. With declarative development, you use forms and drag-and-drop tools to perform powerful customization tasks. The platform also offers programmatic development, which uses things like Lightning components

Setup is your one-stop-shop for customizing, configuring, and supporting your org.

metadata forms the structure of your org. Whether you’re defining fields, business processes, or something more complex, metadata holds your configuration. The platform then renders your app’s metadata in the user interface along with its associated data.

Schema Builder so you can see your entity relationship model in action.
Schema Builder provides both coders and non-coders with an easy way to visualize and configure an app’s data mode

There are three core programmatic technologies to learn about as a Salesforce developer.

Lightning Component Framework: A UI development framework similar to AngularJS or React.
= for desktop and mobile. 
 Using prebuilt and custom Lightning components, you can quickly develop sleek and consistent UIs for your apps.
Lightning components using two programming models: the Lightning Web Components model and the original Aura Components model.
Lightning web components are custom HTML elements built using HTML and modern JavaScript. Lightning web components and Aura components can coexist and interoperate on a page/

Lightning components use JavaScript on the client-side and Apex on the server-side. Visualforce pages can also use server-side Apex controllers.


Apex: Salesforce’s proprietary programming language with Java-like syntax.
- to add business logic.



Visualforce: A markup language that lets you create custom Salesforce pages with code that looks a lot like HTML, and optionally can use a powerful combination of Apex and JavaScript.
Visualforce lets you create and customize pages in Salesforce as well as integrate with other standard web technologies, including HTML, CSS, and JavaScript.
Visualforce is a web development framework for building sophisticated user interfaces for mobile and desktop apps
These interfaces are hosted on the Lightning Platform


With Lightning components, you’re developing components that can be pieced together to create pages. With Visualforce, you’re developing entire pages at once. While Lightning components are newer and better for things like mobile development, there are several situations where it can make more sense to use Visualforce.
Lightning Components is a framework for developing mobile and desktop apps

Heroku is a web development platform that lets you quickly build, deploy, and scale web apps.
You can’t develop Lightning web components in the Developer Console.
The Developer Console doesn’t have version control or conflict resolution



**Log Inspector**.
Stack Tree—Displays log entries within the hierarchy of their objects and their execution using a top-down tree view. For instance, if one class calls a second class, the second class is shown as the child of the first.
Execution Stack—Displays a bottom-up view of the selected item. It displays the log entry, followed by the operation that called it.
Execution Log—Displays every action that occurred during the execution of your code.
Source—Displays the contents of the source file, indicating the line of code being run when the selected log entry was generated.
Source List—Displays the context of the code being executed when the event was logged. For example, if you select the log entry generated when the faulty email address value was entered, the Source List shows execute_anonymous_apex.
Variables—Displays the variables and their assigned values that were in scope when the code that generated the selected log entry was run.
Execution Overview—Displays statistics for the code being executed, including the execution time and heap size.

Log Levels 
NONE
ERROR
WARN
INFO
DEBUG
FINE
FINER
FINEST

Logging levels are cumulative. For instance, if the log level is INFO for an event, log information at the ERROR and WARN levels is also included
\\You can set up to five checkpoints in your Apex code. Checkpoints aren’t available for Visualforce markup.

SOSL use a word match to match fields, while SOQL needs the exact phrase.