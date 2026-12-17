# azure-quay-role-assigner

This controller polls [Quay](https://github.com/quay/quay) (Project Quay / Red Hat Quay) team membership and assigns the synchronized groups to one or more Microsoft Entra ID service principals, so Entra can emit only the Quay-relevant group claims in tokens.

## Why This Exists

Microsoft Entra (formerly Azure AD) implements distributed claims, but not correctly according to the OIDC specification. When using group-claim-based authorization with Quay (via OIDC), if a user is in more than 200 groups, Microsoft Entra will not return all groups in the JWT token. Instead, it returns `_claim_names` and `_claim_sources` references that point to a Microsoft Graph API endpoint for resolution. Quay does not resolve distributed claims, so users with more than 200 group memberships effectively lose group-based team membership in Quay when Entra is the OIDC provider (see [dronenb/azure-k8s-role-assigner](https://github.com/dronenb/azure-k8s-role-assigner) for the equivalent problem and workaround in Kubernetes).

This controller works around this limitation by:

1. Polling Quay for every organization, team, and each team's OIDC sync configuration and membership
2. Resolving each synced team's external group name to its Microsoft Entra ID group Object ID
3. Explicitly assigning only those groups to a configured Entra app registration's app role
4. When the Quay OIDC app is configured for application-group claims, Entra filters token groups to those assigned to the app, keeping the count below 200 and ensuring the claim contains only groups that are actually synchronized into Quay

## How It Works

Quay has no push/webhook mechanism for team membership changes, and no GraphQL API. Per Quay's own architecture (`endpoints/api/` in [quay/quay](https://github.com/quay/quay)), there are exactly two API surfaces: a documented, versioned REST API (API v1, used by the Quay UI itself) and the Docker/OCI Registry Protocol (API v2). This controller only talks to the documented REST API, polling on a resync interval:

1. **List organizations**: `GET /api/v1/superuser/organizations` using a global read-only superuser token, to discover every organization on the Quay instance
2. **List teams per organization**: `GET /api/v1/organization/{orgname}/teams`, to find teams with OIDC/LDAP sync enabled (`FEATURE_TEAM_SYNCING`) and the external group name each is bound to
3. **List members per synced team**: `GET /api/v1/organization/{orgname}/team/{teamname}/members`
4. **Resolve in Azure**: Looks up the corresponding group in Microsoft Entra ID by the group name recorded in the team's sync configuration
5. **Assigns to Service Principals**: Creates app role assignments between the resolved groups and the configured Entra service principal(s)
6. **Result**: Entra knows which groups are relevant for Quay OIDC authentication and includes only those groups in the JWT token

Quay itself remains the source of truth for team membership (via its native OIDC/LDAP team-sync feature); this controller only ensures Entra's group claim reflects the subset of groups Quay actually has synchronized, rather than every group the user belongs to in Entra.

## Prerequisites

- A Project Quay / Red Hat Quay deployment with:
  - `AUTHENTICATION_TYPE: OIDC` configured against Microsoft Entra ID
  - `FEATURE_TEAM_SYNCING: true`
  - Teams bound to OIDC groups via `PUT /api/v1/organization/{orgname}/team/{teamname}/syncing`
- A Quay robot account or OAuth token with **global read-only superuser** access (`GLOBAL_READONLY_SUPER_USERS` in Quay's `config.yaml`), so the controller can enumerate every organization without being a member of each org's admin team
- Microsoft Entra ID tenant with appropriate permissions
- Microsoft Entra ID app registration(s) used for Quay OIDC authentication
- App registration for the controller with:
  - **Owner** of the Quay OIDC app registration(s)
  - `Application.ReadWrite.OwnedBy` permission (to manage applications it owns)
  - `GroupMember.Read.All` permission (to confirm referenced groups exist)

## Configuration

The controller is configured primarily through environment variables, following the same conventions as [azure-k8s-role-assigner](https://github.com/dronenb/azure-k8s-role-assigner):

- **`QUAY_API_URL`** (required): Base URL of the Quay instance's API, e.g. `https://quay.example.com/api/v1`
- **`QUAY_API_TOKEN`** (required): OAuth 2 access token or robot token with global read-only superuser scope
- **`QUAY_POLL_INTERVAL`** (optional): Interval between full reconciliation passes (default: `10m`)
- **`AZURE_SERVICE_PRINCIPALS`** (required): Comma-separated list of Object IDs (not client IDs) of the service principal(s) used for Quay OIDC authentication
- **`AZURE_APP_ROLE_ID`** (required): App role ID on the Quay OIDC app to assign groups to
- **`AZURE_TENANT_ID`** (required): Microsoft Entra tenant ID
- **`AZURE_CLIENT_ID`** / **`AZURE_CLIENT_SECRET`** / **`AZURE_FEDERATED_TOKEN_FILE`**: Credentials for the controller's own app registration (Workload Identity, federated credentials, or client secret, depending on deployment environment)

Exact configuration surface (CLI flags, Helm chart values, additional filtering options for which organizations/teams to reconcile) is still being finalized as implementation proceeds.

## Development Status

This project is in the design stage. The architecture above (REST polling against Quay's documented API, modeled on the reconciliation loop in [azure-k8s-role-assigner](https://github.com/dronenb/azure-k8s-role-assigner)) is settled; implementation, Helm chart, and tests have not yet landed.

## License

See [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please open an issue or pull request.
