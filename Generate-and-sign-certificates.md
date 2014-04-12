Use [`certified`(1)](http://rcrowley.github.io/certified/certified.1.html) to generate and sign certificates that will be verified by your CA.

Basic certificate
-----------------

```sh
certified CN="internal.example.com"
```

Wildcard certificate
--------------------

```sh
certified CN="internal.example.com" +"*.internal.example.com"
```

Certificate with several DNS names
----------------------------------

```sh
certified CN="git.example.com" +"ci.example.com" +"jenkins.example.com"
```

Certificate for an IP address
-----------------------------

```sh
certified CN="localhost" +"127.0.0.1"
```

----

Next: [Install your certificates](Install-your-certificates)