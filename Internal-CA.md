Follow these steps to generate and manage an internal CA for your company.

## Generate your CA

```sh
certified-ca C="US" ST="CA" L="San Francisco" O="Example" CN="Example CA"
```

## Trust your CA on all your boxen

* [Linux](Trust-Linux)
* [OS X](Trust-OSX)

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