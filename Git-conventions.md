For every story there is a separate branch, called by convention depending of story type:

 **bug**: bugfix/some-sort-story-description-12345
 **feature**: feature/some-sort-story-description-12345
 **chore**: chore/some-sort-story-description-12345

* Each of them are derived from development branch.
* Every meaningful part of the story(task) should be committed separately with appropriate message, formated by convention:

[#storyID_number] Commit message text

* After finishing work on separate story branch, push changes to remote, and then make pull request from development to that branch (also add someone who should make a review in Reviewers and Assignees).

* When you start to work on a new story, make sure that you first should checkout development branch, than make new one(derived from development)

* After you get the approval from reviewer, merge development with story branch, and then delete story branch both in local and remote repository

