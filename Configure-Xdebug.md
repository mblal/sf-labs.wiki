It's often appropriate to activate the php extension xdebug to debug you application step by step
In this tutorial, I will show you how to configure it, in the context below

**Here is my environment :**

IDE   PhpStorm 2020.2.3
Build #PS-202.7660.42, built on October 16, 2020

Runtime version: 11.0.8+10-b944.34 amd64
Linux 5.4.0-52-generic

PHP : 7.4.12
Apache : 2.4.38
Architecture : PHP apache module.

Docker :
19.03.13
Docker-compose:
1.24.0

**Additionnal information** 
Iam debugging a symfony application (5.1.8)

So, now lets discuss the xdebug architecture for a littre time (we won’t linger for any longer)

![Xdebug architecture.](https://drive.google.com/file/d/1b7Ua1ouTCVNWV7tIPyGRBv2y2dMdgQbm/view)

**For more information about dbgp specification please go here :**

* https://xdebug.org/docs/dbgp
* https://en.wikipedia.org/wiki/DBGp

The idea here is to activate xdebug within the container and continue debugging your code edited by phpStorm editor hold in your host machine.

In the other hand xdebug which is a dbgp client should be able to communicate with dbgp server (create and linked with PHPStorm IDE) hold in your host.

So the question is how to let the client (xdebug) inside the container to connect to the server on the host.

The steps below show you how to roll this configuration.

1- Once apache-php is Ok, install and activate xdebug within your container:

* https://github.com/mblal/sf-labs/blob/master/IT/docker-files/docker-file-web.yaml
* https://github.com/mblal/sf-labs/blob/master/IT/templates/xdebug.ini
 
2- Configure PhpStorm (tell him how to create dbgp server and set ide key)

* https://blog.eleven-labs.com/fr/debug-run-phpunit-tests-using-docker-remote-interpreters-with-phpstorm/

3- Allow xdebug to go out from inside container to the host

to be able to go from inside the container to host machine, in this case to let the dbgp client (xdebug) connect to the dbgp server (created by PHPStorm) we are called to deal with the network, the docker network mode that can satifify this need is “host”

* https://docs.docker.com/network/network-tutorial-host/
* https://docs.docker.com/compose/compose-file/#network_mode

By setting this mode, the 127.0.0.1 within the container is directly bound to 127.0.0.1 (host and container share the same network namespace).

So from inside the container, a query towards 127.0.0.1 on 9000 port goes towards Xdebug server on the host machine.

To test, type 
* **telnet 127.0.0.1 9000 **
from inside the container, and you will see the connection established.

In joy it.