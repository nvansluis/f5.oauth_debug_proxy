# OAuth Debug Proxy - F5 BIG-IP iApp

**Template version:** v1.0.1  
**Target platform:** F5 BIG-IP 17.5.5.11 (LTM + APM)

An iApp template that builds a self-contained debugging setup for the OAuth/OpenID Connect traffic of the **BIG-IP APM OAuth client**. It puts a transparent HTTPS proxy between APM and your OAuth server (for example Authentik, Keycloak or Entra ID), captures every request and response, decodes the JWTs it sees, and shows everything on a dark web dashboard.

> **Two variants:** this repository contains the classic iApp template (`oauth_debug_proxy.tmpl`) and a FAST/AS3 template (`oauth_debug_proxy.yaml`). iApps are deprecated by F5, so the FAST variant is the one to use on newer systems. See [FAST template](#fast-template-as3).

> **Warning**
> The captured data can contain sensitive claims (user names, e-mail addresses, group memberships). The proxy also skips certificate validation towards the OAuth server. Use this iApp for troubleshooting only, and delete the application service when you are done.

---

## Contents

- [How it works](#how-it-works)
- [What the iApp creates](#what-the-iapp-creates)
- [Requirements](#requirements)
- [Installation](#installation)
- [Input fields](#input-fields)
- [After deployment](#after-deployment)
- [What gets captured, and what is masked](#what-gets-captured-and-what-is-masked)
- [Timeout and slow-response logging](#timeout-and-slow-response-logging)
- [Security notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [FAST template (AS3)](#fast-template-as3)
- [Removal](#removal)

---

## How it works

The APM OAuth client is pointed at a special DNS resolver on the BIG-IP. That resolver sends every query to a small DNS virtual server that answers *every* name with the address of the proxy virtual server. As a result, the OAuth client believes it is talking to the OAuth server, but its traffic goes through the proxy, where it is captured and forwarded to the real server.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin browser
    participant APM as APM OAuth client
    participant RES as dns_resolver_oauth_debug
    participant DNS as vs_oauth_debug_dns<br/>100.64.0.53 (UDP/53)
    participant PRX as vs_oauth_debug_proxy<br/>100.64.0.10 (TCP/443)
    participant UP as Upstream resolver<br/>(selected in the iApp)
    participant SRV as Real OAuth server
    participant DASH as vs_oauth_debug_dashboard

    APM->>RES: Resolve oauth.example.com
    RES->>DNS: DNS query (A record)
    DNS-->>RES: A 100.64.0.10 (static answer)
    RES-->>APM: 100.64.0.10
    APM->>PRX: HTTPS request (token, userinfo, ...)
    PRX->>UP: Forwarder iRule looks up the real IP
    UP-->>PRX: Real IP address
    PRX->>SRV: HTTPS request (SNAT automap)
    SRV-->>PRX: Response
    PRX-->>APM: Response
    Note over PRX: Capture iRule stores request, response<br/>and decoded JWTs in table oauth_dbg
    Admin->>DASH: HTTPS (allowed source IPs only)
    DASH-->>Admin: Dashboard with captured traffic
```

The two `100.64.0.x` addresses are only used **inside** the BIG-IP. They do not have to be routable or reachable from your network. Only the dashboard address must be reachable.

### Object overview

```mermaid
flowchart LR
    subgraph internal["Internal to the BIG-IP"]
        direction LR
        RES["DNS resolver<br/>dns_resolver_oauth_debug"] --> DNSVS["vs_oauth_debug_dns<br/>iRule: irule_oauth_debug_dns"]
        DNSVS -. "reads" .-> DG2[("data group<br/>dns_static_answer")]
        PROXYVS["vs_oauth_debug_proxy<br/>iRules: forwarder, strip :443, capture"]
    end
    subgraph external["Reachable from your network"]
        DASHVS["vs_oauth_debug_dashboard<br/>iRule: irule_oauth_debug_dashboard"]
        DG1[("data group<br/>dbg_dashboard_allow")]
    end
    DNSVS -- "answers with proxy IP" --> PROXYVS
    DASHVS -. "source IP check" .-> DG1
    DASHVS -. "reads captured records" .-> TBL[("session table<br/>oauth_dbg")]
    PROXYVS -- "writes records" --> TBL
```

---

## What the iApp creates

All objects are created inside the application service folder (`/Common/<service name>.app/`). Object names are fixed, so **only one instance of this iApp can exist per BIG-IP**.

| Type | Name | Purpose |
|---|---|---|
| DNS resolver | `dns_resolver_oauth_debug` | Forwards all queries to the DNS virtual server. Assign this to the APM OAuth client. |
| Data group (ip) | `dbg_dashboard_allow` | Source addresses and networks that may open the dashboard. |
| Data group (ip) | `dns_static_answer` | Holds the proxy virtual server IP. The record value is used as the DNS TTL (`0`, so answers are never cached). |
| Virtual server | `vs_oauth_debug_dns` | UDP/53 static DNS responder. Answers every A query with the proxy IP and everything else with an empty (NODATA) reply. |
| Virtual server | `vs_oauth_debug_proxy` | HTTPS proxy with insecure-compatible client SSL and server SSL profiles, OneConnect and SNAT automap. |
| Virtual server | `vs_oauth_debug_dashboard` | HTTPS dashboard, restricted by source IP. |
| iRule | `irule_oauth_debug_proxy_forwarder` | Resolves the real IP of the requested host (cached for 60 seconds) and forwards the request. |
| iRule | `irule_oauth_debug_proxy_strip_https_port` | Optional. Removes `:443` from the Host header and from absolute-form request URIs. |
| iRule | `irule_oauth_debug_proxy_capture` | Records requests, responses and decoded JWTs; writes timeout messages to `/var/log/ltm`. |
| iRule | `irule_oauth_debug_dashboard` | Serves the dashboard page and its `/data` and `/clear` endpoints. |
| iRule | `irule_oauth_debug_dns` | The static DNS responder. |

Order of the iRules on `vs_oauth_debug_proxy`:

| Event priority | iRule | Role |
|---|---|---|
| 50 | capture | Starts the timeout watchdog before the DNS lookup |
| 100 | forwarder | Looks up the real server and selects it |
| 150 | capture | Adds the resolved upstream IP to the watchdog |
| 200 | strip :443 (optional) | Cleans the Host header |
| 500 | capture | Records the request |

---

## Requirements

- F5 BIG-IP 17.5.5.11 with LTM and APM (the DNS module is **not** required).
- An APM OAuth client configuration that can use a custom DNS resolver.
- A DNS resolver on the BIG-IP that can resolve the real OAuth server's hostname. For an internal OAuth server this must be a resolver that knows internal names; the default `/Common/f5-aws-dns` usually does not.
- An IPv4 address for the dashboard that is reachable from your network, plus a Client SSL profile with a certificate for it.
- The `100.64.0.0/10` range (carrier-grade NAT space) is used for the two internal addresses by default. Choose other addresses if this range is in use in your environment, and do not route or advertise them.

---

## Installation

1. Download `oauth_debug_proxy.tmpl`.
2. In the BIG-IP configuration utility go to **iApps > Templates > Import** and upload the file.
3. Go to **iApps > Application Services > Applications > Create**.
4. Enter a name and select the template `oauth_debug_proxy`.
5. Fill in the fields (see below) and click **Finished**.
6. In the APM configuration, assign the resolver `dns_resolver_oauth_debug` to the OAuth client / OAuth server configuration whose traffic you want to inspect, and apply the access policy.

---

## Input fields

The form is split into four sections.

### Welcome

Introduction and template version. Read-only.

### Virtual Server: Proxy

| Field | Default | Description |
|---|---|---|
| IP address | `100.64.0.10` | Address of `vs_oauth_debug_proxy`. Internal to the BIG-IP; does not have to be reachable from the network. |
| DNS resolver | `/Common/f5-aws-dns` | Resolver the forwarder iRule uses to find the real OAuth server. Choose from the list of resolvers on the BIG-IP. It must be able to resolve the OAuth server's name, and must not be `dns_resolver_oauth_debug` (that would create a DNS loop). |
| Remove :443 from Host header | `no` | Attaches the strip-port iRule. Only needed as a workaround for OAuth servers that reject or mishandle an explicit `:443`. |
| Request timeout (seconds) | `5` | 1-60. A request that gets no response within this time is logged to `/var/log/ltm`. |

### Virtual Server: DNS

| Field | Default | Description |
|---|---|---|
| IP address | `100.64.0.53` | Address of `vs_oauth_debug_dns`. Internal to the BIG-IP; used as the name server of `dns_resolver_oauth_debug`. |

### Virtual Server: Dashboard

| Field | Default | Description |
|---|---|---|
| IP address | *(none)* | Address of `vs_oauth_debug_dashboard`. **Must be reachable from your network.** |
| Client SSL profile | `/Common/clientssl` | Profile used for the dashboard's HTTPS. Choose from the list of Client SSL profiles. |
| Allowed source addresses or networks | *(none, at least one required)* | Single IPv4 addresses or CIDR networks (for example `172.16.0.0/24` or `192.0.2.10`) that may open the dashboard. Stored in the data group `dbg_dashboard_allow`; a single address is stored as `/32`. |

---

## After deployment

1. Browse to `https://<dashboard IP>/` from an allowed source address.
2. Trigger an OAuth login through APM.
3. The dashboard lists the captured requests, newest first. It refreshes every 3 seconds (can be switched off) and shows up to 50 records. Click a record to expand headers, bodies and decoded JWTs.
4. The **Clear** button deletes all captured records.

Dashboard endpoints (all restricted to the allowed source addresses):

| Path | Description |
|---|---|
| `/` | The dashboard page |
| `/data?n=50` | Captured records as JSON (1-200) |
| `/clear` | `POST` only. Deletes all captured records |

---

## What gets captured, and what is masked

Per request the capture iRule stores: time, client address, method, host, URI, status, request and response headers, form-encoded request bodies, response bodies, and any JWT it finds.

- **JWTs** found in an `Authorization: Bearer` header, or in `access_token` and `id_token` fields of a JSON response, are decoded and shown (header, payload and the `iat`, `nbf`, `exp` and `auth_time` timestamps as local times).
- **Masked** (replaced by `***`): the headers `Authorization`, `Proxy-Authorization`, `Cookie`, `Set-Cookie` and `X-API-Key`; the form fields `client_secret`, `code`, `code_verifier`, `refresh_token`, `password`, `assertion` and `client_assertion`; and the values of `access_token`, `id_token` and `refresh_token` in JSON response bodies.
- **Not masked:** the decoded contents of the JWTs. This is the point of the tool, but it means personal data is visible on the dashboard.
- Records live in the session table `oauth_dbg` for one hour (3600 seconds) and are lost on a restart.

---

## Timeout and slow-response logging

The capture iRule watches every request. Messages are written to `/var/log/ltm`:

| Situation | Example message |
|---|---|
| No response within the limit | `OAuth debug proxy: no response within 5s for POST oauth.example.com:443/token from 192.0.2.10, upstream: not resolved yet (name lookup pending or failed)` |
| Response arrived, but too late | `OAuth debug proxy: slow response, 6120 ms (limit 5000 ms) for ..., upstream 203.0.113.20, status 200` |
| Name lookup took longer than the limit | `OAuth debug proxy: name lookup finished after 7400 ms (limit 5000 ms) for ..., upstream 203.0.113.20` |

Only the path is logged, never the query string, because the query string can contain authorization codes.

```
grep "OAuth debug proxy" /var/log/ltm
```

The forwarder additionally logs `oauth route: no usable IP address for '<host>'` when it cannot resolve the name.

---

## Security notes

- Access to the dashboard is controlled **only** by source IP address. Do not place it behind a NAT or proxy where many clients share one address.
- The dashboard has no login, and the **Clear** button has no protection against requests from other websites. Keep the allow-list as small as possible.
- The proxy uses the `clientssl-insecure-compatible` and `serverssl-insecure-compatible` profiles and does **not** verify the OAuth server's certificate.
- The forwarder connects to whatever host name the client asks for. This is safe only because the proxy address is internal. Do not make `vs_oauth_debug_proxy` reachable from the network.
- Remove the application service when you are done debugging.

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Deployment fails with `Resolver must be a full path...` | A resolver value was not a full path such as `/Common/f5-aws-dns`. Select it from the list. |
| Deployment fails on the allowed sources | Enter a valid IPv4 address or CIDR network, for example `192.0.2.10` or `172.16.0.0/24`. |
| Dashboard returns `403 Forbidden` | Your source address is not in `dbg_dashboard_allow`, or the iRule cannot find the data group (the iApp keeps the objects together in the application folder; if the name is not resolved, use the full path of the data group inside the iRule). |
| `502 Upstream resolve failed` | The selected DNS resolver cannot resolve the OAuth server's name. Select a resolver that knows it. |
| `no response within ...` in the log with `not resolved yet` | The name lookup is slow or failing. Same cause as above. |
| OAuth client times out on DNS | `vs_oauth_debug_dns` is not answering, or the APM configuration does not use `dns_resolver_oauth_debug`. Test with `dig @100.64.0.53 test.example.com` from the BIG-IP. |
| Dashboard is empty | No OAuth traffic has passed through the proxy yet, or the OAuth client is not using the debug resolver. |
| Request bodies are empty | The body was larger than 16 KB, chunked, or compressed. Only bodies with a `Content-Length` of at most 16 KB are captured. |
| iRule behaves oddly after deployment | Check `/var/log/ltm` for `TCL error` messages, and compare the iRule text on the BIG-IP with the template. |

---

## Limitations

- Only one instance of the iApp per BIG-IP (fixed object names).
- IPv4 only, for both the virtual servers and the allowed source list.
- The static DNS responder supports UDP only (the resolver is configured with `use-tcp no`).
- Capture limits: request and response bodies up to 16 KB with a `Content-Length` header, at most 6000 characters stored per field, records kept for one hour. Records are not limited in number, so do not leave the iApp running permanently.
- Chunked and compressed responses are not captured (headers are).
- A request that the forwarder answers itself with a 502 may be reported as a missing response once the timeout expires.
- Non-ASCII characters in captured JWT claims may be displayed incorrectly.

---

## FAST template (AS3)

`oauth_debug_proxy.yaml` builds the same setup as a FAST template, which deploys an AS3 declaration. It is also provided as `oauth_debug.zip`, a ready-to-import template set.

### Differences with the iApp

| Topic | iApp | FAST template |
|---|---|---|
| DNS resolver `dns_resolver_oauth_debug` | Created by the iApp | **Not created.** AS3 has no class for `net dns-resolver`; create it manually (see below). |
| Object location | `/Common/<service>.app/` | `/<tenant>/<application>/` (defaults `oauth_debug` and `oauth_debug_proxy`) |
| Input form | Four sections | One form; fields are prefixed `Proxy:`, `DNS:` and `Dashboard:` |
| Resolver and Client SSL profile lists | Built with Tcl | `enumFromBigip` drop-downs |
| Allowed sources | A table | An array of addresses or networks |
| Checks | Tcl code at deployment | JSON schema (IPv4 format, timeout 1-60, at least one allowed source). The resolver is not checked for existence |
| Several instances | One per BIG-IP | One per BIG-IP in practice, because the debug resolver and its static answers are shared |

The iRules, data groups, virtual servers and fixed object names are the same as in the iApp.

### Install and deploy

1. Make sure AS3 and FAST are installed on the BIG-IP.
2. In **FAST > Templates > Import**, upload `oauth_debug.zip` (or add `oauth_debug_proxy.yaml` to a template set of your own).
3. Select **oauth_debug/oauth_debug_proxy**, fill in the form and deploy.
4. Create the DNS resolver with tmsh. Replace `100.64.0.53` if you chose another DNS address:

```
tmsh create net dns-resolver dns_resolver_oauth_debug cache-size 10bytes \
    forward-zones add { . { nameservers add { 100.64.0.53:domain { } } } } \
    randomize-query-name-case no route-domain 0 use-ipv6 no use-tcp no
```

5. Assign `dns_resolver_oauth_debug` to the APM OAuth client, as described in [Installation](#installation).

To remove the setup, delete the FAST application and then the resolver (`tmsh delete net dns-resolver dns_resolver_oauth_debug`).

## Removal

1. In the APM configuration, switch the OAuth client back to its normal DNS resolver and apply the access policy.
2. Delete the application service (**iApps > Application Services > Applications**, select it, **Delete**). This removes all objects the iApp created.
3. Optionally delete the template under **iApps > Templates**.

---

## Version history

| Version | Notes |
|---|---|
| v1.0.1 | Added author, version and disclaimer header to the template and all iRules. Added a FAST/AS3 template. |
| v1.0.0 | First release: resolver, data groups, five iRules, three virtual servers, selectable upstream resolver and Client SSL profile, optional `:443` stripping, timeout logging. |
