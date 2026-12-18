# ansible-role-reverse-proxy

Renders a Caddyfile on the `proxy` LXC that terminates Let's Encrypt TLS
for selected services and reverse-proxies to them over HTTPS on the
internal VLAN. Cert issuance uses ACME DNS-01 against deSEC.

## What it does

Templates `/etc/docker/compose/proxy/Caddyfile` from aggregated
`reverse_proxy_routes` declarations in each backend host's
`host_vars`. Then notifies the `reconcile docker compose` handler from
the `docker` role to bring the proxy container in line.

## Required inventory

- A `[reverse_proxy]` group with the proxy LXC.
- A `[reverse_proxy_clients]` group containing each backend host that
  exposes a route.
- `docker_apps` on the proxy host with the `proxy` entry, whose `env`
  dict includes `ACME_EMAIL` and `DESEC_TOKEN`.

## Per-route host_vars shape

Each backend host declares one or more routes:

```yaml
reverse_proxy_routes:
  - fqdn: "service.lab.example.com"
    backend_url: "https://service.home.arpa"
    backend_host_override: "service.home.arpa"  # optional
```

- `fqdn`: the public name Caddy will issue a cert for.
- `backend_url`: HTTPS URL of the backend (we never speak plain HTTP on
  the LAN).
- `backend_host_override`: optional. Sent as the `Host:` header to the
  backend. Useful when the backend's own routing only recognises its
  `.home.arpa` name.

Caddy talks to the backend with `tls_insecure_skip_verify`: the wire is
encrypted but identity trust is derived from the trusted VLAN, not the
backend's self-signed cert.

### Optional per-route keys

```yaml
reverse_proxy_routes:
  - fqdn: "game.example.com"
    backend_url: "http://game.home.arpa"
    backend_tls: false                 # plain http to the backend
    tls: internal                      # Caddy's own CA instead of ACME
    desec_token: "{{ lookup(...) }}"   # another deSEC zone than the default
    stream_close_delay: "30m"          # keep WebSockets open across a reload
    response_headers:
      Strict-Transport-Security: "max-age=31536000"
    rate_limits:                       # needs the caddy-ratelimit plugin
      - zone: "game_all"
        events: 600
        window: "1m"
      - zone: "game_ws"
        path: "/ws"
        events: 30
        window: "1m"
```

- `backend_tls`: default `true`. `false` for a backend that only speaks
  plain HTTP, such as a game server that publishes one port.
- `tls`: default `desec` (Let's Encrypt over DNS-01). `internal` issues the
  certificate from Caddy's local CA, for a name that is not in public DNS yet.
- `desec_token`: the deSEC token for this route's zone. Default
  `reverse_proxy_desec_token`. A token is limited to one zone, so a name
  outside that zone needs its own.
- `stream_close_delay`: by default Caddy closes every proxied WebSocket
  when its config is reloaded, which happens on every change of any route.
  With a delay the old connections stay open that long.
- `response_headers`: headers Caddy sets on every response of the route.
- `rate_limits`: request limits per client IP (`{remote_host}`), one zone
  each, optionally only for one `path`. A client over the limit gets 429.
  They need Caddy built with `github.com/mholt/caddy-ratelimit`
  (`caddy_binary_url`); the role adds `order rate_limit before basic_auth`
  to the global options as soon as one route uses them.

WebSockets need nothing extra: `reverse_proxy` passes `Upgrade` through,
has no read timeout on the upgraded connection and sets
`X-Forwarded-For` to the client address.

## Why deSEC

Cloudflare's Free plan no longer accepts subdomain-only zones, and the
goal here is to leave the main domain at IONOS untouched and delegate a
single `lab.` subdomain. deSEC supports subdomain zones natively, is
free, EU non-profit, and has a maintained `caddy-dns/desec` plugin.
