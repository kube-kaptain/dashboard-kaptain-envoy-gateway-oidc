# Dashboard Kaptain Envoy Gateway OIDC

Sign-in for the dashboard through Envoy Gateway and OpenID Connect, as a bundle to deploy with the product.


## What It Does

It holds an Envoy Gateway SecurityPolicy and the Secret it needs. The policy
attaches to the main HTTPRoute of
[dashboard-kaptain-product](https://github.com/kube-kaptain/dashboard-kaptain-product),
so anyone who opens the dashboard is sent to sign in first.

Agents are not affected. They push on a route of their own, which the policy
does not touch.

Anyone the provider lets sign in is let through. Limiting it further, to a
group say, is the provider's to do.

**It has not been deployed.** Its fields are those of the SecurityPolicy in
Envoy Gateway 1.10.0.


## At the Provider

Register this redirect URI for the dashboard's client:

```
https://<the dashboard's hostname>/oauth2/callback
```

`/logout` on the dashboard signs out.


## What an Environment Must Give It

| Token                                                    | What it is                                                  |
|----------------------------------------------------------|-------------------------------------------------------------|
| `DashboardKaptainEnvoyGatewayOidc/Issuer`                | The provider's issuer URL                                   |
| `DashboardKaptainEnvoyGatewayOidc/AuthorizationEndpoint` | The provider's authorization endpoint, with any parameters  |
| `DashboardKaptainEnvoyGatewayOidc/ClientId`              | The client id the provider issued                           |
| `DashboardKaptainEnvoyGatewayOidc/ClientSecret`          | The client secret, which is a secret                        |

The authorization endpoint is given in full because some providers need
parameters on it before they will keep a session going. It is listed as
`authorization_endpoint` at `<issuer>/.well-known/openid-configuration`.

Google gives a refresh token only when asked for one, and without it the
session ends with the first token, after about an hour. For Google use:

```
https://accounts.google.com/o/oauth2/v2/auth?access_type=offline&prompt=consent
```

`DashboardKaptainEnvoyGatewayOidc/RouteName` is the HTTPRoute to protect. It
defaults to `dashboard-kaptain`, the product's main route.


## What to Expect

When a session runs out while the dashboard is open, its next read of the
api is answered with a redirect it cannot follow. The page says the api
could not be read, and keeps showing what it last read. Reloading the page
signs in again.
