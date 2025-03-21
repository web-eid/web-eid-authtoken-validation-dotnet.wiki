Starting in November 2025, Thales will replace IDEMIA as the producer of Estonia’s ID-cards. The trust services for the new Thales ID-cards will be provided by Zetes. Starting in March 2025, Thales test cards will be available to e-service providers for testing ID-card authentication and digital signing solutions.

To support Thales test ID-cards in an application that uses ID-card authentication with Web eID, you must add the `TestESTEID2025.crt` intermediate CA certificate to the list of trusted intermediate certificate authorities. The `TestESTEID2025.crt` certificate is available here: https://installer.id.ee/media/id2025/TestChain/.

In the Web eID ASP.NET example application, CA certificates are loaded from `.cer` files located in the profile-specific subdirectory of the [`Certificates` resource directory](https://github.com/web-eid/web-eid-asp-dotnet-example/tree/main/src/WebEid.AspNetCore.Example/Certificates). If your application loads certificates differently, make sure to include the certificate accordingly.

All trusted certificates, including the new one loaded from `TestESTEID2025.crt`, must be provided as arguments to [`AuthTokenValidatorBuilder().withTrustedCertificateAuthorities()`](https://github.com/web-eid/web-eid-authtoken-validation-dotnet?tab=readme-ov-file#5-configure-the-authentication-token-validator).

Here is the example application pull request that adds `TestESTEID2025.crt` to trusted certificates in the _dev_ profile: https://github.com/web-eid/web-eid-asp-dotnet-example/pull/31.  
Note that `TestESTEID2025.crt` was renamed to `TestESTEID2025.cer` in the pull request. 