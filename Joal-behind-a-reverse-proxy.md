## What is it about
Using this setup we're going to use [Traefik](https://docs.traefik.io/) as a reverse proxy to our app, we'll also see how to enable SSL out of the box with no bloated configuration required, thanks to [Traefik Let's Encrypt interface](https://docs.traefik.io/https/acme/). All that will be running on docker.

I like to use subdomain for my apps and this is what we are going to use in this setup, but you can also route trafic based on path prefix.

## Requirements
Before diving into this setup you need:
- docker
- docker-compose (must be familiar with docker-compose, this is a not a tutorial for it)
- a DNS name (Note that the DNS provider MUST resolves subdomains as well, see below). If you don't have a DNS you can use [DuckDns](https://www.duckdns.org/), it works great and it's **free**
- a internet router that supports *local loopback*

> Your DNS must resolve subdomain, by this sentence i mean that if your domains is `bar.example.com`, the address `foo.bar.example.com` should also resolve to your IP.


## Config
For the rest of this setup i will assume a domain name being `mydomain.duckdns.org`.

/home/myuser/data/traefik/traefik.yaml

```yaml
# log:
#   level: DEBUG

global:
  checknewversion: true

providers:
  docker:
    exposedByDefault: false
  file:
    filename: /etc/traefik/dynamic.yaml

entryPoints:
  web:
    address: :80
  websecure:
    address: :443

certificatesResolvers:
  letsencrypt:
    acme:
      email: "do-not-email@mydomain.duckdns.org"
      storage: /etc/traefik/acme/acme.json
      caServer: "https://acme-v02.api.letsencrypt.org/directory"
      # caServer: "https://acme-staging-v02.api.letsencrypt.org/directory"
      tlsChallenge: {}
      httpChallenge:
        entryPoint: web
```
This configuration is the traefik general config.
Our file defines:
- two entrypoints listening from any ip on port 80 and 443
- two providers (the places where traefik should look for services configs files)
- a certificate resolver (setup the letsencrypt automatic SSL certificate generation), during the test phase it's recommended to use the *acme-staging* (the test provider), as the regular *acme-v02* has query limits and can ban your from using the service if you request too many certificates.
- The log config is disabled but during the setup it may be a good idea to enable debug logs (especially because the first generation of the letsencrypt certificate is pretty slow and you may think that your setup is not working during the certificate generation)


<br>
<br>
/home/myuser/data/traefik/dynamic.yaml

```yaml
http:
  middlewares:
    gzip-compress:
      compress: {}
    redirect-to-https:
      redirectScheme:
        scheme: https
        permanent: true

tls:
  options:
    nowadays-tls:
      minVersion: VersionTLS12
      cipherSuites:
        - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
        - TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305
        - TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305
        - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
        - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
```
This file (referenced in traefik.yaml) is a config provider. It enables us to declare traefik dynamic config. In our case we are going to use it to declare middlewares and generic options:
- a middleware to enable Gzip compression on http(s) responses
- a middleware to force http to be redirected to https
- a tls-option definition that deny the uses of outdated protocols


<br>
By now you should have a traefik folder looking like so (if you are missing the acme folder, create it now):

```
/home/myuser/data/traefik
├── acme/
├── dynamic.yaml
└── traefik.yaml
```


Before proceding with the actual docker-file, you need to prepare your joal config in /home/myuser/data/joal like so:

```
/home/myuser/data/joal/
├── clients/
│   ├── bittorrent-7.10.1_43917.client
│   ├── ...
│   └── vuze-5.7.5.0.client
├── config.json
└── torrents/
    ├── archived/
```

<br>
<br>
/home/myuser/data/docker-compose.yml

```yaml
  traefik:
    image: "traefik:2.1.4"
    container_name: "traefik"
    restart: always
    logging:
      driver: "json-file"
      options:
        max-size: "2m"
        max-file: "3"
    volumes:
      - /home/myuser/data/traefik/traefik.yaml:/etc/traefik/traefik.yaml:ro
      - /home/myuser/data/traefik/dynamic.yaml:/etc/traefik/dynamic.yaml:ro
      - /home/myuser/data/traefik/acme:/etc/traefik/acme:rw
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - "80:80"
      - "443:443"

  joal:
    depends_on:
      - traefik
    container_name: joal
    image: anthonyraymond/joal:2.1.19
    restart: always
    volumes:
      - /home/myuser/data/joal:/data
    command: ["--joal-conf=/data", "--spring.main.web-environment=true", "--server.port=80", "--joal.ui.path.prefix=whatever-string-you-consider-secure", "--joal.ui.secret-token=this-is-my-token"]
    logging:
      options:
        max-size: "2m"
        max-file: "3"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.joal-redir.rule=Host(`joal.mydomain.duckdns.org`)"  
      - "traefik.http.routers.joal-redir.entrypoints=web"  
      - "traefik.http.routers.joal-redir.middlewares=redirect-to-https@file"
      - "traefik.http.services.joal-service.loadbalancer.server.port=80"
      - "traefik.http.routers.joal-router.entrypoints=websecure"
      - "traefik.http.routers.joal-router.rule=Host(`joal.mydomain.duckdns.org`)"
      - "traefik.http.routers.joal-router.middlewares=gzip-compress@file"
      - "traefik.http.routers.joal-router.service=joal-service"
      - "traefik.http.routers.joal-router.tls=true"
      - "traefik.http.routers.joal-router.tls.options=nowadays-tls@file"
      - "traefik.http.routers.joal-router.tls.certresolver=letsencrypt"
      - "traefik.http.routers.joal-router.tls.domains[0].main=joal.mydomain.duckdns.org"
```

This file contains the definition for two services<br>
**traefik** (the reverse proxy) that expose and map two ports to the host 80 and 443 just like our entrypoints<br>
**joal** with a lot of traefik annotation to provide traefik with enought information for routing:
- `traefik.http.routers.joal-redir` annotations intercept all trafic coming from entrypoint named "web" with an host equal to *joal.mydomain.duckdns.org* and pass it to the *redirect-to-https* (which is defined in the file provider). Since the trafic is redirected there is no need to add a service endpoint on this route.
- `traefik.http.services.joal-service` defines the joal service inside the container, here we just need to set the destination port (equal to joal arg `--server.port`)
- `traefik.http.routers.joal-router` intercepts all the trafic coming from the entrypoint named websecure (ensure tls config) and for host *joal.mydomain.duckdns.org*, pass it to through the middleware then send it to the service.
- Since we defined a `tls.certresolver` pointing to the letsencrypt (the named we choosed in */home/myuser/data/traefik/traefik.yaml*) the certificate for this domain will be fetched automatically.


Now just head to */home/myuser/data* folder then issue the command
```
docker-compose up -d
```

If you have enabled the debug log in traefik you can follow the log to get insight of the current certificates states, if no... just wait. It usualy takes few minutes to gets the certificates for your new domains.

You can now access the webui at: https://joal.mydomain.duckdns.org/whatever-string-you-consider-secure/ui/
I strongly suggest that you change the **whatever-string-you-consider-secure** in the docker-compose as well as the secret token !