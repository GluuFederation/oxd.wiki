### Packaging OXD Server

steps for deb package:


1- fetch the git branch:

 `git clone -b 3.1.2 https://github.com/GluuFederation/oxd.git oxd-server-3.1.2`

2- inside of the oxd-server-3.1.2 folder run the build command:
 
`cd oxd-server-3.1.2`

 `debuild -us -uc`


That will generate the new deb package. 


