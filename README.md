# Umbraco.Community.SmtpOAuthMailSender

![Package icon](icon.png)

SMTP OAuth delivery for Umbraco IEmailSender. See [installation and configuration](docs/nuget-readme.md) and the [Marketplace guide](umbraco-marketplace-readme.md).

## Repository layout

- src/Umbraco.Community.SmtpOAuthMailSender: sender, typed options, composer and Health Check.
- tests: message fidelity, configuration, transport and Health Check tests.
- docs/nuget-readme.md: packed as README.md in NuGet.
- umbraco-marketplace.json and umbraco-marketplace-readme.md: Marketplace metadata and guide.
- appsettings-schema.Umbraco.Community.SmtpOAuthMailSender.json and buildTransitive: editor configuration help.
- icon.svg, icon.png and THIRD-PARTY-NOTICES.txt: Tabler mail-bolt and attribution.

## Local test site

[examples/TestSite](examples/TestSite/README.md) hosts a real Umbraco site with local SQLite and a project reference to this package. It follows the selected Umbraco major and uses user secrets for real mailbox configuration.

## Build and verify

Use the .NET 11 SDK, with the .NET 10 runtime for the 17/18 lines and the .NET 8 runtime for the 13 line. Run from the repository root:

```sh
dotnet restore Umbraco.Community.SmtpOAuthMailSender.slnx --configfile NuGet.Config
dotnet test Umbraco.Community.SmtpOAuthMailSender.slnx -c Release --no-restore
dotnet pack src/Umbraco.Community.SmtpOAuthMailSender/Umbraco.Community.SmtpOAuthMailSender.csproj -c Release --no-restore -o artifacts
python scripts/verify-package.py artifacts/Umbraco.Community.SmtpOAuthMailSender.19.0.0-rc1.nupkg 19.0.0-rc1
```

Tests use fake credentials and HTTP/SMTP boundaries; they do not require or contact a Microsoft tenant. Run a real acceptance send in the target environment before production rollout. Never check credentials into fixtures.

## Version lines and release

main targets Umbraco 19 RC, v18/main targets 18, v17/main targets 17 and v13/main targets 13. Each branch uses the same package ID, version major and a bounded Umbraco dependency interval. The UmbracoMajor MSBuild property also permits local matrix verification from one checkout.

CI checks all four majors on Windows and Linux. Before publishing, create a GitHub environment named release with NUGET_USER set to the NuGet owner's account name. Configure NuGet trusted publishing for owner skttl, repository umbraco-smtp-oauth-mail-sender, workflow publish.yml, environment release. No long-lived NuGet API key is stored.

Tag the relevant branch with v13.0.0, v17.0.0, v18.0.0 or v19.0.0-rc1. The workflow verifies branch ancestry, declared branch major, tests, package identity, dependency range and included assets before using GitHub OIDC to publish. Do not reuse a version NuGet has accepted.

The v19 line requires prerelease tags while it depends on the RC. Before publishing a stable v19 release, raise the dependency lower bound to 19.0.0, remove the prerelease default and release guard, and update package verification.

No repository, remote or release tag is created by installing this package. [Design](docs/design.md) records the implementation scope.

## License

[MIT](LICENSE). Adapted Tabler mail-bolt icon by Paweł Kuna; see [third-party notice](THIRD-PARTY-NOTICES.txt).
