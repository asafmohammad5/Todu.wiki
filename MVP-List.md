This Trello clone is an application that allows business, enterprises and/or individuals to keep track of projects or personal responsibilities. Users can either make one for themselves or add other uses (team members) with delegates tasks. There is one "main" user that has full control over creation, deletion and delegation of boards and lists tasks. 

1. ### Hosting on Heroku (11/11/2019)

2. ### New account creation, login, and application info page (How the app works) (11/12/2019, 2 days)
* Users can signup, sign in, and logout
* Users cant access features unless logged in.
* A very simple splash page that explains how the site works (boards, lists, and cards)
 
3. ### Boards (11/14/2019, 1.5 days)
* Once logged in, users can see their boards, create boards and delete boards (only owned boards).  
* Users who are members of a board should be able to see the board. 
* Board Index and show page (Only logged in users can access owned or membered boards)

4. ### Lists (11/16/2019, 1.5 days)
* Once logged in, users can see their lists (rendered by board component), create and delete lists (only owned lists). 
* Users who don't own lists but are members of a list should be able to see the list. 
* List index and show page (On board show page).

5. ### Cards (11/17/2019, 3 days)
* Once logged in, users can see their cards (rendered by list component), create, edit and delete cards (only delete owned cards).
* All members of a list should be able to edit cards in the list (leaving comments, and checking checklists)
* Card index and show page (On list show page).
