# Leyline TypeScript SDK (`@leylinedb/client`)

Official TypeScript and JavaScript client for the [Leyline](https://leylinedb.com) serverless graph database API.
Requires a runtime with standard `fetch` (Node.js 22+ or a modern browser). Zero runtime dependencies.

## Install

```sh
npm install @leylinedb/client
```

## Quickstart

Set `LEYLINE_API_KEY` to a service-account credential with graph read access and `LEYLINE_ORGANIZATION_ID` to your organization identifier:

```ts
import { LeylineClient } from "@leylinedb/client";

const token = process.env.LEYLINE_API_KEY;
const organizationId = process.env.LEYLINE_ORGANIZATION_ID;
if (!token || !organizationId) {
  throw new Error("Set LEYLINE_API_KEY and LEYLINE_ORGANIZATION_ID.");
}

const client = new LeylineClient({ token });
for await (const page of client.paginateListGraphs({ organizationId })) {
  for (const graph of page.graphs) {
    console.log(graph.id, graph.name);
  }
}
```

The client targets `https://api.leylinedb.com` by default and automatically attaches `x-amz-content-sha256` and `Leyline-Version` headers. `token` accepts a string or an async provider function invoked on every attempt.

## Clearable inputs, `bigint`, pagination, and retries

- **Clearable fields:** Omit optional fields to leave them unchanged. On update operations that declare clearable fields (`updateGraph.description`, `updateGraphGroup.description`, `updateGraphBackupSchedule.name`), pass explicit `null` to clear the field.
- **64-bit integers:** Modeled `long` counts, graph generations, and large query integers decode as native `bigint`. Use the exported `stringifyJson` helper instead of `JSON.stringify`.
- **Pagination:** Use `client.paginate<Operation>(input)` to iterate pages lazily until `nextToken` is absent.
- **Idempotency & retries:** Omitted `clientToken` values are generated once per call (without mutating your input object) and reused across retries of that call, including transient `409 ConflictException` reasons (`concurrentModification`, `writeOutcomeUnknown`) and throttling. Supply your own `clientToken` to replay across process restarts.

## Documentation

- [SDK guides (`docs/`)](./docs/README.md)
- [Full Leyline documentation & API reference](https://leylinedb.com/docs/)
- [TypeScript SDK reference](https://leylinedb.com/docs/sdk/typescript/)

## License

[Apache-2.0](./LICENSE)
