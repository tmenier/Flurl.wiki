NOTE: This is supplemental to the release notes published on NuGet ([here](https://www.nuget.org/packages/Flurl/) and [here](https://www.nuget.org/packages/Flurl.Http/)). When a release contains breaking changes, or more changes than can be easily described in one line, those detail will be posted here, and the release note on NuGet will indicate such.

## Flurl 2.0
This release includes a major rewrite of parts of the core URL parser in support of a few new features and to address several issues and edge cases.
* NEW: Support for URL fragments (everything after `#`) via `Url.Fragment` and fluent `SetFragment(string)` and `RemoveFragment` methods on both `Url` and string. ([#29](https://github.com/tmenier/Flurl/issues/29))
* NEW: `QueryParamCollection` now inherits from `List<QueryParameter>` and therefore supports in-place sorting, etc. ([#78](https://github.com/tmenier/Flurl/issues/78))
* NEW: `SetQueryParam(string, string, bool)` overload with `isEncoded` argument that allows declaring the value to already be encoded, hence avoiding double-encoding. Related, if string passed to `Url` constructor has a query, it is assumed to be already encoded. ([#56](https://github.com/tmenier/Flurl/issues/56))
* NEW: Any `object` can be used with `AppendPathSegment(s)`, avoiding need for explicit string cast. ([#60](https://github.com/tmenier/Flurl/issues/60))
* Better preservation of order when multiple values of same name appear in query.
* BREAKING: `QueryParamCollection` no longer implements `IDictionary`. It still supports some of the same methods such as `ContainsKey` and `this[name]` getter/setter, but others didn't make since as the collection is more list-like than dictionary-like.
* BREAKING: `QueryParamCollection` no longer has a `Parse` method. Query parsing can only be done by creating a `Url` object and inspecting the `QueryParams` property.
* BREAKING: `string.IsUrl()` extension method replaced by `Url.IsValid(string)` static method and `Url.IsValid()` instance method.
* BREAKING: Support for Silverlight 5 and Windows Phone Silverlight 8.1 has been dropped due to a few quirks they caused and apparent lack of demand for them.

## Flurl.Http 0.9.0
This release addresses thread safety with a shared instance of FlurlClient ([#66](https://github.com/tmenier/Flurl/issues/66)).
* BREAKING: `FlurlClient.WithUrl` and `Url.WithClient` now return _new_ instances of `FlurlClient` with shared `HttpClient`, settings, etc. The specified `Url` will be set on the new instance only. [This test change](https://github.com/tmenier/Flurl/commit/30e7806b84452affab5cab22859abdd04a2b78f3#diff-e94cb25bad334c17c200c3b5cb9948f5L54) illustrates the breaking nature of this change.
* Bug fix related to targeting .NET 4.6.1 ([#74](https://github.com/tmenier/Flurl/issues/74), thanks @kroniak for the fix)

## Flurl.Http 0.7.0
This release primarily addresses concerns with global config settings. Libraries and applications interacting with multiple APIs should avoid using global scope for these settings. They can now be set at the `FlurlClient` scope.
* BREAKING: `FlurlHttpConfigurationOptions` renamed to `FlurlHttpSettings`.
* BREAKING: `FlurlHttp.Configuration` renamed to `FlurlHttp.GlobalSettings`.
* BREAKING: `CapturedJsonContent` and `CapturedUrlEncodedContent` constructors take `string` instead of `object` (no longer responsible for serializing).
* BREAKING: `FlurlClient.AllowedHttpStatusRanges` removed (set via `FlurlClient.Settings`).
* NEW: All global settings available `FlurlHttp.Configure` now available via `FlurlClient.ConfigureClient` method (and `Url.ConfigureClient` and `string.ConfigureClient` extensions), and via `FlurlClient.Settings` property.
* NEW: `ISerializer` interface with default/swap-able implementations for `FlurlHttpSettings.JsonSerializer` and `FlurlHttpSettings.UrlEncodedSerializer`.
