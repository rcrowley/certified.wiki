Certificates are revoked by their common name:

```sh
certified --revoke CN="example.com"
```

You'll be instructed to place a new certificate revocation list on the Internet where it can be fetched by clients.

----

Next: [Revoke the intermediate CA certificate](Revoke-the-intermediate-CA-certificate)