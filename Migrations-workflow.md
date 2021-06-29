##  In order to avoid migrations issues in future, I advise to use this workflow. The main idea is to commit your migrations files _only after getting all approvals in PR and before pushing your branch to the DEVELOP branch_. Let me show this more clearly.

Let's imagine that you start working on your feature branch and first you need to _add (modify/delete)_ a new model.<br/>
After the model successfully _add (modify/delete)_ usually the next step is migration.<br/>
Finally, we have such picture of our git changes:<br/>
<br/>
![migration](https://user-images.githubusercontent.com/73526573/117825915-62e61e80-b278-11eb-9b58-efa9fa23a4a8.JPG)

Usually, the next step is to commit these changes and continue with other development but don't hurry up.
The main idea is to leave migrations files uncommitted until the end of branch development.<br/>

Therefore, in our example, we can stage the model and context file (or separately each one)<br/>
![migration1](https://user-images.githubusercontent.com/73526573/117828426-772b1b00-b27a-11eb-9a3e-2a1f712233d5.JPG)

And commit only them without migration files.<br/>
![migration2](https://user-images.githubusercontent.com/73526573/117829024-06d0c980-b27b-11eb-8fb7-ffe8d8f806bb.JPG)

You can continue on the project and _add (modify/delete)_ other files **but need necessarily to stage them before commit and always leave migration uncommitted**.<br/>
![migration4](https://user-images.githubusercontent.com/73526573/117831463-439dc000-b27d-11eb-848a-53a6e590be60.JPG)

**And commit your migrations files only after getting all approvals in PR and before pushing your branch to the develop branch**.<br/>

What gives this approach to us?<br/>
1. If our model(-s) changes again we don't need to create a new migration besides the previous. We can delete the current migration files, undo changes for Snapshot, and create only one final migration.<br/>
2. Easily add new migrations to DEVELOP branch without conflicts.<br/>
Before pushing the branch with migrations need:<br/>
2.1 get all needed approvals in your PR from teammates (in our case 2 approval)<br/>
2.2 to delete these local uncommitted migrations<br/>
2.3 merge develop into the current branch (there could be new migrations with the last Snapshot)<br/>
2.4 create only one final migration, commit, push the branch and then at the nearest time merge the current branch to DEVELOP branch<br/>

Minuses:<br/>
1. The migration files could be committed accidentally. In this case, need to revert the last commit.<br/>
2. Every member of the team should be on the same page with this approach.<br/>