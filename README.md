# terraform-cloudflare-lz-dns-records

One zone's DNS records.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `dns` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "dns_records" {
  source  = "CloudflareLandingZone/lz-dns-records/cloudflare"
  version = "~> 1.0"

  zone_id     = "0123456789abcdef0123456789abcdef"
  domain_name = "example.com"

  # "@", a relative label, an already-qualified name and an MX, so every branch
  # of the name qualification and the priority rule are exercised - plus a CNAME
  # targeting "@", for the content normalisation.
  records = [
    {
      name    = "@"
      type    = "A"
      content = "192.0.2.10"
      proxied = true
    },
    {
      name    = "www"
      type    = "CNAME"
      content = "@"
      proxied = true
      comment = "Marketing site"
    },
    {
      name    = "api.example.com"
      type    = "AAAA"
      content = "2001:db8::10"
      ttl     = 300
    },
    {
      name     = "@"
      type     = "MX"
      content  = "mail.example.net"
      priority = 10
      ttl      = 3600
    },
  ]
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
