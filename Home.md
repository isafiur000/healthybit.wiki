**MAKING READY**

In terminal run following to enable gambas3 repository: \
$ `sudo add-apt-repository ppa:gambas-team/gambas3`
\
OR \
$ `echo deb http://download.opensuse.org/repositories/home:/gambas:/stable//xUbuntu_24.04/ / | sudo tee /etc/apt/sources.list.d/home:gambas:stable.list`
\
$ `curl -fsSL https://download.opensuse.org/repositories/home:gambas:stable//xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_gambas_stable.gpg > /dev/null`
\
\
In terminal run following to update package sources: \
`sudo apt-get update`
\
\
Install gambas3 \
$ `sudo apt install gambas3`
