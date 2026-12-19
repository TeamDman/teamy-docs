# Configure a Teamy app without rebuilding it

Use [TeamyStyle](teamystyle.md#configure-machines-through-the-cli) and start with [teamy-rust-cli's path decisions](teamystyle-template-audit.md). The same build should run on a second machine without changes to source, resources, compiled defaults, or installer arguments that contain secrets.

| Data | Owner and storage |
| --- | --- |
| Endpoint, selected device, executable path, and secret **reference** | Typed, [versioned](facet-json-versioning.md), per-user configuration in the resolved application home (`AppHome`). Use platform defaults and document app-specific overrides and precedence. |
| Downloaded models, indexes, and derived artifacts | `CacheHome` only if they can be rebuilt. Clearing it must not erase configuration or user data. |
| Runtime process locks, endpoint discovery records, and session state | The owning process, with appropriate local access controls. Keep transient records distinct from durable settings and validate them before reuse. |
| A resolved password, token, or key | [Teamy Broker](https://github.com/TeamDman/teamy-broker/blob/7da31609432a8e7851904549db3c72f8f653a9da/README.md) supplies an approved lease to the consumer for the operation. Do not write secret bytes to a config file, cache, argument vector, shell history, log, crash attachment, or child environment. A reference can still reveal the account or item name; redact it from default output. |

## Give setup a typed CLI

Offer discoverable operations to set and clear individual values, show the effective configuration and its origin with sensitive fields redacted, and validate without doing work. Let GUI settings use the same types and save path rather than a second configuration store. For JSON configuration, follow [Version JSON documents with Facet](facet-json-versioning.md) for schema tags and migrations. Use scoped changes, atomic writes, and explicit migration; invalid config should produce actionable errors, not a silent fallback to the current directory. A documented one-run CLI override can be useful, but it must not silently persist.

The following commands are hypothetical. A real app can use domain-specific names and should generate help from its typed Figue schema.

```text
example-tool home show
example-tool config endpoint set --address <local-endpoint>
example-tool config credential set --reference <secret-reference>
example-tool config show --output-format json
example-tool config validate
example-tool config credential clear
```

`show`, help, and offline validation must not obtain a secret, open a connection, or start a worker. Make any live test explicit. For a resident process, say whether an update is read on the next request, requires a typed reload, or requires a restart. Report the revision the daemon loaded; writing a file does not prove it applied the setting.

## Broker supplies credentials; the app owns the action

Use the Broker SDK from the process that needs the secret. Request the narrow purpose and destination at the point of use, handle denial without retrying prompts, and keep the lease out of UI state and cross-process results. The app still validates the operation and destination: Broker supplies credentials, it does not authorize arbitrary network requests. Teamy Discord is a worked [credential lease example](discord-workflows.md#what-the-credential-path-does). Keep relay pairing, provider credentials, and remote connector authorization separate even when the same feature uses all three.

Before shipping, install one artifact against two isolated homes with different harmless values, configure both through the CLI, and prove the first remains unchanged after reconfiguring the second. Test redaction, invalid values, interrupted writes, clearing state, and denial with a fake broker. For a daemon, test what happens when the CLI changes a value while the server is running. See [Daemons and IPC](daemons-and-ipc.md).
