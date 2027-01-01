# Deploying an Azure Public DNS Zone with Bicep

## Objective

Deploy an authoritative Azure Public DNS zone with an A record using Bicep, and validate name resolution against the Azure Anycast name servers.

## Resources Created

- Public DNS zone `labdemo.com`, global location
- A record `www` with TTL 3600 pointing to `10.10.10.10`
- System NS and SOA record sets at the zone apex
- Azure DNS name servers `ns1-05.azure-dns.com`, `ns2-05.azure-dns.net`, `ns3-05.azure-dns.org`, and `ns4-05.azure-dns.info`
- Bicep template `infra/main.bicep` with parameters in `infra/main.bicepparam`

## Implementation

### 1. Define the DNS zone in Bicep

Defined the public DNS zone and the `www` A record in `infra/main.bicep`, with the zone name, TTL, and target IPv4 address supplied through `infra/main.bicepparam`. The apex NS and SOA records are managed by Azure.

### 2. Review the deployed DNS zone

Opened `labdemo.com` in the Azure Portal and confirmed the zone was global, held 3 record sets, and was assigned the four Azure DNS name servers.

![Public DNS zone](images/01-public-dns-zone.png)

### 3. Review the record sets

Reviewed the record sets and confirmed the NS record set, the SOA record set, and the `www` A record pointing to `10.10.10.10` with TTL 3600.

![DNS record sets](images/02-dns-recordsets.png)

## Validation

Queried the authoritative name server directly from Azure Cloud Shell with `nslookup www.labdemo.com ns1-05.azure-dns.com`. The answer returned `10.10.10.10` for `www.labdemo.com`, confirming authoritative name resolution.

![Validate DNS resolution](images/03-validate-dns-resolution.png)

## Key Learnings

- Azure Public DNS zones on the Anycast name server network
- Defining DNS zones and A records in Bicep with parameter files
- Apex NS and SOA record sets managed by Azure
- Record TTL configuration
- Validating resolution with `nslookup` against an authoritative server
