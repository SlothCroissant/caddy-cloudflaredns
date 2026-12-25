[![Latest Release][version-image]][version-url]
[![caddy on DockerHub][dockerhub-image]][dockerhub-url]
[![Docker Build][gh-actions-image]][gh-actions-url]

# caddy-cloudflaredns

Please see the official [Caddy Docker Image](https://hub.docker.com/_/caddy) for deployment instructions.

Builds are available at the following Docker repositories:

* Docker Hub: [docker.io/slothcroissant/caddy-cloudflaredns](https://hub.docker.com/r/slothcroissant/caddy-cloudflaredns)
* GitHub Container Registry: [ghcr.io/slothcroissant/caddy-cloudflaredns](https://ghcr.io/slothcroissant/caddy-cloudflaredns)
* Quay Container Registry: [quay.io/slothcroissant/caddy-cloudflaredns](https://quay.io/repository/slothcroissant/caddy-cloudflaredns)

## Differences from the official Caddy image

This image is based on the official `caddy` image, with these differences:

| Difference | Why |
| --- | --- |
| Caddy is rebuilt with the [Cloudflare DNS module](https://github.com/caddy-dns/cloudflare) | Adds support for the ACME DNS challenge through Cloudflare. This is the purpose of this image. |
| Alpine packages are upgraded during the build (`apk upgrade`) | The official image is not always rebuilt when Alpine releases security fixes (for example, for BusyBox and OpenSSL). Package versions here can be newer than in the official image. |
| The image is rebuilt weekly, as well as for each new Caddy version | Picks up Go and Alpine security fixes between Caddy releases. |

What this means for you:

* **Tags are updated in place.** `latest` and the current Caddy version tag (for example, `2.11.9`) can point to a new build each week. The Caddy version stays the same, but Go, Alpine packages, and the Cloudflare module can change. Pull the image again to get the fixes, or pin a digest if you need a build that never changes. Tags for older Caddy versions are not rebuilt.
* **This is not a "hardened" image.** It has the same defaults as the official image, including the shell and package manager.
* **Some scanner findings can remain.** Each published build is scanned with [Trivy](https://trivy.dev) for HIGH and CRITICAL vulnerabilities so that the maintainer can review them. Findings do not block publishing, because fixes for Caddy's own Go dependencies usually have to come from a new Caddy release.

## Usage

Few things to note: 

1. You should add CLOUDFLARE_EMAIL and CLOUDFLARE_API_TOKEN as environment variables to your `docker run` command. Example:

      ```
      docker run -it --name caddy \
        -p 80:80 \
        -p 443:443 \
        -v caddy_data:/data \
        -v caddy_config:/config \
        -v $PWD/Caddyfile:/etc/caddy/Caddyfile \
        -e CLOUDFLARE_EMAIL=me@example.com \
        -e CLOUDFLARE_API_TOKEN=12345 \
        -e ACME_AGREE=true \
        slothcroissant/caddy-cloudflaredns:latest
      ```
      
      You can obtain your [Cloudflare API token](https://support.cloudflare.com/hc/en-us/articles/200167836-Managing-API-Tokens-and-Keys) via the Cloudflare Portal. To create a API token with minimal scope, the following steps are needed:

   1. Log into your dashboard, go to account settings, create API token
   2. grant the following permissions:

      * Zone / Zone / Read
      * Zone / DNS / Edit
      
2. You should add the following to your Caddyfile as the [tls directive](https://caddyserver.com/docs/caddyfile/directives/tls#tls). 

   ```
   tls {$CLOUDFLARE_EMAIL} { 
     dns cloudflare {$CLOUDFLARE_API_TOKEN}
   }
   ```

3. This image now supports tagging! [See available tags here](https://hub.docker.com/r/slothcroissant/caddy-cloudflaredns/tags). To select a specific version of `caddy`, set your [Docker image tag](https://docs.docker.com/engine/reference/run/#imagetag) to the caddy version you'd like to use. 

   Example: `slothcroissant/caddy-cloudflaredns:2.4.3`

[version-image]: https://img.shields.io/github/v/release/SlothCroissant/caddy-cloudflaredns?style=for-the-badge
[version-url]: https://github.com/SlothCroissant/caddy-cloudflaredns/releases

[gh-actions-image]: https://img.shields.io/github/actions/workflow/status/SlothCroissant/caddy-cloudflaredns/main.yml?style=for-the-badge
[gh-actions-url]: https://github.com/SlothCroissant/caddy-cloudflaredns/actions

[dockerhub-image]: https://img.shields.io/docker/pulls/slothcroissant/caddy-cloudflaredns?label=DockerHub%20Pulls&style=for-the-badge
[dockerhub-url]: https://hub.docker.com/r/slothcroissant/caddy-cloudflaredns
