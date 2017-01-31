## Debian, Ubuntu

1. Copy the certificate from <code><em>db</em>/certs/root-ca.crt</code> to <code>/usr/local/share/ca-certificates/<em>company</em>-ca.crt</code>.  (<code><em>db</em></code> is `etc/ssl` by default and <code><em>company</em></code> should be your company's name.)
2. Run `update-ca-certificates`.

## Fedora

1. Copy the certificate from <code><em>db</em>/certs/root-ca.crt</code> to <code>/etc/pki/ca-trust/source/anchors/<em>company</em>-ca.crt</code>.  (<code><em>db</em></code> is `etc/ssl` by default and <code><em>company</em></code> should be your company's name.)
2. Run `update-ca-trust`. This program is part of the "ca-certificates" package

More information: https://fedoraproject.org/wiki/Features/SharedSystemCertificates:Testing#How_to_add_a_systemwide_CA

## Arch

Run <code>trust anchor <em>db</em>/certs/root-ca.crt</code> (as root) to import the CA automatically.

Manual method:

1. Copy the certificate from <code><em>db</em>/certs/root-ca.crt</code> to <code>/etc/ca-certificates/trust-source/anchors/<em>company</em>-ca.crt</code>.
2. Run `update-ca-trust`. This program is part of the "ca-certificates" package
