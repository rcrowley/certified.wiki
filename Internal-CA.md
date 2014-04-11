Follow these steps to generate and manage an internal CA for your company.

## Generate your CA

```sh
certified-ca C="US" ST="CA" L="San Francisco" O="Example" CN="Example CA"
```

This generates both a root and an intermediate CA.  The intermediate CA doesn't have a password on its private key and is intended to be used to automatically generate and sign further certificates.

The root CA's private key should be stored offline and only recalled in the event the intermediate CA's private key is compromised.  Once you've stored <code><em>db</em>/private/root-ca.key</code> offline, feel free to remove it.

## Trust your CA on all your boxen

* [Linux](Trust-your-CA-on-Linux)
* [OS X](Trust-your-CA-on-OS-X)

## Generate certificates

### Basic certificate

```sh
certified CN="internal.example.com"
```

### Wildcard certificate

```sh
certified CN="internal.example.com" +"*.internal.example.com"
```

### Certificate with several DNS names

```sh
certified CN="ops.example.com" +"git.ops.example.com" +"jenkins.ops.example.com"
```

### Certificate for an IP address

```sh
certified CN="localhost" +"127.0.0.1"
```

## Install your certificates

This varies wildly from server to server but all TLS servers will need your certificate chain and private key, which are stored in <code><em>db</em>/certs/<em>name</em>.crt</code>, <code><em>db</em>/certs/ca.crt</code>, and <code><em>db</em>/private/<em>name</em>.key</code>, respectively.  (<code><em>db</em></code> is `etc/ssl` by default and <code><em>name</em></code> is derived from the common name of the certificate.)

## Revoke and regenerate certificates

**TODO**

## Revoke and regenerate the intermediate CA and all certificates

**TODO**