# Reverse proxy

warden already knows every service by name, kind, project and port. A reverse
proxy in front of them needs exactly that and nothing else, and without this
somebody retypes it — once when the service is registered, and again every time
a port moves.

```sh
$ warden export caddy --domain example.com
# Written by `warden export` from the warden on hub. Regenerate it; do not edit it.

shop-api.example.com {
	reverse_proxy 127.0.0.1:8000
}

shop-web.example.com {
	reverse_proxy 127.0.0.1:8001
}
```

Four shapes: `caddy`, `nginx`, `traefik` and `hosts`. The Traefik one is
dynamic configuration, ready for a file provider.

## Names that resolve, without a proxy

Most machines somebody is developing on have no proxy in front of anything, and
on those the name warden hands out is a name nothing answers for. `hosts` is
for that:

```sh
$ warden export hosts --domain test
# warden: begin
# Written by `warden export` from the warden on hub. Regenerate it; do not edit it.
127.0.0.1	docs.test
127.0.0.1	shop-api.test
# warden: end
```

**A hosts file has no ports in it.** So this gets somebody to the machine, and
the proxy shapes above get them to the service — `shop-api.test` resolves, and
`shop-api.test:8000` is what actually reaches it. Half the problem, solved
where there is nothing else to solve it.

### Writing it in place

```sh
sudo warden export hosts --domain test --apply
```

The only place `warden export` writes anything, and it is asked for by name.
Everything between `# warden: begin` and `# warden: end` is replaced; every
other line in the file is left exactly as it was. Running it twice replaces
rather than repeats — the same rule `warden firewall adopt` follows for another
program's output: find what is ours, touch only that.

It needs root, or an elevated prompt on Windows, and says so rather than
failing on a permission error. `--apply` on any other shape is refused: where
an nginx configuration belongs, and when it is reloaded, is not warden's
decision and never has been.

## Choosing what goes in

| Flag | Meaning |
| --- | --- |
| `--project` | Only this project |
| `--kind` | Only this kind of service |
| `--domain` | Names become `<service>.<domain>` |
| `--all` | The whole fleet, each service at the machine it runs on |

Without `--domain` the service name is used bare, which suits a `hosts` file or
an internal resolver. A service that carries a `domain` in its metadata keeps
that name whatever the flag says — the service knows better than the person
exporting.

```sh
warden register shop-api --kind backend --meta domain=shop.example.com
```

With `--all`, a service registered on another machine points at that machine's
address rather than the loopback address it is registered under, which would be
no use from anywhere else. A node that could not be asked is named on stderr, so
it can neither land in the file you redirected this into nor go unnoticed.

## Using it

```sh
warden export caddy --domain example.com > /etc/caddy/warden.caddyfile
systemctl reload caddy
```

```sh
warden export nginx --project shop > /etc/nginx/conf.d/shop.conf
nginx -t && systemctl reload nginx
```

```sh
warden export traefik --all > /etc/traefik/dynamic/warden.yml
```

**It prints and stops.** Nothing is written in place and no proxy is reloaded:
where the configuration belongs, and when the proxy should pick it up, are
decisions warden has no business making. That also makes it safe to run and read
before anything is committed to.

## Why the header carries no timestamp

Because this output belongs in a repository, and a line that changes on every
run turns every regeneration into a diff worth reviewing. Services come out
sorted for the same reason: the same registry renders the same bytes twice.
