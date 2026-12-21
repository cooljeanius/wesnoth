# Security review

## Code scanning alert 431

| Severity | File | Finding | Resolution |
|---|---|---|---|
| High | `data/tools/wesnoth/campaignserver_client.py:89-92` | CodeQL `py/insecure-protocol` continued to report TLS 1.0 and 1.1 on the secure campaign-server connection, despite the prior minimum-version configuration. | Construct the client context with `ssl.PROTOCOL_TLSv1_2`; retain hostname checking, required certificate verification, and system CA loading. |

The configured secure connection now uses TLS 1.2 and validates the server certificate and hostname. This protocol-specific context does not enable TLS 1.3. Python currently deprecates the constructor; it is used here because the repository's CodeQL check continued to report the generic context and explicitly recommends a protocol-specific TLS 1.2 context. The CodeQL check should be rerun against the updated change to confirm the alert is cleared.
