Follow these steps to generate an intermediate internal CA for generating certificates without requiring the root CA's password or even the root CA to be online.

## Generate the intermediate CA

```sh
certified --ca CN="Example Intermediate CA"
```

## Generate certificates

```sh
certified --issuer="Example Intermediate CA" CN="example.com"
```

## Install your certificates

Chain your certificate with the intermediate CA certificate.

<div class="highlight highlight-sh"><pre>cat "<em>db</em>/certs/example.com.crt" "<em>db</em>/certs/example-intermediate-ca.crt" &gt;"<em>db</em>/certs/example.com-chain.crt"</pre></div>

(<code><em>db</em></code> is `etc/ssl` by default.)

Now use the certificate chain as you would any other certificate.  The [Install your certificates](https://github.com/rcrowley/certified/wiki/Internal-CA#wiki-install-your-certificates) section of the [Internal CA](https://github.com/rcrowley/certified/wiki/Internal-CA) wiki page may be helpful.