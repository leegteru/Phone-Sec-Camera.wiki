An android application for using old android smartphones as security cameras at home.

# Contributing

* Login to http://gerrithub.io/ using your github login
* Create an SSH key if it doesn't exist already.

> >     $ ssh-keygen -t rsa
> >     (just press enter on next set of questions)

* Import SSH keys into gerrit hub
> >     Click top right gerrithub icon -> Settings -> SSH Public Keys -> Add Key 
> >     Paste contents of <home-directory>/.ssh/id_rsa.pub
* Your gerrithub username is found below
> >     Click top right gerrithub icon -> Settings -> Profile -> Username
* Check that SSH works
> >     $ ssh <gerrit-hub-username>@review.gerrithub.io -p 29418
* Git clone the project repository
> >     $ git clone ssh://<gerrit-hub-username>@review.gerrithub.io:29418/leegteru/Phone-Sec-Camera
* Create a git branch to work on the task
> >     git checkout -b foo
* Commit some changes to foo and send out for review
> >     <make changes>
> >     $ git commit
> >     $ git push origin HEAD:refs/for/master
* A gerrithub review will be published. Address review comments and send more patches until it is approved.
* Click "Submit" button once the change is approved.