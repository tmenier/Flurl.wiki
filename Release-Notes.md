## Flurl.Http 0.7.0

* BREAKING: `FlurlHttpConfigurationOptions` renamed to `FlurlHttpSettings`.
* BREAKING: `FlurlHttp.Configuration` renamed to `FlurlHttp.GlobalSettings`.
* BREAKING: `CapturedJsonContent` and `CapturedUrlEncodedContent` constructors take `string` instead of `object` (no longer responsible for serializing).
* BREAKING: `FlurlClient.AllowedHttpStatusRanges` removed (set via `FlurlClient.Settings`).
* NEW: All global settings available `FlurlHttp.Configure` now available via `FlurlClient.ConfigureClient` (and `Url.ConfigureClient` and `string.ConfigureClient` extensions).
* NEW: `ISerializer` interface with default/swap-able implementations for `FlurlHttpSettings.JsonSerializer` and `FlurlHttpSettings.UrlEncodedSerializer`.
