# Setting up OIDC Provider

CyberRangeCZ Platform is deployed with Keycloak 26 OIDC service. The Helm chart creates the realm `CRCZP` and the public client of the portal in it (`CRCZP-Client` in devops-tf-deployment). CyberRangeCZ Platform supports with Keycloak:

* local Keycloak users
* [external Kerberos and LDAP users](https://www.keycloak.org/docs/latest/server_admin/#_user-storage-federation)
* [external Identity Providers](https://www.keycloak.org/docs/latest/server_admin/#_identity_broker)

Using OIDC providers directly in CyberRangeCZ Platform instead of local Keycloak service is still possible, but it's not recommended. The implementation might not be fully compatible with CyberRangeCZ Platform. For the direct implementation of external service instead of local Keycloak service, continue with [General Setup](#general-setup) section.

## General Setup

Regardless of the used OIDC provider, you must register a new **Client** to obtain `client_id`. The portal is a browser application, so the client is public: it has no client secret.

!!! warning
    Make sure that OIDC provider:

    * Uses **JSON Web Token (JWT)** access tokens. Opaque tokens are not supported by the CyberRangeCZ Platform.

    * Supports the **user info endpoint** to validate the access token and retrieve base info about a user.

    * Supports the **Authorization Code flow with PKCE** (code challenge method `S256`).

    * Allows cross-origin requests from `https://<YOUR-SERVER-ADDRESS>` to its token endpoint, if it runs on another host. The browser exchanges the authorization code for the tokens.


Set up the following parameters with given values.

1. Redirect URI

    ```
    https://<YOUR-SERVER-ADDRESS>
    https://<YOUR-SERVER-ADDRESS>/login
    https://<YOUR-SERVER-ADDRESS>/index.html
    https://<YOUR-SERVER-ADDRESS>/silent-refresh.html
    ```

2. Scopes
    * openid
    * profile
    * email
    * offline_access (optional, requested when `refreshToken` is set, see below)

3. Grant Type
    * authorization code (standard flow)
    * refresh token (the portal renews expired access tokens with it)

4. PKCE Code Challenge Method
    * S256

5. Response Type
    * code

6. Post-Logout Redirect

    ```
    https://<YOUR-SERVER-ADDRESS>/login
    ```

In devops-tf-deployment, add the provider to `oidc_providers` in `deployment.tfvars` with `responseType = "code"`. Set `refreshToken = true` to request the `offline_access` scope. The local Keycloak provider is configured this way by default.

### Selecting the Right Grant Types
The selection of the right grant type is especially important for security reasons. In OpenID Connect exists 4 grant types:

1. Authorization code grant
2. Implicit code grant
3. Resource owner password credentials grant
4. Client credentials grant

Each type was predesigned for a different type of applications (**web, user-agent, native**), where web means web application that contains back-end, e.g., Spring MVC using JSP, user-agent represents just browser web apps as is Angular or React, and native represents desktop or mobile applications. Here:

* **Authorization code grant** was mainly developed for a web application where the client_id and client_secret are safely stored in the back-end part of the application.

* **Implicit code grant** was designed for user-agent applications that could not save client_secret in the code since it is directly propagated to the user in HTML. Earlier versions of this tutorial used it.

Currently, the **best practice for security reasons** in user-agent applications is to use the Authorization code grant + PKCE, described in [**RFC 7636**](https://tools.ietf.org/html/rfc7636). CyberRangeCZ Platform uses it: the Keycloak client created by the Helm chart has the standard flow with PKCE (`S256`) and the implicit flow turned off. The implicit flow is turned on only in the development mode of the chart (Helm value `crczp-keycloak.development`), which serves a local frontend.
