# Draft roadmap for the backlog functionality.
A planning session should allow multiple stories to be estimated. A session should be started by an organiser, who can start by adding a number of stories to the backlog. This backlog should be allowed to evolve during the session to add, remove and edit stories. During the session, users will vote to estimate each story, and as a consensus is reached, the stories estimate should be added to the story and displayed in the backlog. A completed story should be allowed to be reopened, or modified, as subsequent stories raise new questions.

Currently any user can add, modify or delete stories. In future we could introduce a session organiser, or organisers with control over the backlog throughout the session. 

## Backlog behaviour

As is, stories are displayed in 2 places: the active story and the story backlog. The active stories shows the item currently being estimated, where the backlog shows all items to be estimated in a session.

The active story should be able to be updated, by selecting a story from the backlog. In this case, the active story text should be updated with the new story. The previous story should be saved, including it's estimate and the score each user assigned to the story. The item in the backlog should display the estimate, so at a glance we can see how previous items have been estimated.

### Add story
New stories should be added to the backlog. Currently the only required details is the story title. Users should be able to enter new story name and add to the backlog. New items should be broadcast to all connected users, and stored in the session.

### Delete story
The backlog should allow a user the ability to delete an item, to add a new item and to edit an item.  Deleting an item should broadcast to all connected users that the item has been removed. It should also remove the item from the session.

### Edit story
The same functionality that exists in the active story should be extended to the backlog allowing a user to click the title to edit it. Need to be careful that the active item will also exist in the backlog, and updating either in the backlog or the active story should be reflected in the other.

## Additional backlog considerations
The total story point estimate for all items should be tracked. This allows a group to identify when they are estimating work beyond their teams capacity.