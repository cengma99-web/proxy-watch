# proxy-watch

Dead-simple CLI health monitor for [Mihomo](https://github.com/MetaCubeX/mihomo) (Clash Meta) proxies. One command shows you which nodes are alive, which are dead, and what the current selection is — no more `curl | python3 -c` one-liners.

## Install

```bash
git clone https://github.com/cengma99-web/proxy-watch.git
cd proxy-watch
chmod +x pxw
sudo cp pxw /usr/local/bin/
```

Zero dependencies beyond Python 3 stdlib.

## Usage

```bash
pxw
```

Connects to Mihomo API at `http://127.0.0.1:9090` and prints:

```
══════════════ Proxy Groups ══════════════
  Auto (URLTest) → now: HK-Node-01 | alive: 8/681
  Manual (Selector) → now: Auto | alive: 0/0

══════════════ All Proxies ═══════════════
  [✓]      188ms  US-Node-09
  [✓]      275ms  HK-Node-01
  [✗]      DEAD  JP-Node-03
  ...

Summary: 8/681 alive  |  17:58:40
```

## Config

Override the API endpoint via environment variable:

```bash
MCLASH_API=http://192.168.1.1:9090 pxw
```

## License

MIT
