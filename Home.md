#### Monday June 8
Finished the work on the RoosterView. The view displays the user's schedule or a message and a button to submit one. After the first week, everything is still in sync with the proposal.

#### Tuesday June 9
Tried to implement swipe options in the table view. Found an API that handles this: SWTableViewCell. After installing with CocoaPods, it didn't work for some reason me and Ben couldn't figure out. Decided to implement a popover menu for each cell.

#### Wednesday June 10
Couldn't get the action buttons in the popover menu to work correctly (they had no information about the cell that was selected). Found a way to implement the swipe options without SWTableViewCell. It works, but it is not so elegant. However, this allowed me to implement the real functionality. Users can now offer their shifts on the market place. The corresponding cell highlights in red and shows up in the AangebodenView. In the Aangeboden View, users can accept shifts (also via swipe options). The next step is to add the information of the accepting user to the 'pending' shift.

#### Thursday June 11
Worked on loading the data from the database into the Table View in a smooth manner. Solution was to retrieve the data and reload the table view in every viewWillAppear(). This seems highly inefficient. I will look into using and EventEmitter that has ViewControllers listen to events in the datamodel. Also, I went back to the actionSheet for options instead of swiping. This is because in the final product, there need to be multiple actions per cell. This is not supported in my implementation of the swipe options.
Today I also did a code review. I already knew my code was horrible, because I only paid attention to functionality. But having fresh eyes look at it reminded me I have to do a bit more clean-up before I continue.

#### Friday June 12
Presented the alpha version during class. Still encountered a few bugs. Mainly with reloading the data. Some data was still saved in the app that was changed in the database. Couldn't do any work today.

#### Monday June 15
Fixed the bugs. Also moved the code that handled the data processing from the view controller to the Rooster class. I thought I would be using an event emitter to signal to the view controller that the data was retrieved, but I ended up just giving a callback function as argument to the function retrieving the data. I also finished implementing the action sheet properly. Up until today all options were visible for all shifts, which made it possible to perform an action that is not relevant for a shift's status. Last but not least the user is now able to log-out.

#### Tueseday June 16
In addition tho the conditional actions in the action sheet, there is now the option the revoke a supplied shift. I've rewritten some function to be more general. But there is a long way to go. I added a Request class that is different from a Shift but they need to go the same operations to prepare the array containing them for the tableView. Will look into enums, but won't spend too much time on this in this week. Next week is refactoring.
The Request class was needed to save request made in the SelectRequestsViewController to the database. In this view the user can select multiple dates from a table on which he/she wants to work an extra shift. These requests get loaded by the GezochtViewController. Eventually users will be able to reply tho requests with suggestions (a shift they own on that particular date).

#### Wednesday June 17
The code review was today, so I made an attempt to clean up a bit. Moved all code to do with the actions sheets to a seperate file. There was a hurdle where the actions associated with the sheet needed to manipulate/reload data that belonged to the view in which they are presented. Fixed this by setting the delegate of the action sheet to the viewcontroller that calls it. Also added comments to most of the code, but not yet all.
Lastly I started implementing the SuggestionViewController in which a user can select one or more shifts to propose in a trade or suggest as a reply to a request.

#### Thursday June 18
Finished implementing the SuggestionViewController. The current user's shifts are diplayed and he/she can select multiple shifts to propose. However, this behaviour is too general for replying to requests. Requests are made per day, so the only shifts that are relevant, are shifts on that day. Added this constraint to my to-do list. Also, the data doesn't refresh properly inside the app after accepting a suggestion. Besides that, all the functions associated with sending and accepting suggestions are done. 
Furthermore I cleaned up the code significantly by re-writing some functions that performed the same operations on different data types to one function that accepts a generic type (conforming to a certain protocol) as a parameter. Also started to make a family tree for the viewcontrollers, because they share a lot of behaviour. Will continue this next week.

#### Friday June 19
Today was the deadline for the Beta-version. During the presentation there were still some bugs that came to light. Didn't do much for functionality today. Moved some code to a helper class.

#### Monday June 22
Started making steps towards making the app more user friendly. Empty table views now hide to show a label with a relevant message (and possibly a button to perform an action) and there is an activity indicator that shows when a view is loading data. Jaap did a stress test and found many corner cases that I'll have to catch.

#### Tuesday June 23
Caught corner cases. Fixed most of them (mostly to do with accepting/approving suggestions), showing appropriate message on an illegal action (UIAlertView). Also added a delete option for fixed shifts. Earlier mentioned issue of keeping the shifts up to date resolved. On loading the personal schedule, a function checks wether the last shift is a fixed number of weeks from now. If not, an extra shift gets generated.
Started a little experiment with delegating tasks from the Rooster class to a viewcontroller. Will see how this works out.

#### Wednesday June 24
Fixed SelectRequestView to show only relevant dates (dates that are not yet requested by the user and are not owned by user). The RoosterDelegate experiment was a flop. But I'll keep it in mind for the future, because the class is now an intricate web of callback functions. Also made steps towards cleaning the code. Unified formatting of similar code blocks. Rewrote the refresh process.

#### Thursday June 25
No big changes. Major clean up: decided to define all the string constants used in the code in structs (eg. ParseClass, Weekday, Action) and added comments. Also improved the interaction of selecting a cell. Will start with REPORT.md tonight.
