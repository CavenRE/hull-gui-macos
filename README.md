# Hull Desktop for macOS

A native macOS desktop app for [Hull](https://github.com/CavenRE/hull), planned in SwiftUI.

**Status: planned.** Not started yet. The Hull CLI is the shipping product; the native
macOS app will live here.

## What this will be

A thin client over Hull's daemon: it talks to a running `hulld` over its local
`/v1` HTTP API and holds no logic of its own, so anything it does you can also do from
the `hull` CLI.

## For now

The [Hull CLI](https://github.com/CavenRE/hull) is fully featured on macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/CavenRE/hull/master/get.sh | sh
```

## License

MIT, same as Hull.
