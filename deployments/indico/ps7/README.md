# Indico deployment

Deploys [Indico](https://github.com/canonical/indico-operator) on a PS7
Kubernetes model using the charm's product module, together with Charmed
Valkey (cache and Celery broker), `s3-integrator` (media storage),
`smtp-integrator` (outgoing email) and `oauth-external-idp-integrator`
(OIDC login). Indico is exposed through an `ingress-configurator` application
integrated with an existing HAProxy offer (`haproxy_offer_url`), and can
optionally be wired to existing COS offers for metrics and dashboards.

The module bundles `postgresql-k8s` by default. Set `deploy_postgresql = false`
and `postgresql_offer_url` to integrate an external PostgreSQL offer instead.

## Models

This deployment is done on top of a single Kubernetes model.

## Proxy Access

**Required.** Indico makes outbound calls to:

| Destination | Why |
|---|---|
| `radosgw.ps7.canonical.com` | S3 storage for media |
| The SMTP relay in `smtp_config` | outgoing email |
| The OAuth identity provider in `oauth_config` | user login |
| `github.com`, `pypi.org`, `files.pythonhosted.org` | installing the plugins listed in the `external_plugins` charm option |

## Firewall Rules

N/A

## Vault Secrets

The S3 keys (`s3_access_key`, `s3_secret_key`), the SMTP credentials
(`smtp_config`) and the OAuth client credentials (`oauth_config`) are
environment-specific and must be supplied by the consuming deployment.

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->
