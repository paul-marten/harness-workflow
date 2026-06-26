# Release And Versioning

This repository is a workflow product. Treat it like a shared platform artifact, not a copied YAML snippet.

## Versioning Policy

Use semantic versioning:

| Change Type | Version Bump | Example |
| --- | --- | --- |
| Breaking pipeline input or service contract | Major | `2.0.0` |
| New backwards-compatible capability | Minor | `1.2.0` |
| Documentation, fixes, or safe default tuning | Patch | `1.1.1` |

Keep these files in sync for every release:

- `VERSION`
- `workflow-manifest.yaml`
- `CHANGELOG.md`

## Distribution Model

Other repositories should consume a pinned release archive, then call:

```bash
bin/harness-workflow render --service-name orders-service --output .harness/pipeline.yaml
```

Avoid copying and editing the source template directly in many services. Pinned versions make upgrades reviewable.

## Binary Entry Point

The `bin/harness-workflow` file is intentionally shell-based so repositories can use it without installing Java, Node, or Python tooling first.

Supported commands:

```bash
bin/harness-workflow version
bin/harness-workflow validate
bin/harness-workflow render --service-name orders-service --output .harness/pipeline.yaml
bin/harness-workflow package --output dist/harness-workflow-toolkit-1.3.0.tar.gz
```

## Release Checklist

1. Update `VERSION`.
2. Update `workflow-manifest.yaml`.
3. Update `CHANGELOG.md`.
4. Run `bin/harness-workflow validate`.
5. Run `bin/harness-workflow package`.
6. Publish the archive from `dist/`.
7. Create a Git tag that matches the version, such as `v1.3.0`.
