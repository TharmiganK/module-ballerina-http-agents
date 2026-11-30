# Handoff run 10 (defect scanner)

- **Date:** 2026-11-30 09:36 UTC
- **Commit:** `ad64ade67e37`
- **Units:** `handoff-defect9-insecure-client-ignores-protocol-ciphers` (1 completed)
- **Run:** https://github.com/TharmiganK/module-ballerina-http-agents/actions/runs/46391064561

## Issues
- Filed (handoff-defect9-insecure-client-ignores-protocol-ciphers, bug): [Client with secureSocket.enable: false ignores protocol versions, ciphers and other TLS settings](https://github.com/TharmiganK/module-ballerina-http-agents/issues/140)

## Security
- 0 found, 0 delivered privately

## Unit `handoff-defect9-insecure-client-ignores-protocol-ciphers`

- **Status:** completed
- **Selected because:** handed off by the defect scanner run 9 (unit ssl)
- **Claude:** 29 turns, 3.9 min

### Coverage

### Handoff verification: `enable: false` client ignores protocol/cipher settings

**Result: the lead holds. Reported as finding `insecure-client-ignores-tls-settings`.**

**What I read**
- Spec §9.2 (9.2.1–9.2.4). The spec doesn't describe `ClientSecureSocket.enable` at all.
- The API doc for `ClientSecureSocket` in `ballerina/http_client_config.bal` (`enable` – "Enable SSL validation").
- The insecure context builders in `Util.java`:
  - `createInsecureSslEngine` (L443-448), `createInsecureSslEngineForHttp2` (L460-487) and `createInsecureSslEngineForHttp` (L489-510), compared with the secure path `getSslEngineForCerts` (L430-441), which calls `addCommonConfigs`.
- `SSLConfig` (L397-423), `SSLHandlerFactory.addCommonConfigs` and the `isDisableSsl()` branch of `HttpClientChannelInitializer.configureSslForHttp2` (L253-256).
- `HttpUtil.populateSSLConfiguration` (L1422-1462) and `evaluateCommonFields` (L1908-1929).
- Root cause: besides the transport skipping the settings, `populateSSLConfiguration` returns early when `enable` is false. It reads only `key`, so `protocol`, `ciphers`, `certValidation`, `handshakeTimeout`, `sessionTimeout`, `shareSession` and `serverName` never reach the transport.

**What I ran**
- New file `ballerina-tests/http-security-tests/tests/ssl_insecure_client_config_test.bal`, group `scanner_10_1`, new ports 9260/9261.
- Command: `.github/scripts/run-tests.sh bal http-security-tests scanner_10_1,scanner_10_1_control`.
- All three `scanner_10_1` tests failed, each with the response body "Hello, World!":
  - HTTP/1.1 client with TLSv1.2 only against a TLSv1.3-only listener.
  - HTTP/2 client, same setup.
  - Client with a cipher the listener does not offer.
- Control test: the same TLSv1.2-only client with `enable: true` and a truststore correctly failed against the TLSv1.3-only listener, so the test passed. I removed it from the file afterwards so that every remaining test in the group is expected to fail.

**Duplicate search**
- `known-issues.json`: related but different issues only.
  - ballerina-library#1629 (closed): a gRPC/HTTP client with `enable: false` hangs.
  - #9547: `shareSession: false` breaks handshakes.
  - #9552 and #9619: listener/TLS spec gaps; neither mentions `enable: false`.
  - Local #107 and #10: listener-side issues.
- GitHub searches:
  - ballerina-library: "secureSocket enable false", "insecure ciphers", "enable false protocol versions".
  - This repository: "secureSocket enable".
  - Open PRs in ballerina-platform/module-ballerina-http: "insecure ssl", "secureSocket".
  - None of these turned up a report or fix.

**Not reproduced separately**
- Dropping `handshakeTimeout`, `sessionTimeout`, `shareSession`, `serverName` and `certValidation` follows from the same early return (shown in code). I didn't write a separate test for each; they are listed in the finding as consequences of the same root cause.
