# Work Log
<!-- One entry per finished ticket, oldest first. Structure only: no names of company, services, repos, people, tickets, hosts or data. Sensitive names -> XXX. -->

## 2026-11-27 · Fix swapped operationIds in a shared OpenAPI contract
- **Problem:** In an API-first setup, two sibling POST endpoints had each other's operationId in the provider's OpenAPI contract, and the consumer's copy of the contract had the same swap. The two errors cancelled out, so production behaved correctly, but any other caller of the URLs would trigger the opposite operation, and fixing only one side would invert the behaviour.
- **Flow:** UI → service B (REST) → generated client → service A endpoint (generated server interface) → domain service → DB. Each service generates its code from its own copy of the same contract.
- **Patterns:** API-first / contract-first, code generation (server interface + client), test-first bug reproduction (red → green), lockstep release of two services, byte-equal contract copies.
- **Stack:** Java 21, Spring Boot, OpenAPI Generator (Maven plugin), MockMvc (@WebMvcTest), MockRestServiceServer, JUnit 5, Mockito, Testcontainers, PostgreSQL, Docker, Maven, Git.
- **Difficulties:** Seeing that "it works" was the result of two symmetric bugs; release ordering (deploying either side alone inverts the behaviour); the local build failed on Windows (the code generator broke on an OpenAPI 3.1 file with Windows paths), so tests ran in a Linux container; Testcontainers was too old for the new Docker Engine API and needed a pinned API version; flow tests needed images from a private registry, so CI covered them.
- **Learned:** When two copies of a contract exist, test the URL → operation mapping on both sides (provider: controller test; consumer: client test against a mock server). Write the failing test before the fix to prove it catches the bug. For changes that must ship together, put the release and rollback plan ("both or neither") into the PR.
