<div align="center">

<img src="https://raw.githubusercontent.com/crossloom/crossloom/master/asset/logo.svg" alt="crossloom logo" width="128" height="128">

# crossloom

modular tcp and udp proxy core built around CrossLoom/1.

<a href="https://count.owenewans.org/crossloom/crossloom?theme=moebooru-h&notitle"><img src="https://count.owenewans.org/crossloom/crossloom?theme=moebooru-h&notitle" alt="repository views"></a>

`go` `proxy` `CrossLoom/1`

</div>

Crossloom separates the protocol core from user-facing clients and panels. The core owns authentication, per-stream encryption, transports and enforcement; external apps handle subscriptions, UI and orchestration through YAML config or the Inspector API.

## repositories

| repository | role |
| --- | --- |
| [crossloom](https://github.com/crossloom/crossloom) | Go core, CrossLoom/1 protocol (Noise IKhfs), TLS/WS/QUIC transports, SOCKS/HTTP/TUN inbounds, Inspector gRPC/REST API |

## links

- [crossloom.owenewans.org](https://crossloom.owenewans.org)
- [owenewans.org](https://owenewans.org)
- [The Unlicense](https://license.owenewans.org/unlicense)
