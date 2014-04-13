If your root CA's private key leaks you're out of luck and have to burn the whole PKI to the ground.  If you have bad, but slightly less bad, luck and only your intermediate CA's private key leak you can recover.

First, revoke every certificate issued by the compromised intermediate CA:

```sh
TODO
```

Next, revoke the intermediate CA certificate:

```sh
certified-ca --revoke
```

Finally, regenerate all the certificates previously signed by the intermediate CA:

```sh
TODO
```

----

Next: [Home](../wiki)