# terraform-hcloud-rdns

> PTR records for every address you own, checked for a trailing dot's worth of correctness.

**Status:** 🚧 In development

## Overview

Terraform module that manages Hetzner Cloud reverse DNS entries for servers, floating IPs and load balancers, validating that the PTR target is a fully qualified name.

## Features

- One `hcloud_rdns` per entry via `for_each`, covering server, floating IP, primary IP and load balancer resources
- Validation that the PTR target is a fully qualified domain name, not a bare hostname a mail server will reject
- Handles IPv4 and IPv6 addresses, including per-address PTRs inside an assigned IPv6 block
- Entries keyed by address, so changing one hostname never re-creates the rest
- Precondition that the address actually belongs to the referenced resource, catching copy-paste between environments
- Outputs the address-to-hostname map for cross-checking against forward DNS

## Stack

Terraform + the hetznercloud/hcloud provider.

## Usage

```hcl
module "rdns" {
  source = "github.com/moveeeax/terraform-hcloud-rdns"

  entries = {
    "app-01" = {
      server_id   = module.app_server.id
      ip_address  = module.app_server.ipv4_address
      dns_ptr     = "app-01.example.com."
    }
    "mail-vip" = {
      floating_ip_id = module.vip.id
      ip_address     = module.vip.ip_address
      dns_ptr        = "mail.example.com."
    }
  }
}
```

## License

MIT
