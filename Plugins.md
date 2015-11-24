Plugins enable to to extend, replace or introduce new functionality to exist component or system in away that the original component (system) is not aware of the extension.

In Saturn72.Web plugins are allowed to:
- Replace functionality by implementing common interface and replace it. For instance: new implementation of `ILogger`
- Extend exist functionality by listening to system events and start new workflow. For instance: send Thank you email to customer after order was placed
- Adding new functionality to the system. For instance: Add REST service to your web site

This section will go over the main aspects of creating new plugin in Saturn72.Web

* [Understand Plugins Flow](Understand Plugins Flow)
* [Develop your first plugin](Develop your first plugin)