## 2.0.0 - 2026-12-01
### Breaking Changes
* **`CreateOrUpdateProductsResponse`** — renamed from `CreateProductsResponse` and moved to `io.github.fastspring_ddiestra.dfs.types`; `UpdateProductsResponse` and `UpdateProductsResponseProductsItem` are removed with no replacement; update all imports and references.
* **`CancelSurveyResponse`** — renamed from `CancelSurveyReasonsResponse`; nested types renamed accordingly (`CancelSurveyReasonsResponseSubscription` → `CancelSurveyResponseSubscription`); `RetrieveCancelSurveyResponse`, `CancelSurveyRecordedResponse`, and related types removed; all `CancelSurveyClient.retrieve()` overloads now return `CancelSurveyResponse`.
* **`CancelSurveyResponse.getReasons()`** — now returns `Optional<List<CancelReason>>` instead of `List<CancelReason>`; callers must unwrap the `Optional` before iterating.
* **`TaxResultItem`** — renamed from `TaxResultItemSuccess`; `TaxResultItemsItem` union type and `TaxResultItemErrorError` removed; `TaxResultItemError.getError()` replaced by `getMessage()` returning `Optional<String>`; update all references and switch to `getMessage()`.
### Added
* **`CancelSurveyResponse.getCancelSurvey()`** — returns an `Optional<CancelSurveyRecord>` containing submitted cancel survey data.
* **`CreateOrUpdateProductsResponseProductsItem.getUpdatedId()`** — returns the product identifier when the action is `product.update`.
* **`TaxResultItem.getError()`** — exposes an optional `TaxResultItemError` payload for items that could not be evaluated during a tax preview.
* **`getError()` on success response types** — `AddCodesSuccessResponse`, `DeleteCodesSuccessResponse`, and `DeleteCouponSuccessResponse` now expose an optional error string and a new `ERROR` enum value (plus `visitError()`) on their respective `Result` types for HTTP 200 error payloads.
* **Sonatype Central publishing** — the build now supports signed artifact publication to Maven Central via the `sonatype-central-upload` plugin.

