## Debian and Ubuntu

1. Copy the certificate from <code><em>db</em>/certs/ca.crt</code> to <code><em>/usr/local/share/ca-certificates/<em>company</em>-ca.crt</code>.  (<code><em>db</em></code> is `etc/ssl` by default and <code><em>company</em></code> should be your company's name.)
2. Run `update-ca-certificates`.