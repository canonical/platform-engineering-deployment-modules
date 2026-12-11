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
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.12.0 |
| <a name="requirement_juju"></a> [juju](#requirement\_juju) | >= 2.2.1, < 3.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_juju"></a> [juju](#provider\_juju) | >= 2.2.1, < 3.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_indico"></a> [indico](#module\_indico) | git::https://github.com/canonical/indico-operator//terraform/product | indico-rev362&depth=1 |

## Resources

| Name | Type |
|------|------|
| [juju_application.ingress_configurator](https://registry.terraform.io/providers/juju/juju/latest/docs/resources/application) | resource |
| [juju_integration.haproxy_ingress_configurator](https://registry.terraform.io/providers/juju/juju/latest/docs/resources/integration) | resource |
| [juju_integration.indico_ingress](https://registry.terraform.io/providers/juju/juju/latest/docs/resources/integration) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_deploy_postgresql"></a> [deploy\_postgresql](#input\_deploy\_postgresql) | Whether to deploy the bundled postgresql-k8s charm. Set to false to integrate an external managed PostgreSQL (DBaaS) via postgresql\_offer\_url. | `bool` | `true` | no |
| <a name="input_external_hostname"></a> [external\_hostname](#input\_external\_hostname) | External hostname served by the ingress (e.g. events-ps7.pfe.staging.canonical.com). | `string` | n/a | yes |
| <a name="input_grafana_offer_url"></a> [grafana\_offer\_url](#input\_grafana\_offer\_url) | Cross-model offer URL for Grafana (grafana-dashboard). Empty disables the integration. | `string` | `""` | no |
| <a name="input_haproxy_offer_url"></a> [haproxy\_offer\_url](#input\_haproxy\_offer\_url) | Cross-model offer URL of the shared PS7 HAProxy ingress (haproxy-route). | `string` | n/a | yes |
| <a name="input_indico_app_name"></a> [indico\_app\_name](#input\_indico\_app\_name) | Name of the Indico application in the Juju model. | `string` | `"indico"` | no |
| <a name="input_indico_channel"></a> [indico\_channel](#input\_indico\_channel) | Charm channel for the indico charm. | `string` | `"latest/edge"` | no |
| <a name="input_indico_config"></a> [indico\_config](#input\_indico\_config) | Configuration for the indico charm (site\_url, external\_plugins, indico\_*\_email, enabled-plugins, local-identities, ...). | `map(string)` | `{}` | no |
| <a name="input_indico_constraints"></a> [indico\_constraints](#input\_indico\_constraints) | Juju constraints for the Indico application. Includes a memory limit so a runaway workload pod is contained (OOM-killed) instead of exhausting the K8s node. | `string` | `"arch=amd64 mem=2048M"` | no |
| <a name="input_indico_revision"></a> [indico\_revision](#input\_indico\_revision) | Charm revision for the indico charm. | `number` | n/a | yes |
| <a name="input_indico_units"></a> [indico\_units](#input\_indico\_units) | Number of Indico units to deploy. | `number` | `2` | no |
| <a name="input_ingress_configurator_app_name"></a> [ingress\_configurator\_app\_name](#input\_ingress\_configurator\_app\_name) | Name of the ingress-configurator application. | `string` | `"ingress-configurator"` | no |
| <a name="input_ingress_configurator_channel"></a> [ingress\_configurator\_channel](#input\_ingress\_configurator\_channel) | Charm channel for ingress-configurator. | `string` | `"latest/edge"` | no |
| <a name="input_ingress_configurator_config"></a> [ingress\_configurator\_config](#input\_ingress\_configurator\_config) | Extra ingress-configurator config merged on top of {hostname}. Deployment-specific (e.g. header-rewrite-expressions, path-routes). | `map(string)` | `{}` | no |
| <a name="input_ingress_configurator_revision"></a> [ingress\_configurator\_revision](#input\_ingress\_configurator\_revision) | Charm revision for ingress-configurator. | `number` | `72` | no |
| <a name="input_model_uuid"></a> [model\_uuid](#input\_model\_uuid) | UUID of the externally provisioned Juju model. | `string` | n/a | yes |
| <a name="input_oauth_config"></a> [oauth\_config](#input\_oauth\_config) | oauth-external-idp-integrator charm configuration (client\_id, client\_secret, issuer\_url, and OIDC endpoints). | `map(string)` | `{}` | no |
| <a name="input_postgresql_config"></a> [postgresql\_config](#input\_postgresql\_config) | Configuration for the bundled postgresql-k8s charm. Indico requires the pg\_trgm and unaccent extensions. | `map(string)` | <pre>{<br/>  "plugin_pg_trgm_enable": "true",<br/>  "plugin_unaccent_enable": "true"<br/>}</pre> | no |
| <a name="input_postgresql_offer_url"></a> [postgresql\_offer\_url](#input\_postgresql\_offer\_url) | Cross-model offer URL of an external managed PostgreSQL (used only when deploy\_postgresql = false). | `string` | `""` | no |
| <a name="input_prometheus_offer_url"></a> [prometheus\_offer\_url](#input\_prometheus\_offer\_url) | Cross-model offer URL for Prometheus (metrics-endpoint). Empty disables the integration. | `string` | `""` | no |
| <a name="input_s3_access_key"></a> [s3\_access\_key](#input\_s3\_access\_key) | S3 access key, synced to s3-integrator via the sync-s3-credentials action. | `string` | n/a | yes |
| <a name="input_s3_config"></a> [s3\_config](#input\_s3\_config) | S3 integrator charm configuration (bucket, endpoint, region, s3-uri-style, ...). | `map(string)` | n/a | yes |
| <a name="input_s3_secret_key"></a> [s3\_secret\_key](#input\_s3\_secret\_key) | S3 secret key, synced to s3-integrator via the sync-s3-credentials action. | `string` | n/a | yes |
| <a name="input_smtp_config"></a> [smtp\_config](#input\_smtp\_config) | SMTP integrator charm configuration (host, port, user, auth\_type, transport\_security, password, ...). | `map(string)` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_indico"></a> [indico](#output\_indico) | Indico application name and relation endpoints. |
| <a name="output_ingress_configurator_app_name"></a> [ingress\_configurator\_app\_name](#output\_ingress\_configurator\_app\_name) | Name of the ingress-configurator application. |
| <a name="output_model_uuid"></a> [model\_uuid](#output\_model\_uuid) | UUID of the Juju model the applications are deployed into. |
<!-- END_TF_DOCS -->
