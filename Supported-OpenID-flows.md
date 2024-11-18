## OpenID flows supported by KMD Identity

- **Authorization Code Flow**
  - [OAuth.net docs](https://oauth.net/2/grant-types/authorization-code/) & [MS docs](https://docs.microsoft.com/en-us/windows-server/identity/ad-fs/overview/ad-fs-openid-connect-oauth-flows-scenarios#authorization-code-grant-flow)
  - It is highly recommended to use **[PKCE](https://oauth.net/2/pkce/)** with Authorization Code Flow. KMD Identity will eventually reject requests that do not use PKCE.
  - KMD Identity OpenID configuration url can be found [here](https://github.com/kmd-identity/documentation/wiki/OpenID-Get-started#kmd-identity-openid-configuration).

- **Client Credential Flow**
  - [OAuth.net docs](https://oauth.net/2/grant-types/client-credentials/) & [Microsoft docs](https://docs.microsoft.com/en-us/windows-server/identity/ad-fs/overview/ad-fs-openid-connect-oauth-flows-scenarios#client-credentials-grant-flow)
  - KMD Identity OpenID configuration url can be found [here](https://github.com/kmd-identity/documentation/wiki/OpenID-Get-started#kmd-identity-openid-configuration).

- ~~**Implicit Flow**~~
  - [OAuth.net docs](https://oauth.net/2/grant-types/implicit/) - This flow is no longer considered secure and is not supported by KMD Identity.