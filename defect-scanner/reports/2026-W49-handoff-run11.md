# Handoff run 11 (defect scanner)

- **Date:** 2026-12-01 18:44 UTC
- **Commit:** `ad64ade67e37`
- **Units:** `handoff-gap7-default-payload-param-interceptable-serv` (1 completed)
- **Run:** https://github.com/TharmiganK/module-ballerina-http-agents/actions/runs/46717445595

## Issues
- Filed (handoff-gap7-default-payload-param-interceptable-serv, bug): [Default payload parameter not inferred in service classes including http:InterceptableService or a derived type](https://github.com/TharmiganK/module-ballerina-http-agents/issues/143)

## Security
- 0 found, 0 delivered privately

## Unit `handoff-gap7-default-payload-param-interceptable-serv`

- **Status:** completed
- **Selected because:** handed off by the gap scanner run 7 (unit service-parameter-binding)
- **Claude:** 24 turns, 2.6 min

### Coverage

Handoff mode: verified the note from gap scanner run 7 (default payload parameter not inferred in a service class that includes `http:InterceptableService`).

**Examined**
- Spec §2.3.4.4 (payload parameter, default payload rules) and §8 (service-level interceptors through `http:InterceptableService`).
- `compiler-plugin/.../codemodifier/payload/HttpPayloadParamIdentifier.java`: `validateClassDefinition` matches the source text of type references, while service object types go through the semantic `isHttpServiceType`.
- `Constants.java` L99-L101.
- `HttpCompilerPluginUtil.getServiceClassDefinitionNode`: the analyzer identifies service classes with a semantic `subtypeOf` check, which is why the analyzer and the code modifier disagree.
- `PayloadAnnotationModifierTask` class-definition handling (it only applies the contexts the identifier collected).

**Ran**
- `.github/scripts/run-tests.sh bal http-interceptor-tests scanner_11_1`, with the new file `tests/interceptable_service_class_payload_test.bal` and port 9741.
- Results: the plain `*http:Service` class passes. The `*http:InterceptableService` class and the class including a user-defined `service object { *http:Service; }` both fail with `400 ... "no query param value found for 'u'"`. The handoff holds and is extended to the indirect-inclusion case.

**Dedup**
- `known-issues.json`: no match. ballerina-library#9073 is about missing ambiguity diagnostics for service classes (a different symptom). ballerina-library#9555 is about the `http:` text match when the module is imported with an alias.
- GitHub searches found no duplicate: this repo (InterceptableService, payload), ballerina-library (InterceptableService payload, "no query param value found", payload annotation service class), and module-ballerina-http PRs (HttpPayloadParamIdentifier, payload service class; no open fix PR).
- I did not report the alias variant (`import ballerina/http as h; *h:Service`) separately. Its root cause is the text matching that #9555 describes for service classes and interceptors. It is only mentioned as related in the finding body.

**Not covered further**
- Request interceptor classes that include `RequestInterceptor` indirectly through another type are affected by the same switch. The suggested fix covers them, but I did not reproduce them separately.
