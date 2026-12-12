---
title: Post-quantum TLS
description: Agents and Gateways prefer the X25519MLKEM768 hybrid key exchange to the control plane. How the default and strict modes work, what the load balancer needs, and how to read the console.
---

# Post-quantum TLS

Agents and Gateways prefer a post-quantum key exchange, `X25519MLKEM768`,
on their TLS connection to the control plane. They report what each
connection actually negotiated, and the console shows it.

!!! warning "In progress"
    Implemented in [api#360](https://github.com/secrets-bridge/api/pull/360),
    [agent#63](https://github.com/secrets-bridge/agent/pull/63),
    [gateway#41](https://github.com/secrets-bridge/gateway/pull/41),
    [ui#207](https://github.com/secrets-bridge/ui/pull/207) and
    [charts#64](https://github.com/secrets-bridge/charts/pull/64). It has not
    passed QA yet. See [Product status](../overview/product-status.md).

## Why

An attacker can record TLS traffic today and keep it until a quantum
computer can break the classical key exchange (X25519 or ECDH on P-256).
This is "harvest now, decrypt later". It threatens the key exchange only:
AES-256-GCM, which carries the data once the keys are agreed, stays safe.

`X25519MLKEM768` is a hybrid. It combines X25519 with ML-KEM-768 (FIPS 203),
so the connection is safe as long as either one holds.

Every call an agent or a Gateway makes to the control plane rides this
TLS connection. That includes the data key the agent receives before it
seals a value on the read path. Post-quantum TLS protects all of it. It
needs no change to stored data and no agent re-enrolment.

## Where it applies

```mermaid
flowchart LR
    agent["Agent"] -- "TLS, X25519MLKEM768 preferred" --> lb["Load balancer"]
    gw["Gateway"] -- "TLS, X25519MLKEM768 preferred" --> lb
    lb --> api["Control plane api"]
    gw -. "unchanged" .-> argo["Argo CD"]
```

The setting covers the hop from the agent or Gateway to the TLS endpoint
in front of the control plane, usually a load balancer. The Gateway's
connections to Argo CD and to the Kubernetes API are unchanged.

## Default and strict mode

| | Default | Strict (`SB_REQUIRE_PQ_TLS=true`) |
|---|---|---|
| TLS versions | 1.2 and 1.3 | 1.3 only |
| Key exchange offered | `X25519MLKEM768`, then `X25519`, then P-256 | `X25519MLKEM768` only |
| Server without post-quantum support | Connects with a classical key exchange and reports it | Refuses to connect: "control plane did not negotiate post-quantum TLS" |

The default works behind any load balancer or proxy, so it is on for every
install. Turn strict mode on only when every hop to the control plane
supports `X25519MLKEM768`. Otherwise the agent or Gateway can't reach the
control plane at all. A TLS-intercepting proxy between the agent and the
control plane is one such hop: it downgrades the connection, which default
mode reports and strict mode refuses.

Strict mode can't be combined with `SB_INSECURE_TRANSPORT=true`. The process
and the Helm charts both refuse the combination.

| Chart | Value |
|---|---|
| `agent` | `cp.requirePostQuantumTLS: true` |
| `secrets-bridge-gateway` | `requirePostQuantumTLS: true` |

The `enroll` and `rotate-key` subcommands take `--require-pq-tls` or the
same environment variable.

## Load balancer

The TLS endpoint in front of the control plane has to offer
`X25519MLKEM768`. Otherwise every connection falls back to a classical key
exchange.

On AWS, Application and Network Load Balancers support hybrid post-quantum
key exchange through the post-quantum security policies
([AWS announcement](https://aws.amazon.com/about-aws/whats-new/2025/11/network-load-balancers-post-quantum-key-exchange-tls),
[security policies](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html)).
With the AWS Load Balancer Controller, set it on the control-plane Ingress:

```yaml
ingress:
  annotations:
    alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09
```

!!! warning "The policy covers the whole ALB"
    An `ssl-policy` applies to every Ingress in the same ALB group. Check
    which other applications share the group before you change it.

For another load balancer or reverse proxy, check that its TLS library
supports `X25519MLKEM768`, and enable it there.

## Checking what was negotiated

- In the console, the Agents page has a Transport column, and each Gateway
  replica shows its transport in the Gateway drawer. The value is
  Post-quantum, Classical, Unknown (a group the control plane doesn't
  recognise) or Not reported (an older agent or Gateway).
- Agents export the `secrets_bridge_agent_cp_tls_info` metric and Gateways
  export `secrets_bridge_gateway_cp_tls_info`, with the labels `tls_version`,
  `key_exchange` and `post_quantum`.
- When an agent or a Gateway replica that reported a post-quantum key
  exchange later reports a classical one, the control plane writes one
  `agent.transport.downgraded` or `gateway.transport.downgraded` audit
  event. A new proxy in the path or a load balancer policy change usually
  causes it.

The report comes from the agent or the Gateway. The control plane only
displays it and never grants or refuses anything based on it.

## Not covered here

The wire encryption between the control plane and the agent (sealed
envelopes and the enrolment challenge) still uses X25519 inside the TLS
connection. A hybrid post-quantum version is planned as a separate phase.
