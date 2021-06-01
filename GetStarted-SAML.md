### How to integrate with KMD Identity based on SAML

Have a look at our [sample and test applications](SampleAndTestApps) for inspiration.
- Have a valid FOCES certificate from NETS. It will be used for signing and encryption purposes.
- Have an unique SAML EntityID/Relying Party identifier. The recommended standard for EntityID is https://saml.schemas.[PRODUCTNAME].[ORGANIZATION].dk/realm/[ORGANIZATION].[PRODUCTNAME].[ENVIRONMENT]
  - Examples:
    - https://saml.schemas.testproduct.kmd.dk/realm/kmd.testproduct.local
    - https://saml.schemas.testproduct.kmd.dk/realm/kmd.testproduct.dev
    - https://saml.schemas.testproduct.kmd.dk/realm/kmd.testproduct.prod
- Have an endpoint where the federation metadata for the application is available. Federation metadata is used by KMD Identity to configure the application correctly, validate signature and encrypt if necessary.
  - The metadata endpoint must be available from internet and the URL must not change. KMD Identity will update it's configuration once a day based on this metadata endpoint. KMD Identity will not be able to retrieve updated configuration if the URL is changed.
  - .NET applications can use [ITFoxtec SAML nuget packages](https://github.com/ITfoxtec/ITfoxtec.Identity.Saml2) to generate federation metadata. 
  - The metadata endpoint is usually available directly in the application integrating with KMD Identity. See MetadataController in the [sample and test applications](SampleAndTestApps) repository.
  - A metadata endpoint is also needed for local development. Generate the federation metadata XML file locally and make it publicly available. An Azure Storage Account can be used to host the application metadata file.
  - Ensure the proper contact persons are set in the metadata file.
  - An example of metadata endpoint from the KMD Identity SAML Test Application: https://test-saml-web.identity.kmd.dk/Metadata

Once the requirements from above are met, [contact KMD Identity](ContactKMDIdentity) team to get the application configured in KMD Identity. Remember to fill in the metadata endpoint in the service request when contacting KMD Identity team.