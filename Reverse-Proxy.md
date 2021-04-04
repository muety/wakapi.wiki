These examples show how to run Wakapi behind a reverse, which is the recommended way of exposing your instance to the public. It assumes the Wakapi server listens on `127.0.0.1:3000` and you are using Let's Encrypt for SSL certificates.

## Caddy 2 (recommended)
```
wakapi.example.org {
  encode gzip
  header * Strict-Transport-Security "max-age=2592000; includeSubDomains"
  reverse_proxy http://localhost:3000

  # Optional: HTTP/2 server push for static assets

  @api path_regexp "^/api.*"
  @notapi not path_regexp "^/api.*"

  push @notapi /assets/app.css
  push @notapi /assets/vendor/roboto.css
  push @notapi /assets/vendor/tailwind.dist.css
  push @notapi /assets/vendor/seedrandom.min.js
  push @notapi /assets/vendor/Chart.bundle.min.js
  push @notapi /assets/vendor/roboto-latin.woff2
  push @notapi /assets/images/logo.svg
}
```

## nginx
```nginx
upstream wakapi {
  server localhost:3000;
}

server {
  listen 443 ssl http2;
  server_name wakapi.example.org;

  gzip on;

  ssl_certificate /etc/letsencrypt/live/wakapi.example.org/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/wakapi.example.org/privkey.pem;
  ssl_session_cache builtin:1000 shared:SSL:10m; 
  ssl_session_cache shared:MySSL:10m;
  ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
  ssl_ciphers HIGH:!aNULL:!eNULL:!EXPORT:!CAMELLIA:!DES:!MD5:!PSK:!RC4;
  ssl_prefer_server_ciphers on;

  location / {
    proxy_pass         http://wakapi;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

## Apache 2
```
<VirtualHost *:443>
    ServerName wakapi.example.org
    
    SSLProxyEngine On
    ProxyPass / https://localhost:3000/
    ProxyPassReverse / https://localhost:3000/

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/wakapi.example.org/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/wakapi.example.org/privkey.pem

    # Requires mod_remoteip to be enabled

    RemoteIPHeader X-Forwarded-For
    RemoteIPInternalProxy 127.0.0.1
    SetEnvIf X-Forwarded-Proto "^https$" HTTPS=on
</VirtualHost>
```