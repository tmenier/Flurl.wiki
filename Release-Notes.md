## Flurl.Http 0.7.0
This release primarily addresses concerns with global config settings. Libraries and applications interacting with multiple APIs should avoid using global scope for these settings. They can now be set at the `FlurlClient` scope.
* BREAKING: `FlurlHttpConfigurationOptions` renamed to `FlurlHttpSettings`.
* BREAKING: `FlurlHttp.Configuration` renamed to `FlurlHttp.GlobalSettings`.
* BREAKING: `CapturedJsonContent` and `CapturedUrlEncodedContent` constructors take `string` instead of `object` (no longer responsible for serializing).
* BREAKING: `FlurlClient.AllowedHttpStatusRanges` removed (set via `FlurlClient.Settings`).
* NEW: All global settings available `FlurlHttp.Configure` now available via `FlurlClient.ConfigureClient` method (and `Url.ConfigureClient` and `string.ConfigureClient` extensions), and via `FlurlClient.Settings` property.
* NEW: `ISerializer` interface with default/swap-able implementations for `FlurlHttpSettings.JsonSerializer` and `FlurlHttpSettings.UrlEncodedSerializer`.
