An android application for using old android smartphones as security cameras at home.

Contributing

* Login to http://gerrithub.io/ using your github login
* Create an SSH key if it doesn't exist already.
    ssh-keyget -t rsa (just press enter on next set of questions)
* Import SSH keys into gerrit hub
    Click top right gerrithub icon -> Settings -> SSH Public Keys -> Add Key 
    Paste contents of <home-directory>/.ssh/id_rsa.pub
* Your gerrithub username is found below
    Click top right gerrithub icon -> Settings -> Profile -> Username
* Check that SSH works
    ssh <gerrit-hub-username>@review.gerrithub.io -p 29418
* Git clone the project repository
    git clone ssh://<gerrit-hub-username>@review.gerrithub.io:29418/leegteru/Phone-Sec-Camera
