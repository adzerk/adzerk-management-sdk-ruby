# CHANGELOG

## [0.33] - 2026-12-02

Updated `activesupport` from 7.0.10 to 8.1.4.1 in the development lockfile
(`Gemfile.lock`), which fixes 4 Dependabot alerts. The gem's runtime dependencies in
`adzerk.gemspec` don't change, so applications that use the gem still choose their own
`activesupport` version.

### Pull requests

- [MGMT-1361] Resolve Dependabot alerts (#83)

## [0.32] - 2026-11-27

Removed the `rest-client` dependency, which is no longer maintained upstream.
`create_creative` and `upload_creative` now use `Net::HTTP`, like other
requests in the SDK.

Behavior changes for `create_creative`, `upload_creative`, and
`creatives.create` when it is given an image:

- Errors are now raised in a manner consistent with other SDK requests. `RestClient` 
  exceptions (`RestClient::BadRequest` or `RestClient::ExceptionWithResponse`) are no longer
  returned and code that rescues these exception classes must change. 
- A `429 Too Many Requests` response is now retried with the same backoff as
  every other request. Previously `rest-client` raised on it, so the retry loop
  did not run.
- `create_creative` and `upload_creative` now return a `Net::HTTPResponse`
  instead of a `RestClient::Response`. Use `response.body` for the JSON, and
  note that `response.code` is now a String (`"200"`), not an Integer.
- The image is sent with a content type taken from its file extension
  (`.gif`, `.jpg`, `.jpeg`, `.png`), or `application/octet-stream` for any other
  extension. `rest-client` guessed it from a larger table of types.

### Pull requests

- [MGMT-1311] Update release process (#81, 6c0b570)
- Remove rest-client dependency in favor of Net::HTTP (#79, da688c4)

## [0.13] - 2017-10-19

Updated `activesupport` dependency from `~> 3.2` to `~> 5.1`.

## [0.12] - 2017-04-14

`upload_creative` now takes an optional `size_override` keyword argument that
will allow you to upload a creative image whose dimensions are different than
the ad type.

Thanks to [@wulftone][wulftone] for the PR!

## [0.11] - 2017-03-14

- Updated dependencies:
  - `json ~> 2.0` (was `>= 1.7.7`)
  - `rest-client` updated to `= 2.0.1` to (was `= 1.6.9`)

- Fixed a warning about the Content-Type being overridden to
  `application/x-www-form-urlencoded` when creating a creative.

## [0.9] - 2016-12-08

Up until now, the `create_report` function was using a deprecated Adzerk API
endpoint, /v1/report.

This release has a better implementation of `create_report` that uses the
/v1/report/queue asynchronous reporting API instead, polling with exponential
backoff and returning the report once it is retrieved.

The usage of `create_report` is effectively the same -- you should not need to
update any of your code, unless you want/need to add a timeout.

One key difference with this new implementation is that by default, there is no
timeout, and it will block indefinitely until the report comes back.

You may wish to add a timeout (in ms) as the second argument to `create_report`.
An error will be raised if the report does not come back within the timeout.

## [0.8] - 2016-08-25

`rest-client` dependency upgraded/pinned to 1.6.9.

## [0.7] - 2016-03-22

The Adzerk API Ruby gem now uses https by default.

## [0.6] - 2015-06-22

Updated tests to reflect the current state of the API.

## [0.5] - 2015-03-06

Updated tests to reflect the current state of the API.

Added SelectionAlgorithm to Priorities (defaults to 0).

## [0.4] - 2014-11-19

Reporting API methods updated to reflect how the reporting API works.

`create_report` creates a report which is only available at the time of the API
call, and could potentially timeout when asking for a huge amount of data.
Removed the `retrieve_reports` method, which was unsuccessfully attempting to
retrieve these (non-queued) reports.

`create_queued_report` creates a queued report, which will take at least a
couple seconds for the results to be available. This API call immediately
returns a JSON object with a single property `Id`, which represents the GUID of
the queued report. This `Id` will be available for 30 days.

`retrieve_queued_report` will poll for the result of a queued report, given the
`Id` of the queued report. If the report is not ready yet, the resulting JSON
object's `Status` property will be 1 ("in progress"). If the report is ready,
`Status` will be 2 ("complete") and `Result` will contain the requested report.

[wulftone]: https://github.com/wulftone
