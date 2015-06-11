#### Monday June 8
Finished the work on the RoosterView. The view displays the user's schedule or a message and a button to submit one. After the first week, everything is still in sync with the proposal.

#### Tuesday June 9
Tried to implement swipe options in the table view. Found an API that handles this: SWTableViewCell. After installing with CocoaPods, it didn't work for some reason me and Ben couldn't figure out. Decided to implement a popover menu for each cell.

#### Wednesday June 10
Couldn't get the action buttons in the popover menu to work correctly (they had no information about the cell that was selected). Found a way to implement the swipe options without SWTableViewCell. It works, but it is not so elegant. However, this allowed me to implement the real functionality. Users can now offer their shifts on the market place. The corresponding cell highlights in red and shows up in the AangebodenView. In the Aangeboden View, users can accept shifts (also via swipe options). The next step is to add the information of the accepting user to the 'pending' shift.

#### Thursday June 11
Worked on loading the data from the database into the Table View in a smooth manner. Solution was to retrieve the data and reload the table view in every viewWillAppear(). This seems highly inefficient. I will look into using and EventEmitter that has ViewControllers listen to events in the datamodel. Also, I went back to the actionSheet for options instead of swiping. This is because in the final product, there need to be multiple actions per cell. This is not supported in my implementation of the swipe options.
Today I also did a code review. I already knew my code was horrible, because I only paid attention to functionality. But having fresh eyes look at it reminded me I have to do a bit more clean-up before I continue.