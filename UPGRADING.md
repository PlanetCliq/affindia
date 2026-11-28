# Upgrading

Use this checklist when updating Affindia or its runtime dependencies.

1. Review the release notes and compatibility requirements for the target version of each platform and dependency.
2. Back up source, configuration, and any data that could be affected before deployment.
3. Record current versions and environment-specific settings; keep secrets outside version control.
4. Apply changes in a development or staging environment first.
5. Run the available automated checks and manually verify the primary user flows.
6. Review logs and integration behavior after deployment, and keep a rollback plan available.

For website deployments, verify supported browsers, responsive layouts, accessibility, forms and external links, asset loading, and the hosting/CDN configuration.

If an upgrade changes configuration or introduces a breaking change, document the exact migration steps in the relevant release notes before production rollout.
