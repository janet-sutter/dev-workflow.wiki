We are going to be using git flow mechanism within our repository management, for this purpose we have to branches in each project, master and develop.The master branch stores the official release history, and the develop branch serves as an integration branch for features. The workflow is described as follows:
 

## 1. Clone repository
Clone repository to a local folder in your computer and checkout develop branch.
<pre>
$ git clone ssh://user@host/path/to/repo.git
$ git checkout -b develop origin/develop
</pre>
## 2. Work on a story 
Create a new branch for the current story or feature you are working. This branch should be based from develop branch:
<pre>
$ git checkout -b some-feature develop
</pre>
## 3. Merge with development branch
Make sure you merge dev branch before pushing changes and also be aware of resolving any merge conflicts you can encounter. We can use the git-up command line that we previously installed to update your branches all at once.
<pre>
(some-feature) $ git-up
(some-feature) $ git merge dev
</pre>
## 4. Commit your changes
Add meaningful comments to your commits so that is easier to find a certain change back in time. If your are working in a hot fix or bug add also issue tracking number.
<pre>
(some-feature) $ git add <some file>
(some-feature) $ git commit –m “Add meaningful comment in here for the changes you made”
</pre>
## 5. Push your changes
Push your changes to repository with the following command 
<pre>
(some-feature) $ git push origin some-feature
</pre>
## 6. Open a pull request
When you completed a feature or a user story open up a pull request to merge your feature branch with develop once is code reviewed and approved. 


