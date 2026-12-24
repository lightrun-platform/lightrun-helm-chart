# Lightrun Router
The Lightrun Router supports multiple deployment options across different cloud providers and ingress controllers. Choose the relevant setup based on your environment:
## Deployment Options
- [AWS Load Balancer Controller](aws_load_balancer_controller.md)
- [Azure Application Gateway](azure_app_gateway.md)
- [Azure Service Controller](azure_service_controller.md)
- [GCP GKE Ingress Controller](gcp_gke_ingress.md)
- [GCP GKE Service Controller](gcp_gke_service.md)
- [Nginx Ingress Controller](nginx_ingress.md)
- [Kubernetes Gateway API](gateway_api.md)
- [Istio Gateway](istio_gateway.md)
- [Contour Ingress Controller](contour_ingress.md)
- [OpenShift HAProxy Router](openshift_haproxy.md)

## Access Control Lists (ACL)

The router allows defining IP-based access control for different endpoints. By default:
- All IPs **are allowed** unless explicitly denied.
- The **Keycloak admin endpoint** (`auth_admin`) and **metrics** (`metrics`) are **denied by default**.
```yaml
general:
  router:
    acl:
      # IP access list configuration
      # Expect list of CIDRs. For single ip, use /32
      # If `deny_ips` empty, all IPs are allowed
      global: # will affect all endpoints
        allow_ips: []
        deny_ips: []
      agents:
        allow_ips: []
        deny_ips: []
      auth_admin: #keycloak admin
        allow_ips: []
        deny_ips: ["all"]
      metrics:
        allow_ips: []
        deny_ips: ["all"]
```
> The access lists rely on the client address, so set `general.router.trusted_proxies` as described in [Trusted Proxies](#trusted-proxies).

## Trusted Proxies

The router takes the client address from the `X-Forwarded-For` header, and uses it for the [access lists](#access-control-lists-acl), the [rate limit](#rate-limiting) and the access log. `general.router.trusted_proxies` lists the sources the router accepts this header from.

By default every source is trusted, so a client can send its own `X-Forwarded-For` header and appear to come from another address. **It is recommended to set `trusted_proxies` to the addresses of the load balancer in front of the router**, especially if you use the access lists as a security control.
```yaml
general:
  router:
    # Expect list of CIDRs. For single ip, use /32
    trusted_proxies:
      - 10.0.1.0/24
      - 10.0.2.0/24
```

| In front of the router | `trusted_proxies` |
|---|---|
| AWS Application Load Balancer | The subnets of the load balancer |
| Azure Application Gateway | The subnet of the gateway |
| GCP global or classic external Application Load Balancer | `130.211.0.0/22`, `35.191.0.0/16` and the IP address of the load balancer (`/32`) |
| GCP regional external Application Load Balancer | The proxy-only subnet and the IP address of the load balancer (`/32`) |
| Ingress controller or Gateway running in the cluster | The addresses of its pods. The controller must also be configured not to accept the header from clients |
| Layer 4 load balancer (AWS NLB, Azure Load Balancer, GCP Network Load Balancer) | `[]`, with client IP preservation enabled on the load balancer |

- If there is more than one proxy in front of the router, list all of them.
- If the list doesn't cover the load balancer, the router sees the address of the load balancer instead of the client's, and the access lists block allowed clients. After changing the value, check that the router access log shows the real client addresses.
- Don't add the load balancer's own addresses to `allow_ips`. If the list stops covering the load balancer, every client is seen with its address and would be allowed.
- Update the list when the load balancer gets new subnets.
- Keep the list as narrow as possible. A client whose own address is in one of the ranges can still forge the header.
- An empty list (`[]`) makes the router ignore the header and use the address of the connection.
- When the list doesn't include `0.0.0.0/0`, the router replaces the `X-Forwarded-For` header it sends to the backend and Keycloak with the verified client address, so they receive one address instead of the whole proxy chain.

## Rate Limiting

Rate limiting helps prevent excessive API requests. By default, it is **disabled**. 
The rate limit applies to all the requests to the router.
```yaml
general:
  router:
    rate_limit:
      global:
        enabled: false
        rps_per_ip: 50
        zone_size: 10m # size of the shared memory zone for rate limiting
```
## Custom Router Configuration

The router supports injecting custom Nginx configuration snippets for advanced tuning. By default, no additional configuration is applied.
```yaml
general:
  router:
    server_snippets: ""
    http_snippets: ""
```
### Example: Increasing Proxy Timeout

To extend timeout settings, update `server_snippets`:
```yaml
server_snippets: |
  proxy_connect_timeout   600s;
  proxy_send_timeout      600s;
  proxy_read_timeout      600s;
```
