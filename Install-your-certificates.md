This varies wildly from server to server but all TLS servers will need your certificate chain and private key, which are stored in <code><em>db</em>/certs/<em>name</em>.crt</code>, <code><em>db</em>/certs/ca.crt</code>, and <code><em>db</em>/private/<em>name</em>.key</code>, respectively.  (<code><em>db</em></code> is `etc/ssl` by default and <code><em>name</em></code> is derived from the common name of the certificate.)

Nginx
-----

Place both certificates in the certificate chain [`certified`(1)](http://rcrowley.github.io/certified/certified.1.html) prints in a file.  (The certificate comes first followed by the intermediate CA certificate.)  Give the pathname of that file to Nginx as [`ssl_certificate`](http://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_certificate).

Place the private key [`certified`(1)](http://rcrowley.github.io/certified/certified.1.html) prints in another file.  Give the pathname of that file to Nginx as [`ssl_certificate_key`](http://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_certificate_key).