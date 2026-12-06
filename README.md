<div align="center">

# V2NODE

**A V2Board node server based on a modified xray-core. This repository is a fork of [wyx2685/v2node](https://github.com/wyx2685/v2node).**

[![Go](https://img.shields.io/badge/Go-language-00ADD8?logo=go&logoColor=white)](#)

[Installation](#software-installation) · [Build](#build) · [Contributing](#contributing) · [Credits](#credits)

</div>

---

A V2Board backend based on modified xray-core. This repository is
a fork of [wyx2685/v2node](https://github.com/wyx2685/v2node);
upstream attribution is kept in [Credits](#credits) below.

**Note: This project must be used together with the [modified V2Board](https://github.com/wyx2685/v2board)**

| | |
|---|---|
| Project | V2Board backend node server |
| Based on | Modified xray-core |
| Upstream | Fork of [wyx2685/v2node](https://github.com/wyx2685/v2node) |
| Requires | The [modified V2Board](https://github.com/wyx2685/v2board) |
| License | All rights reserved — no license file is present in this repository |

## Software Installation

### One-Click Installation

```
wget -N https://raw.githubusercontent.com/hello963world/v2node/main/script/install.sh && bash install.sh
```

## Build

``` bash
GOEXPERIMENT=jsonv2 go build -v -o build_assets/v2node -trimpath -ldflags "-X 'github.com/wyx2685/v2node/cmd.version=$version' -s -w -buildid="
```

## Stars Growth History

[![Stargazers over time](https://starchart.cc/wyx2685/v2node.svg?variant=adaptive)](https://starchart.cc/wyx2685/v2node)

## Contributing

Issues and pull requests are welcome. Changes that belong to the
upstream project should also be considered for
[wyx2685/v2node](https://github.com/wyx2685/v2node), from which this
repository is forked.

## License

All rights reserved. No license file is present in this repository
and no license is granted by this document. The upstream project's
terms, where they apply, are those of
[wyx2685/v2node](https://github.com/wyx2685/v2node).

## Credits

- **Upstream:** [wyx2685/v2node](https://github.com/wyx2685/v2node)
  — this repository is a fork of it, and the build keeps the
  upstream module path (`github.com/wyx2685/v2node`).
- **Required companion:** the
  [modified V2Board](https://github.com/wyx2685/v2board) by the same
  upstream author.
- **Core:** a modified xray-core, per the upstream project.

## Disclaimer

This node server must be used together with the modified V2Board
linked above; it is not a standalone panel. As a fork, its behavior
may differ from upstream — check upstream before assuming a feature
or fix is present here.
