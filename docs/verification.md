# Verification

## Umbraco 19 RC preparation, 2026-11-12

Verified locally on Windows with an isolated .NET SDK 11.0.100 and .NET 8/10/11 runtimes. Each row completed solution restore, Release build including the test site, tests, pack and verification of the actual nupkg.

| Umbraco | Passed | Failed | Skipped | Package version |
| --- | --- | --- | --- | --- |
| 13 | 38 | 0 | 0 | 13.0.0 |
| 17 | 39 | 0 | 0 | 17.0.0 |
| 18 | 40 | 0 | 0 | 18.0.0 |
| 19 RC | 46 | 0 | 0 | 19.0.0-rc1 |

The v19 artifact targets net11.0 and requires Umbraco.Cms.Core [19.0.0-rc1,20.0.0). Negative artifact checks reject a missing icon and an incorrect dependency range. Both workflows pass actionlint 1.7.7. A separate static review found no actionable regressions.

New behavior evidence:

| Requirement | Evidence |
| --- | --- |
| SMTP availability without sending, including connection and authentication failure | AvailabilityChecksTransportWithoutSending |
| OAuth failure reports unavailable without connecting | AvailabilityReturnsFalseWhenTokenAcquisitionFails |
| Caller cancellation before and during connection propagates | AvailabilityHonorsCallerCancellation; AvailabilityPropagatesCancellationDuringConnect |
| Configured expiration applies to an omitted deadline on 18/19 | ConfiguredExpirationAppliesWhenDeadlineIsOmitted, confirmed failing on v19 without the guard change and passing with it |

Commands use `dotnet restore Umbraco.Community.SmtpOAuthMailSender.slnx --configfile NuGet.Config`, followed by solution `build -c Release --no-restore`, `test -c Release --no-build --no-restore`, package project `pack -c Release --no-restore -o artifacts` and `python scripts/verify-package.py PACKAGE VERSION`. Add `-p:UmbracoMajor=13`, `17` or `18` to each dotnet invocation for the older lines.

The v19 build reports NU1902/NU1903 for transitive System.Security.Cryptography.Pkcs 10.0.0 and SYSLIB0066 for the existing IStartupValidator test. These warnings remain unresolved. No protected configuration was read, no site or database was started, and no real tenant or SMTP server was contacted. Linux execution, actual delivery, NuGet publication and Marketplace ingestion were not verified locally.

## Earlier verification, 2026-10-30

Verified locally on Windows, 2026-10-30, using .NET SDK 10.0.401 and .NET 8/10 runtimes.

| Umbraco | Passed tests | Build and pack | Package version |
| --- | --- | --- | --- |
| 13 | 38 | Pass | 13.0.0 |
| 17 | 39 | Pass | 17.0.0 |
| 18 | 39 | Pass | 18.0.0 |

The package checker verified the actual nupkg identity, matching Umbraco major interval, target framework and included README, icon, notices, configuration schema and buildTransitive target. Negative artifact checks proved that missing icons and incorrect dependency ranges are rejected.

Configuration schemas and Marketplace metadata validate against their JSON schemas. The configuration schema rejects simultaneous secret and certificate authentication. GitHub Actions files pass actionlint 1.7.7. The two package icons were visually inspected.

## Behavior evidence

| Requirement | Evidence |
| --- | --- |
| Existing SMTP configuration and activation | BindsExistingSmtpSettings; AbsentSectionKeepsExistingSender; ComposerRegistersResolvableSenderWithoutOverridingOtherCredentials |
| Authentication and startup validation | MissingAuthenticationFailsValidation; StartupValidationRejectsMissingCredentials; CertificateCredentialLoadsFromConfiguredPfx; InvalidSettingsFailValidation |
| MIME fidelity and stream ownership | MimePreservesContentRecipientsAndAttachments; ExplicitFromWinsOverDefault; AttachmentReadLimitRejectsOversizedInputAndLeavesStreamOpen |
| Notifications and expiry | HandledNotificationSuppressesDelivery; ExpiredMessageDoesNotReachTransport for 17/18; CancellationInterruptsAnActiveAttachmentRead |
| Health Check without credential disclosure | ValidConfigurationAndTokenReportSuccess; AuthenticationFailureHidesSensitiveDetails; InvalidConfigurationReportsError; DisabledConfigurationReportsInfo |
| Transport | SmtpUsesXoauth2RequiredTlsAndPreservesMessage; SmtpAuthenticationFailurePropagates; SmtpSendFailurePropagatesAndDisposesConnection; FailedQuitDoesNotReportAnAcceptedMailAsFailed |

HTTP and SMTP boundaries use test doubles. Both test sites built successfully on all three majors. Both Umbraco 18 sites started and returned HTTP 200 for the installer and backoffice entry point. Interactive installation was not completed. No real Microsoft tenant, mailbox authorization, SMTP TLS handshake, authenticated backoffice UI or message delivery was exercised. CI defines Windows/Linux runs but has not run on GitHub yet. Health Check success confirms token acquisition, not send authorization. NuGet publication and Marketplace ingestion have not run.
