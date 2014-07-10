## Debian, Ubuntu and ArchLinux

1. Copy the certificate from <code><em>db</em>/certs/root-ca.crt</code> to <code>/usr/local/share/ca-certificates/<em>company</em>-ca.crt</code>.  (<code><em>db</em></code> is `etc/ssl` by default and <code><em>company</em></code> should be your company's name.)
2. Run `update-ca-certificates`.

## Fedora

1. Copy the certificate from <code><em>db</em>/certs/root-ca.crt</code> to <code>/etc/pki/ca-trust/source/anchors/ca-certificates/<em>company</em>-ca.crt</code>.  (<code><em>db</em></code> is `etc/ssl` by default and <code><em>company</em></code> should be your company's name.)
2. Run `update-ca-trust`. This program is part of the "ca-certificates" package