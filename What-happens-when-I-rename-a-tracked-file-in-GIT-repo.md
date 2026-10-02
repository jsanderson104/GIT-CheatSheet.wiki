Well, at first, GIT doesn't understand the concept of renaming a file.
So what it actually does is create a NEW file and copies the contents to it. 
It then deletes the old file BUT once the commit occurs, GIT will realize that it's the same file and keep the history details, etc.