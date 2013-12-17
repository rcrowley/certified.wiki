# Generate your CA

```sh
certified-ca C="US" ST="CA" L="San Francisco" O="Example" CN="Example CA"
```

## Generate a certificate

```sh
certified CN="internal.example.com" +"*.internal.example.com"
```

Generate a certificate with several DNS names

```sh
certified CN="ops.example.com" +"git.ops.example.com" +"jenkins.ops.example.com"
```