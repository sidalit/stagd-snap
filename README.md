<div align="center">

<img src="snap/gui/stagd.png" alt="Stagd logo" width="128" />

# Stagd

**Manage pull request preview environments from the terminal**

[![stagd](https://snapcraft.io/stagd/badge.svg)](https://snapcraft.io/stagd)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Stagd](https://github.com/stagdhq/stagd), a command-line client for managing pull request preview environments.

</div>

---

## Getting Started

<a href="https://snapcraft.io/stagd"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install stagd
```

Sign in from the terminal and open the printed link.

```bash
stagd login --no-browser
stagd preview list
```

## Configure

There are no `snap set` options.

## Limitations

Follow Stagd's upstream Docker or Kubernetes instructions for relay deployment. Configure host MCP clients manually to launch `stagd mcp`. Snap refreshes manage CLI updates.

## Build

```bash
git clone https://github.com/sidalit/stagd-snap.git
cd stagd-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/stagd-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/stagdhq/stagd/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/stagd-snap/blob/main/LICENSE).
