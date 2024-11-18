This section of the wiki describes various services offered by KMD Identity that go beyond authentication.

* [Custom Claims](Custom-Claims) - A way of adding claims to the token issued by KMD Identity using an API you provide.

* [FlowId](FlowId) - A way for Service Providers to provide a query string parameter called FlowId during log-in. The value of FlowId is added to the token issued by KMD Identity and also provided when KMD Identity calls the [Custom Claims](Custom-Claims) endpoint of the application.

* [LegacyIntegration](Migration-from-NemAdgangProxy-and-Nemadgang1-to-LegacyIntegration) - A proxy for NemAdgang1 clients to be able to integrate with KMD Identity.

* [Test IdP](Test-IdP) - An Identity Provider that Service Providers can use to perform various tests of their SAML Service Provider implementation.