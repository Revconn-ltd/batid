# BatID: fork work plan

## Baseline and upstream

- Repository: Revconn-ltd/batid
- Upstream: https://github.com/glincker/theauth
- Baseline commit: `05d06e2be70f5cffdf2c50d7464722582b09ac9d`
- Development branch: `revconn/develop`
- Preserve `main` as the original code reference until a reviewed synchronization or release changes it.
- GitHub fork metadata supplies the upstream link. In local clones, add a remote named `upstream` for `glincker/theauth`.

## License and asset review

- Code license: MIT.
- Keep LICENSE and review third-party fonts, logos and provider brand icons in docs and demos separately from the code license. Map BatID tenant, session, token, OAuth and service-to-service flows to RDS identity contracts. Define data migration and key rotation before changing public SDK names or authentication endpoints.
- Inventory direct and transitive dependencies from lockfiles and manifests. Record license, provenance and notices for redistributable assets. This review is incomplete until each shipped asset and dependency is checked.

## Rebrand and RDS integration

1. Inventory source names, package names, URLs, environment variables, UI copy, graphics and generated artifacts. Record compatibility and migration impact before edits.
2. Define product identity and RDS interfaces against the actual RDS architecture and API contracts. Keep source attribution visible where required.
3. Implement product changes in small reviews on `revconn/develop`; test affected packages and the public interfaces they expose.
4. Review configuration, credentials, domains and publisher ownership before changing deployment or release settings.

## Release gate

- publish.yml can publish after successful CI on main; release.yml follows Publish. Audit npm OIDC, GitHub environments, Python and MCP registry publishers, secrets and package scopes before any merge to main.
- Do not deploy, publish packages, push release tags or modify production infrastructure before the configuration, license and asset audit is approved.

## Upstream synchronization

1. Fetch upstream and compare its default branch with baseline `05d06e2be70f5cffdf2c50d7464722582b09ac9d` and the current fork `main`.
2. Review upstream changes for security, licenses, assets, APIs, migrations and workflow changes.
3. Merge or cherry-pick approved changes into a temporary branch from `revconn/develop`; resolve conflicts and run relevant checks.
4. Review and merge into `revconn/develop`. Update this baseline record only after the synchronization is verified.
