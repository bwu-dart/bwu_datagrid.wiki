There is still a lot of work to do.

## An overview about my plans with BWU Datagrid (2015-05-08)

I started recently to add some automated testing. This should make it easier for me to check if pull requests or package updates break anything.
At least when Polymer 0.8+ becomes available I want to do a bigger rework to make it compatible.

In overall the plan is:
- implement/improve automated testing story using the new test package, and maybe selenium 
- more task automation using grinder
- update to Polymer 0.8+ (hopefully available soon)
- improve response time to make it more appealing for contributors to contribute ;-)
- improve the visual appearance of the online examples (nicer default styles, single page with a menu to choose the example)
- implement the missing examples
    - the biggest part here is the code for loading large datasets using Ajax which isn't fully ported to Dart yet.
    - there are a few other simpler examples which aren't ported yet
- when the whole datagrid code is working properly, refactor to more dartish code (change functions to getters/setters for example)
- check overall code quality and improve where possible
- fix the issues in the GitHub repo
- I added several event providers from plugins to the datagrid itself, but afterwards I think this wasn't such a good idea - so undo
- ensure BWU Datagrid is working properly with other browsers (Firefox, Safari, IE) (This topic has rather low prio currently because I still hope that Polymer upgrades will fix a lot of issues)
- check what features were added to SlickGrid since I started porting it to Dart and add them to BWU Datagrid
- check what bugs were fixed in SlickGrid - " - ...
- attempt to make Version 1.0 
- Improve documentation.
- Improve performance.
- find nice SlickGrid add-ons and port them to Dart
- find SlickGrid forks and check what cool features they added and validate if it makes sense to add them to BWU Datagrid.
