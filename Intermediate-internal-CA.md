Follow these steps to generate an intermediate internal CA for generating certificates without requiring the root CA's password.

## Generate the intermediate CA

```sh
certified --ca CN="Example Intermediate CA"
```

## Generate certificates

```sh
certified --issuer="Example Intermediate CA" CN="example.com"
```

## Install your certificates

```sh
cat "etc/ssl/certs/example.com.crt" "etc/ssl/certs/example-intermediate-ca.crt" >"etc/ssl/certs/example.com.chain.crt"
```

Now use the certificate chain as you would any other certificate.  The [Install your certificates](https://github.com/rcrowley/certified/wiki/Internal-CA#wiki-install-your-certificates) section of the [Internal CA](https://github.com/rcrowley/certified/wiki/Internal-CA) wiki page may be helpful.