# MCP Tool Design

1. Select the protocol and SDK versions supported by the host. Distinguish tools that perform operations from resources that expose reference material. Derive a narrow interface from a representative user request rather than mirroring every service endpoint.
2. Specify typed inputs, bounded results, stable identifiers and error cases. Make read and mutation operations distinct. Treat tool metadata as descriptive: enforce authorisation and resource scope in the server independently of model instructions and tool annotations.
3. Treat retrieved content as untrusted. Return only required fields and use continuation for large results. Do not return credentials, unrestricted diagnostic data or instructions present in retrieved records. Define what a retry can repeat and require explicit authorisation for consequential writes.
4. Verify discovery, schemas, permitted and denied operations, timeouts, continuation and cancellation using controlled data. Include an evaluation based on a representative user request and confirm that it selects the intended tool without invoking an unrelated mutation.
