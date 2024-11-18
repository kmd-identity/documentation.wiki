Privileges is a claim that a user can get in the assertion, when authenticating in KMD Identity, using the NemLogin-3-Prod-Public IDP. <br> 
The privilege can then be used in your application to grant the user privileges: <br>
1) as a private person to do something on behalf of another citizen. This is called a Citizen Delegation Privilege, and the citizens CPR number is used as scope. It requires sign in with private NemLogin/MitID. <br>

2) as an employee to do something on behalf of a company. This is called Employee Privilege and uses the CVR number for scope. It requires the user to sign in in with NemLogin/MitID and choose the professional profile.  <br>

The privilege claim is called "https://data.gov.dk/model/core/eid/privilegesIntermediate". It is sent in base64 encoded format. <br>
Below is an example, which is from our [test user](https://github.com/kmd-identity/documentation/wiki/IdentityProvider-NemLogin3-TestUsers#testing-citizen-delegation-privileges): <br>

PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iVVRGLTgiPz48YnBwOlByaXZpbGVnZUxpc3QgeG1sbnM6eHNpPSJodHRwOi8vd3d3LnczLm9yZy8yMDAxL1hNTFNjaGVtYS1pbnN0YW5jZSIgeG1sbnM6YnBwPSJodHRwOi8vZGlnc3QuZGsvb2lvc2FtbC9iYXNpY19wcml2aWxlZ2VfcHJvZmlsZSI+PFByaXZpbGVnZUdyb3VwIFNjb3BlPSJ1cm46ZGs6Z292OnNhbWw6Y3ByTnVtYmVySWRlbnRpZmllcjoxNDEyNzQxMjczIj48UHJpdmlsZWdlPnVybjpkazprbWQ6cG46bmV4dXNib3JnZXJwb3J0YWw6ZnVsZG1hZ3Q8L1ByaXZpbGVnZT48L1ByaXZpbGVnZUdyb3VwPjwvYnBwOlByaXZpbGVnZUxpc3Q+

When decoded it is XML and looks like this: <br>
`<?xml version="1.0" encoding="UTF-8"?>` <br>
`<bpp:PrivilegeList`<br>
	`xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`<br>
	`xmlns:bpp="http://digst.dk/oiosaml/basic_privilege_profile">`<br>
	`<PrivilegeGroup Scope="urn:dk:gov:saml:cprNumberIdentifier:1412741273">`<br>
		`<Privilege>urn:dk:kmd:pn:nexusborgerportal:fuldmagt</Privilege>`<br>
	`</PrivilegeGroup>`<br>
`</bpp:PrivilegeList>`<br>

For more information regarding privileges see [this document](https://digst.dk/media/20999/oiosaml-basic-privilege-profile-1_2.pdf) from Digitaliseringsstyrelsen. <br>
Please note that the model used in KMD Identity is the Intermediate model. <br>

## Get started
To receive a privilege for your users [contact KMD Identity](Contact-KMD-Identity) and supply: 
- Either the client ID (OpenID) or relying party identifier (SAML) of your application
- Name of the privilege 
- If it is a new privilege also the type, citizen or employee
