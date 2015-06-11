#### Monday June 8
Finished the work on the RoosterView. The view displays the user's schedule or a message and a button to submit one. After the first week, everything is still in sync with the proposal.

#### Tuesday June 9
Tried to implement swipe options in the table view. Found an API that handles this: SWTableViewCell. After installing with CocoaPods, it didn't work for some reason me and Ben couldn't figure out. Decided to implement a popover menu for each cell.

#### Wednesday June 10
Couldn't get the action buttons in the popover menu to work correctly (they had no information about the cell that was selected). Found a way to implement the swipe options without SWTableViewCell. It works, but it is not so elegant. However, this allowed me to implement the real functionality. Users can now offer their shifts on the market place. The corresponding cell highlights in red and shows up in the AangebodenView. In the Aangeboden View, users can accept shifts (also via swipe options). The next step is to add the information of the accepting user to the 'pending' shift.