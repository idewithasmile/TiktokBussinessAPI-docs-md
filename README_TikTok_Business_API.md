# TikTok Business API V1.3

## Overview

No collection description provided.

## Table of Contents

- [Files](#files)
  - [File upload](#files-file-upload)
  - [File transfer upload](#files-file-transfer-upload)
  - [File finish upload](#files-file-finish-upload)
  - [File temporarily upload](#files-file-temporarily-upload)
- [Spark Ads](#spark-ads)
  - [TT Video List](#spark-ads-tt-video-list)
  - [TT Video Info](#spark-ads-tt-video-info)
  - [TT Video authorize](#spark-ads-tt-video-authorize)
  - [TT Video unbind](#spark-ads-tt-video-unbind)
- [Playable ads](#playable-ads)
  - [Playable Get](#playable-ads-playable-get)
  - [Playable Validate](#playable-ads-playable-validate)
  - [Playable Upload](#playable-ads-playable-upload)
  - [Playable Save](#playable-ads-playable-save)
  - [Playable Delete](#playable-ads-playable-delete)
- [Page](#page)
  - [Page Get](#page-page-get)
- [Terms & Tools](#terms-tools)
  - [Tool Language](#terms-tools-tool-language)
  - [Action Category](#terms-tools-action-category)
  - [Tool Device Model](#terms-tools-tool-device-model)
  - [Tool Language](#terms-tools-tool-language-2)
  - [Tool Interest Category](#terms-tools-tool-interest-category)
  - [Regions](#terms-tools-regions)
  - [Interest keyword recommend](#terms-tools-interest-keyword-recommend)
  - [Interest keyword get](#terms-tools-interest-keyword-get)
  - [Tool OS version](#terms-tools-tool-os-version)
  - [Tool Timezone](#terms-tools-tool-timezone)
  - [Tool open url](#terms-tools-tool-open-url)
  - [Tool brand safety partner](#terms-tools-tool-brand-safety-partner)
  - [Tool Carrier](#terms-tools-tool-carrier)
  - [Term get](#terms-tools-term-get)
  - [Catalog Get](#terms-tools-catalog-get)
  - [Term check](#terms-tools-term-check)
  - [Term confirm](#terms-tools-term-confirm)
  - [Tool hashtag get](#terms-tools-tool-hashtag-get)
  - [Tool Bid recommend](#terms-tools-tool-bid-recommend)
  - [Tool Target Tags recommend](#terms-tools-tool-target-tags-recommend)
  - [Tool Hashtag Recommend](#terms-tools-tool-hashtag-recommend)
  - [Tool Diagnosis adopt](#terms-tools-tool-diagnosis-adopt)
  - [Tool Targeting Search](#terms-tools-tool-targeting-search)
- [Creative Tools](#creative-tools)
  - [Get Images and assets first](#creative-tools-get-images-and-assets-first)
  - [Image Tailor](#creative-tools-image-tailor)
  - [Creative Reports](#creative-tools-creative-reports)
  - [Tag Reports](#creative-tools-tag-reports)
  - [Smart text generate](#creative-tools-smart-text-generate)
  - [Smart text feedback](#creative-tools-smart-text-feedback)
  - [Video Soundtrack](#creative-tools-video-soundtrack)
  - [Quick Optimization](#creative-tools-quick-optimization)
  - [Smart Video create](#creative-tools-smart-video-create)
  - [Portfolio Create](#creative-tools-portfolio-create)
  - [Portfolio create premium badge](#creative-tools-portfolio-create-premium-badge)
  - [Portfolio get](#creative-tools-portfolio-get)
  - [Portfolio get premium badge](#creative-tools-portfolio-get-premium-badge)
  - [Creative status get](#creative-tools-creative-status-get)
  - [Asset share](#creative-tools-asset-share)
  - [Creative fatigue detect](#creative-tools-creative-fatigue-detect)
  - [CTA recommend](#creative-tools-cta-recommend)
- [Insights Reports + Billing Group](#insights-reports-billing-group)
  - [Billing group get](#insights-reports-billing-group-billing-group-get)
  - [Billing group update](#insights-reports-billing-group-billing-group-update)
  - [Ad benchmark get](#insights-reports-billing-group-ad-benchmark-get)
  - [Video Performance](#insights-reports-billing-group-video-performance)
  - [Get Ads](#insights-reports-billing-group-get-ads)
  - [Billing group create](#insights-reports-billing-group-billing-group-create)
  - [Billing Group Advertiser list](#insights-reports-billing-group-billing-group-advertiser-list)
  - [Video Perf Get](#insights-reports-billing-group-video-perf-get)
- [BC invoice](#bc-invoice)
  - [BC Invoice get](#bc-invoice-bc-invoice-get)
  - [BC Invoice Unpaid get](#bc-invoice-bc-invoice-unpaid-get)
  - [BC Invoice download](#bc-invoice-bc-invoice-download)
  - [BC invoice task list](#bc-invoice-bc-invoice-task-list)
  - [BC invoice task create](#bc-invoice-bc-invoice-task-create)
  - [BC Invoice task get](#bc-invoice-bc-invoice-task-get)
- [Leads](#leads)
  - [Create mock lead](#leads-create-mock-lead)
  - [Get mock lead](#leads-get-mock-lead)
  - [Delete mock lead](#leads-delete-mock-lead)
  - [Create lead download task](#leads-create-lead-download-task)
  - [Download leads](#leads-download-leads)
  - [Transfer page library](#leads-transfer-page-library)
  - [Get page library](#leads-get-page-library)
  - [Get instant page fields](#leads-get-instant-page-fields)
- [Reporting](#reporting)
  - [Sync Report](#reporting-sync-report)
    - [Run a synchronous report](#reporting-sync-report-run-a-synchronous-report)
  - [Async Report](#reporting-async-report)
    - [Create an asynchronous report task](#reporting-async-report-create-an-asynchronous-report-task)
    - [Get asynchronous task status](#reporting-async-report-get-asynchronous-task-status)
    - [Download asynchronous report data](#reporting-async-report-download-asynchronous-report-data)
- [Business Account](#business-account)
  - [Business user get](#business-account-business-user-get)
  - [Business video list](#business-account-business-video-list)
  - [Business comment list](#business-account-business-comment-list)
  - [Business comment reply](#business-account-business-comment-reply)
  - [Business comment create](#business-account-business-comment-create)
  - [Business comment reply create](#business-account-business-comment-reply-create)
  - [Business comment delete](#business-account-business-comment-delete)
  - [Business comment like](#business-account-business-comment-like)
  - [Business comment hide](#business-account-business-comment-hide)
  - [Business comment pin](#business-account-business-comment-pin)
  - [Business video publish](#business-account-business-video-publish)
- [Ad Comments](#ad-comments)
  - [Comment Task Export V1.3](#ad-comments-comment-task-export-v1-3)
  - [Comment Task Check V1.3](#ad-comments-comment-task-check-v1-3)
  - [Comment Task Create V1.3](#ad-comments-comment-task-create-v1-3)
  - [Comment Delete V1.3](#ad-comments-comment-delete-v1-3)
  - [Comment Top V1.3](#ad-comments-comment-top-v1-3)
  - [Comment Pin V1.3](#ad-comments-comment-pin-v1-3)
  - [Comment Post V1.3](#ad-comments-comment-post-v1-3)
  - [Comment Status Update V1.3](#ad-comments-comment-status-update-v1-3)
  - [Comment Reference V1.3](#ad-comments-comment-reference-v1-3)
  - [Comment List V1.3](#ad-comments-comment-list-v1-3)
- [Subscription](#subscription)
  - [Subscribe V1.3](#subscription-subscribe-v1-3)
  - [Unsubscribe V1.3](#subscription-unsubscribe-v1-3)
  - [Get Subscriptions V1.3](#subscription-get-subscriptions-v1-3)
- [ACO](#aco)
  - [ACO get](#aco-aco-get)
  - [ACO update](#aco-aco-update)
  - [ACO create](#aco-aco-create)
  - [ACO material update](#aco-aco-material-update)
- [Reach and Frequency](#reach-and-frequency)
  - [RF inventory estimate](#reach-and-frequency-rf-inventory-estimate)
  - [RF delivery timezone](#reach-and-frequency-rf-delivery-timezone)
  - [RF Order cancel](#reach-and-frequency-rf-order-cancel)
  - [Adgroup RF Update](#reach-and-frequency-adgroup-rf-update)
  - [Adgroup RF create](#reach-and-frequency-adgroup-rf-create)
  - [RF Estimated info](#reach-and-frequency-rf-estimated-info)
  - [RF contract query](#reach-and-frequency-rf-contract-query)
- [Ads](#ads)
  - [Ad Status Update](#ads-ad-status-update)
  - [Campaign Create](#ads-campaign-create)
  - [Campaign Get](#ads-campaign-get)
  - [Campaign Update](#ads-campaign-update)
  - [Ad Group Create](#ads-ad-group-create)
  - [Ad Group Update](#ads-ad-group-update)
  - [Ad Group Get](#ads-ad-group-get)
  - [Ad Create](#ads-ad-create)
  - [Ad Update](#ads-ad-update)
  - [Ad Get](#ads-ad-get)
- [Changelog](#changelog)
  - [Task Create](#changelog-task-create)
  - [Task check](#changelog-task-check)
  - [Task download](#changelog-task-download)
- [Identity](#identity)
  - [Identity create](#identity-identity-create)
  - [Identity get](#identity-identity-get)
  - [Identity Video](#identity-identity-video)
  - [Identity Music Authorization](#identity-identity-music-authorization)
  - [Identity Video Info](#identity-identity-video-info)
  - [Identity info](#identity-identity-info)
  - [Identity delete](#identity-identity-delete)
- [Creator Marketplace](#creator-marketplace)
  - [TCM campaign create](#creator-marketplace-tcm-campaign-create)
  - [TCM similar creators](#creator-marketplace-tcm-similar-creators)
  - [TCM spark ad status get](#creator-marketplace-tcm-spark-ad-status-get)
  - [TCM spark ad apply](#creator-marketplace-tcm-spark-ad-apply)
  - [TCM video audit status update](#creator-marketplace-tcm-video-audit-status-update)
  - [TCM video audit status](#creator-marketplace-tcm-video-audit-status)
  - [TCM campaign get](#creator-marketplace-tcm-campaign-get)
  - [TCM order create](#creator-marketplace-tcm-order-create)
  - [TCM order update](#creator-marketplace-tcm-order-update)
  - [TCM campaign Creator Update](#creator-marketplace-tcm-campaign-creator-update)
  - [TCM order get](#creator-marketplace-tcm-order-get)
  - [TCM reports Get](#creator-marketplace-tcm-reports-get)
  - [TCM creator discover](#creator-marketplace-tcm-creator-discover)
  - [TCM campaign code create](#creator-marketplace-tcm-campaign-code-create)
  - [TCM campaign delete](#creator-marketplace-tcm-campaign-delete)
  - [TCM Creator authorized](#creator-marketplace-tcm-creator-authorized)
  - [TCM Creator invite](#creator-marketplace-tcm-creator-invite)
  - [TCM Creator status get](#creator-marketplace-tcm-creator-status-get)
  - [TCM Creator public insights](#creator-marketplace-tcm-creator-public-insights)
  - [TCM Creator public video insights](#creator-marketplace-tcm-creator-public-video-insights)
  - [TCM Creator authorized video list](#creator-marketplace-tcm-creator-authorized-video-list)
- [BC payments](#bc-payments)
  - [Advertiser Balance Get](#bc-payments-advertiser-balance-get)
  - [Advertiser Transaction Get](#bc-payments-advertiser-transaction-get)
  - [BC Balance Get](#bc-payments-bc-balance-get)
  - [Bc Transfer](#bc-payments-bc-transfer)
  - [BC Transaction Get](#bc-payments-bc-transaction-get)
- [Ad Review](#ad-review)
  - [Adgroup review](#ad-review-adgroup-review)
  - [Adgroup Review Info](#ad-review-adgroup-review-info)
  - [Adgroup Appeal](#ad-review-adgroup-appeal)
- [Ad Groups](#ad-groups)
  - [Adgroup Update](#ad-groups-adgroup-update)
  - [Adgroup Update Status](#ad-groups-adgroup-update-status)
  - [Adgroup Update Budget](#ad-groups-adgroup-update-budget)
  - [Ad Audience Size Estimate](#ad-groups-ad-audience-size-estimate)
  - [Adgroup Create](#ad-groups-adgroup-create)
  - [Adgroup Get](#ad-groups-adgroup-get)
  - [Adgroup Quota](#ad-groups-adgroup-quota)
- [Campaign](#campaign)
  - [Status update](#campaign-status-update)
  - [Quota Get](#campaign-quota-get)
  - [Campaign update](#campaign-campaign-update)
  - [Campaign create](#campaign-campaign-create)
  - [Campaign get](#campaign-campaign-get)
  - [Campaign status update](#campaign-campaign-status-update)
  - [Quota Info](#campaign-quota-info)
- [Events](#events)
  - [Pixel Create](#events-pixel-create)
  - [Pixel Get](#events-pixel-get)
  - [Pixel Update](#events-pixel-update)
  - [Pixel event create](#events-pixel-event-create)
  - [Pixel event delete](#events-pixel-event-delete)
  - [Pixel event update](#events-pixel-event-update)
  - [Pixel stats](#events-pixel-stats)
  - [Pixel instant page event](#events-pixel-instant-page-event)
  - [List App](#events-list-app)
  - [App Info](#events-app-info)
  - [Create App](#events-create-app)
  - [Update App](#events-update-app)
  - [App external action](#events-app-external-action)
  - [App optimization event retargeting](#events-app-optimization-event-retargeting)
  - [AppEvent Track](#events-appevent-track)
  - [AppEvent Batch](#events-appevent-batch)
  - [Pixel Events Track prod](#events-pixel-events-track-prod)
  - [Pixel Events Batch prod](#events-pixel-events-batch-prod)
- [Creative Insight](#creative-insight)
  - [Audit Machine audit](#creative-insight-audit-machine-audit)
- [Automated rules](#automated-rules)
  - [Optimizer rule result get](#automated-rules-optimizer-rule-result-get)
  - [Optimizer rule result list](#automated-rules-optimizer-rule-result-list)
  - [Optimizer rule batch bind](#automated-rules-optimizer-rule-batch-bind)
  - [Optimizer rule update status](#automated-rules-optimizer-rule-update-status)
  - [Optimizer rule update](#automated-rules-optimizer-rule-update)
  - [Optimizer rule create](#automated-rules-optimizer-rule-create)
  - [Optimizer rule get](#automated-rules-optimizer-rule-get)
  - [Optimizer rule list](#automated-rules-optimizer-rule-list)
- [Catalog](#catalog)
  - [Video package](#catalog-video-package)
    - [Catalog video package create](#catalog-video-package-catalog-video-package-create)
    - [Catalog video package get](#catalog-video-package-catalog-video-package-get)
    - [Catalog video package audit](#catalog-video-package-catalog-video-package-audit)
  - [Catalog Feed](#catalog-catalog-feed)
    - [Catalog feed get](#catalog-catalog-feed-catalog-feed-get)
    - [Catalog location currency get](#catalog-catalog-feed-catalog-location-currency-get)
    - [Catalog feed log](#catalog-catalog-feed-catalog-feed-log)
    - [Catalog feed create](#catalog-catalog-feed-catalog-feed-create)
    - [Catalog feed update](#catalog-catalog-feed-catalog-feed-update)
    - [Catalog feed delete](#catalog-catalog-feed-catalog-feed-delete)
    - [Catalog feed switch](#catalog-catalog-feed-catalog-feed-switch)
  - [Catalog capitalize](#catalog-catalog-capitalize)
  - [Catalog create](#catalog-catalog-create)
  - [Catalog update](#catalog-catalog-update)
  - [Catalog delete](#catalog-catalog-delete)
  - [Catalog get](#catalog-catalog-get)
  - [Catalog product get](#catalog-catalog-product-get)
  - [Catalog product log](#catalog-catalog-product-log)
  - [Catalog lexicon get](#catalog-catalog-lexicon-get)
  - [Catalog available country get](#catalog-catalog-available-country-get)
  - [Catalog product upload](#catalog-catalog-product-upload)
  - [Catalog product update](#catalog-catalog-product-update)
  - [Catalog product delete](#catalog-catalog-product-delete)
  - [Catalog set get](#catalog-catalog-set-get)
  - [Catalog set product get](#catalog-catalog-set-product-get)
  - [Catalog set create](#catalog-catalog-set-create)
  - [Catalog set update](#catalog-catalog-set-update)
  - [Catalog set delete](#catalog-catalog-set-delete)
  - [Catalog video package get](#catalog-catalog-video-package-get)
  - [Catalog eventsource bind get](#catalog-catalog-eventsource-bind-get)
  - [Catalog eventsource unbind](#catalog-catalog-eventsource-unbind)
  - [Catalog template preview create](#catalog-catalog-template-preview-create)
  - [Catalogoverview](#catalog-catalogoverview)
- [Authentication](#authentication)
  - [/oauth2/access_token/](#authentication-oauth2-access-token)
  - [/oauth2/revoke_token/](#authentication-oauth2-revoke-token)
  - [/tt_user/oauth2/token/](#authentication-tt-user-oauth2-token)
  - [/tt_user/oauth2/refresh_token/](#authentication-tt-user-oauth2-refresh-token)
  - [/oauth/token/](#authentication-oauth-token)
  - [/oauth2/creator_token/](#authentication-oauth2-creator-token)
  - [/user/info](#authentication-user-info)
  - [/oauth2/advertiser/get/](#authentication-oauth2-advertiser-get)
  - [/oauth2/creator/get/](#authentication-oauth2-creator-get)
  - [/oauth2/revoke_token/](#authentication-oauth2-revoke-token-2)
- [Dynamic Scene](#dynamic-scene)
  - [/dynamic_scene/material/submit/](#dynamic-scene-dynamic-scene-material-submit)
  - [Dynamic scene task create](#dynamic-scene-dynamic-scene-task-create)
  - [Dynamic scene task get](#dynamic-scene-dynamic-scene-task-get)
  - [Dynamic scene get](#dynamic-scene-dynamic-scene-get)
  - [Dynamic scene report get](#dynamic-scene-dynamic-scene-report-get)
  - [Video fix task create](#dynamic-scene-video-fix-task-create)
  - [Video fix task get](#dynamic-scene-video-fix-task-get)
- [TikTok Store](#tiktok-store)
  - [Create Store](#tiktok-store-create-store)
  - [Get Product in Store](#tiktok-store-get-product-in-store)
  - [Get Stores](#tiktok-store-get-stores)
  - [Create Store for Trusted Partner](#tiktok-store-create-store-for-trusted-partner)
  - [Bind Store to Catalog](#tiktok-store-bind-store-to-catalog)
  - [Manage Storefront](#tiktok-store-manage-storefront)
- [Segment API](#segment-api)
  - [Segment Audience](#segment-api-segment-audience)
  - [Segment Mapping](#segment-api-segment-mapping)
- [Audience](#audience)
  - [Dmp rule based audience create](#audience-dmp-rule-based-audience-create)
  - [Dmp audience create](#audience-dmp-audience-create)
  - [Dmp audience delete](#audience-dmp-audience-delete)
  - [Dmp file upload](#audience-dmp-file-upload)
  - [Dmp get](#audience-dmp-get)
  - [Dmp list](#audience-dmp-list)
  - [Dmp lookalike create](#audience-dmp-lookalike-create)
  - [Dmp audience update](#audience-dmp-audience-update)
  - [Dmp share](#audience-dmp-share)
  - [Dmp share log](#audience-dmp-share-log)
  - [Dmp share cancel](#audience-dmp-share-cancel)
- [Pangle](#pangle)
  - [Pangle get](#pangle-pangle-get)
  - [Pangle campaign get](#pangle-pangle-campaign-get)
  - [Pangle Update](#pangle-pangle-update)
  - [Pangle Campaign Update](#pangle-pangle-campaign-update)
  - [Pangle flow get](#pangle-pangle-flow-get)
- [File Image](#file-image)
  - [File image info](#file-image-file-image-info)
  - [File image ad search](#file-image-file-image-ad-search)
  - [File image ad upload](#file-image-file-image-ad-upload)
  - [File image ad update](#file-image-file-image-ad-update)
- [File Music](#file-music)
  - [File music get](#file-music-file-music-get)
  - [File music upload](#file-music-file-music-upload)
- [File Video](#file-video)
  - [File Video upload](#file-video-file-video-upload)
  - [File video ad search](#file-video-file-video-ad-search)
  - [File video update](#file-video-file-video-update)
  - [File video suggestcover](#file-video-file-video-suggestcover)
- [Ad Comments Blocked words](#ad-comments-blocked-words)
  - [Blockedword Create](#ad-comments-blocked-words-blockedword-create)
  - [Blockedword Delete](#ad-comments-blocked-words-blockedword-delete)
  - [Blockedword Check](#ad-comments-blocked-words-blockedword-check)
  - [Blockedword List](#ad-comments-blocked-words-blockedword-list)
  - [Blockedword Task Check](#ad-comments-blocked-words-blockedword-task-check)
  - [Blockedword Task Create](#ad-comments-blocked-words-blockedword-task-create)
  - [Blockedword Update](#ad-comments-blocked-words-blockedword-update)
  - [Blockedword Download](#ad-comments-blocked-words-blockedword-download)
- [BC admininstration](#bc-admininstration)
  - [BC Get](#bc-admininstration-bc-get)
  - [Bc image upload](#bc-admininstration-bc-image-upload)
  - [BC get](#bc-admininstration-bc-get-2)
  - [Advertiser Update](#bc-admininstration-advertiser-update)
- [BC assets](#bc-assets)
  - [BC Pixel link update](#bc-assets-bc-pixel-link-update)
  - [BC Pixel Link Get](#bc-assets-bc-pixel-link-get)
  - [BC Pixel Transfer](#bc-assets-bc-pixel-transfer)
  - [BC pixel get](#bc-assets-bc-pixel-get)
  - [BC asset admin get](#bc-assets-bc-asset-admin-get)
  - [BC Asset partner get](#bc-assets-bc-asset-partner-get)
  - [BC asset get](#bc-assets-bc-asset-get)
  - [BC Admin asset deletion](#bc-assets-bc-admin-asset-deletion)
  - [Asset Bind Quota](#bc-assets-asset-bind-quota)
- [BC members](#bc-members)
  - [BC Member Get](#bc-members-bc-member-get)
  - [BC Create](#bc-members-bc-create)
  - [BC Asset Member Get](#bc-members-bc-asset-member-get)
  - [BC Member invite](#bc-members-bc-member-invite)
  - [BC member get](#bc-members-bc-member-get-2)
  - [BC member update](#bc-members-bc-member-update)
- [Ad Account](#ad-account)
  - [Advertiser info](#ad-account-advertiser-info)
- [BC Partner](#bc-partner)
  - [BC partner get](#bc-partner-bc-partner-get)
  - [Partner asset delete](#bc-partner-partner-asset-delete)
  - [BC partner add](#bc-partner-bc-partner-add)
  - [BC partner delete](#bc-partner-bc-partner-delete)
  - [BC asset assign](#bc-partner-bc-asset-assign)
  - [Asset unassign](#bc-partner-asset-unassign)
  - [BC partner asset](#bc-partner-bc-partner-asset)
- [Smart Performance Campaign](#smart-performance-campaign)
  - [Campaign Spc Get](#smart-performance-campaign-campaign-spc-get)
  - [Campaign Spc create](#smart-performance-campaign-campaign-spc-create)
  - [Campaign Spc update](#smart-performance-campaign-campaign-spc-update)
- [Ad Diagnosis](#ad-diagnosis)
  - [Tool Diagnosis get](#ad-diagnosis-tool-diagnosis-get)

<a id="files"></a>
## Files

<a id="files-file-upload"></a>
### File upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/file/start/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id":{{advertiser_id}},
    "size": {{size}},
    "content_type": "video",
    "name": {{name}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/file/start/upload/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id":{{advertiser_id}},
    "size": {{size}},
    "content_type": "video",
    "name": {{name}}
}'
```
---

<a id="files-file-transfer-upload"></a>
### File transfer upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/file/transfer/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `multipart/form-data` | Yes |
##### Request Body

| Field | Type | Required | Description | Value |
|---|---|---|---|---|
| `advertiser_id` | `text` | Yes |  | `{{advertiser_id}}` |
| `upload_id` | `text` | Yes |  | `{{upload_id}}` |
| `signature` | `text` | Yes |  | `{{file_signature}}` |
| `start_offset` | `text` | Yes |  | `{{offset}}` |
| `file` | `file` | Yes |  | `` |
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/file/transfer/upload/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: multipart/form-data"
```
---

<a id="files-file-finish-upload"></a>
### File finish upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/file/finish/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "upload_id": {{upload_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/file/finish/upload/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "upload_id": {{upload_id}}
}'
```
---

<a id="files-file-temporarily-upload"></a>
### File temporarily upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/file/temporarily/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

| Field | Type | Required | Description | Value |
|---|---|---|---|---|
| `advertiser_id` | `text` | Yes |  | `{{advertiser_id}}` |
| `upload_type` | `text` | Yes |  | `FILE` |
| `content_type` | `text` | Yes |  | `image` |
| `signature` | `text` | Yes |  | `{{file_signature}}` |
| `file` | `file` | Yes |  | `` |
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/file/temporarily/upload/" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="spark-ads"></a>
## Spark Ads

<a id="spark-ads-tt-video-list"></a>
### TT Video List

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tt_video/list/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tt_video/list/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="spark-ads-tt-video-info"></a>
### TT Video Info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tt_video/info/?auth_code={{auth_code}}&advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `auth_code` | `string` | Yes | Example: `{{auth_code}}` |
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tt_video/info/?auth_code={{auth_code}}&advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="spark-ads-tt-video-authorize"></a>
### TT Video authorize

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tt_video/authorize/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "auth_code": {{auth_code}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/tt_video/authorize/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "auth_code": {{auth_code}}
}'
```
---

<a id="spark-ads-tt-video-unbind"></a>
### TT Video unbind

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tt_video/unbind/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "item_id": {{item_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/tt_video/unbind/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "item_id": {{item_id}}
}'
```
---

<a id="playable-ads"></a>
## Playable ads

<a id="playable-ads-playable-get"></a>
### Playable Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/playable/get/?advertiser_id={{advertiser_id}}&playable_id={{playable_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `playable_id` | `string` | Yes | Example: `{{playable_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/playable/get/?advertiser_id={{advertiser_id}}&playable_id={{playable_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="playable-ads-playable-validate"></a>
### Playable Validate

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/playable/validate?advertiser_id={{advertiser_id}}&playable_id={{playable_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `playable_id` | `string` | Yes | Example: `{{playable_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/playable/validate?advertiser_id={{advertiser_id}}&playable_id={{playable_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="playable-ads-playable-upload"></a>
### Playable Upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/playable/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

| Field | Type | Required | Description | Value |
|---|---|---|---|---|
| `advertiser_id` | `text` | Yes |  | `{{advertiser_id}}` |
| `playable_package` | `file` | Yes |  | `` |
| `upload_type` | `text` | Yes |  | `UPLOAD_BY_FILE` |
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/playable/upload/" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="playable-ads-playable-save"></a>
### Playable Save

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/playable/save/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "playable_id": {{playable_id}},
    "playable_name": {{playable_name}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/playable/save/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "playable_id": {{playable_id}},
    "playable_name": {{playable_name}}
}'
```
---

<a id="playable-ads-playable-delete"></a>
### Playable Delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/playable/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "playable_id": {{playable_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/playable/delete/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "playable_id": {{playable_id}}
}'
```
---

<a id="page"></a>
## Page

<a id="page-page-get"></a>
### Page Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/page/get/?advertiser_id={{advertiser_id}}&update_time_range={"start":"2022-06-01 22:00:00","end":"2022-06-02 22:00:00"}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `update_time_range` | `string` | Yes | Example: `{"start":"2022-06-01 22:00:00","end":"2022-06-02 22:00:00"}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/page/get/?advertiser_id={{advertiser_id}}&update_time_range={\"start\":\"2022-06-01 22:00:00\",\"end\":\"2022-06-02 22:00:00\"}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools"></a>
## Terms & Tools

<a id="terms-tools-tool-language"></a>
### Tool Language

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/language/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/language/?advertiser_id={{advertiser_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-action-category"></a>
### Action Category

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/action_category/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/action_category/?advertiser_id={{advertiser_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-tool-device-model"></a>
### Tool Device Model

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/device_model/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/device_model/?advertiser_id={{advertiser_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-tool-language-2"></a>
### Tool Language

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/language/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/language/?advertiser_id={{advertiser_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-tool-interest-category"></a>
### Tool Interest Category

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/tool/interest_category/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/tool/interest_category/?advertiser_id={{advertiser_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-regions"></a>
### Regions

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/region/?advertiser_id={{advertiser_id}}&objective_type=APP_INSTALL&placements=["PLACEMENT_TIKTOK"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `objective_type` | `string` | Yes | Example: `APP_INSTALL` |
| `placements` | `string` | Yes | Example: `["PLACEMENT_TIKTOK"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/region/?advertiser_id={{advertiser_id}}&objective_type=APP_INSTALL&placements=[\"PLACEMENT_TIKTOK\"]" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-interest-keyword-recommend"></a>
### Interest keyword recommend

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/interest_keyword/recommend/?advertiser_id={{advertiser_id}}&keyword=golf`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `keyword` | `string` | Yes | Example: `golf` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/interest_keyword/recommend/?advertiser_id={{advertiser_id}}&keyword=golf" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-interest-keyword-get"></a>
### Interest keyword get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/interest_keyword/get/?advertiser_id={{advertiser_id}}&keyword_query=[{"keyword_id": {{keyword}}}]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `keyword_query` | `string` | Yes | Example: `[{"keyword_id": {{keyword}}}]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/interest_keyword/get/?advertiser_id={{advertiser_id}}&keyword_query=[{\"keyword_id\": {{keyword}}}]" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-tool-os-version"></a>
### Tool OS version

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/os_version/?advertiser_id={{advertiser_id}}&os_type=IOS`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `os_type` | `string` | Yes | Example: `IOS` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/os_version/?advertiser_id={{advertiser_id}}&os_type=IOS" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-tool-timezone"></a>
### Tool Timezone

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/timezone/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/timezone/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-tool-open-url"></a>
### Tool open url

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/open_url/?advertiser_id={{advertiser_id}}&url={{url}}&url_type=USER_PROFILE`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `url` | `string` | Yes | Example: `{{url}}` |
| `url_type` | `string` | Yes | Example: `USER_PROFILE` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/open_url/?advertiser_id={{advertiser_id}}&url={{url}}&url_type=USER_PROFILE" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-tool-brand-safety-partner"></a>
### Tool brand safety partner

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/brand_safety/partner/authorize/status/?advertiser_id={{advertiser_id}}&partner={{partner}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `partner` | `string` | Yes | Example: `{{partner}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/brand_safety/partner/authorize/status/?advertiser_id={{advertiser_id}}&partner={{partner}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-tool-carrier"></a>
### Tool Carrier

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tool/carrier/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tool/carrier/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-term-get"></a>
### Term get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/term/get/?advertiser_id={{advertiser_id}}&term_type=LeadAds`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `term_type` | `string` | Yes | Example: `LeadAds` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/term/get/?advertiser_id={{advertiser_id}}&term_type=LeadAds" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-catalog-get"></a>
### Catalog Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/catalog/get/?bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/catalog/get/?bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-term-check"></a>
### Term check

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_apiv1.3/term/check/?advertiser_id={{advertiser_id}}&term_type=LeadAds`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `term_type` | `string` | Yes | Example: `LeadAds` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_apiv1.3/term/check/?advertiser_id={{advertiser_id}}&term_type=LeadAds" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-term-confirm"></a>
### Term confirm

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/term/confirm/?advertiser_id={{advertiser_id}}&term_type=LeadAds`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `term_type` | `string` | Yes | Example: `LeadAds` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/term/confirm/?advertiser_id={{advertiser_id}}&term_type=LeadAds" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="terms-tools-tool-hashtag-get"></a>
### Tool hashtag get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tool/hashtag/get/?advertiser_id={{advertiser_id}}&keyword_ids=[{{keyword_id}}]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `keyword_ids` | `string` | Yes | Example: `[{{keyword_id}}]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/tool/hashtag/get/?advertiser_id={{advertiser_id}}&keyword_ids=[{{keyword_id}}]" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="terms-tools-tool-bid-recommend"></a>
### Tool Bid recommend

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tool/bid/recommend/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "objective_type": "TRAFFIC",
    "location_ids": [
        {{location_id}}
    ],
    "campaign_id": "{{campaign_id}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/tool/bid/recommend/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "objective_type": "TRAFFIC",
    "location_ids": [
        {{location_id}}
    ],
    "campaign_id": "{{campaign_id}}"
}'
```
---

<a id="terms-tools-tool-target-tags-recommend"></a>
### Tool Target Tags recommend

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tool/target_tags/recommend/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "region_codes": [
        "JP"
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/tool/target_tags/recommend/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "region_codes": [
        "JP"
    ]
}'
```
---

<a id="terms-tools-tool-hashtag-recommend"></a>
### Tool Hashtag Recommend

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tool/hashtag/recommend/?keywords=["game"]&advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `keywords` | `string` | Yes | Example: `["game"]` |
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/tool/hashtag/recommend/?keywords=[\"game\"]&advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="terms-tools-tool-diagnosis-adopt"></a>
### Tool Diagnosis adopt

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tool/diagnosis/adopt/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "apply_items": [
        {
            "adgroup_id": "{{adgroup_id}}",
            "item_id": "{{item_id}}",
            "type": "SUGGEST_BUDGET",
            "initial_budget": 20.0,
            "adopted_budget": 125.0
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/tool/diagnosis/adopt/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "apply_items": [
        {
            "adgroup_id": "{{adgroup_id}}",
            "item_id": "{{item_id}}",
            "type": "SUGGEST_BUDGET",
            "initial_budget": 20.0,
            "adopted_budget": 125.0
        }
    ]
}'
```
---

<a id="terms-tools-tool-targeting-search"></a>
### Tool Targeting Search

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/targeting/search/?advertiser_id={{advertiser_id}}&targeting_type=INTEREST_AND_BEHAVIOR`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `targeting_type` | `string` | Yes | Example: `INTEREST_AND_BEHAVIOR` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/targeting/search/?advertiser_id={{advertiser_id}}&targeting_type=INTEREST_AND_BEHAVIOR" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools"></a>
## Creative Tools

<a id="creative-tools-get-images-and-assets-first"></a>
### Get Images and assets first

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/file/image/ad/search/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/file/image/ad/search/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-image-tailor"></a>
### Image Tailor

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/image/tailor/?advertiser_id={{advertiser_id}}&image_id={{image_id}}&width=550&height=720&edit_method=fix_size`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `image_id` | `string` | Yes | Example: `{{image_id}}` |
| `width` | `string` | Yes | Example: `550` |
| `height` | `string` | Yes | Example: `720` |
| `edit_method` | `string` | Yes | Example: `fix_size` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/creative/image/tailor/?advertiser_id={{advertiser_id}}&image_id={{image_id}}&width=550&height=720&edit_method=fix_size" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-creative-reports"></a>
### Creative Reports

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/report/get/?advertiser_id={{advertiser_id}}&material_type=IMAGE&lifetime=true&filtering={"page": 1, "page_size": 100}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `material_type` | `string` | Yes | Example: `IMAGE` |
| `lifetime` | `string` | Yes | Example: `true` |
| `filtering` | `string` | Yes | Example: `{"page": 1, "page_size": 100}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/creative/report/get/?advertiser_id={{advertiser_id}}&material_type=IMAGE&lifetime=true&filtering={\"page\": 1, \"page_size\": 100}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-tag-reports"></a>
### Tag Reports

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/tag_reports/get/?advertiser_id={{advertiser_id}}&material_type=IMAGE&lifetime=true&bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `material_type` | `string` | Yes | Example: `IMAGE` |
| `lifetime` | `string` | Yes | Example: `true` |
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/creative/tag_reports/get/?advertiser_id={{advertiser_id}}&material_type=IMAGE&lifetime=true&bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-smart-text-generate"></a>
### Smart text generate

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/smart_text/generate/?advertiser_id={{advertiser_id}}&adgroup_id={{adgroup_id}}&industry_id={{industry_id}}&keywords=["Make MAPI"]&language=EN`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `adgroup_id` | `string` | Yes | Example: `{{adgroup_id}}` |
| `industry_id` | `string` | Yes | Example: `{{industry_id}}` |
| `keywords` | `string` | Yes | Example: `["Make MAPI"]` |
| `language` | `string` | Yes | Example: `EN` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/creative/smart_text/generate/?advertiser_id={{advertiser_id}}&adgroup_id={{adgroup_id}}&industry_id={{industry_id}}&keywords=[\"Make MAPI\"]&language=EN" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-smart-text-feedback"></a>
### Smart text feedback

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/smart_text/feedback/?advertiser_id={{advertiser_id}}&adgroup_id={{adgroup_id}}&generated_text_id={{generate_text_id}}&selected_titles=[{"generated_title":"Make MAPI! GET FREE ITEMS NOW","final_title":"Make MAPI! GET FREE ITEMS NOW"}]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `adgroup_id` | `string` | Yes | Example: `{{adgroup_id}}` |
| `generated_text_id` | `string` | Yes | Example: `{{generate_text_id}}` |
| `selected_titles` | `string` | Yes | Example: `[{"generated_title":"Make MAPI! GET FREE ITEMS NOW","final_title":"Make MAPI! GET FREE ITEMS NOW"}]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/creative/smart_text/feedback/?advertiser_id={{advertiser_id}}&adgroup_id={{adgroup_id}}&generated_text_id={{generate_text_id}}&selected_titles=[{\"generated_title\":\"Make MAPI! GET FREE ITEMS NOW\",\"final_title\":\"Make MAPI! GET FREE ITEMS NOW\"}]" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-video-soundtrack"></a>
### Video Soundtrack

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/video_soundtrack/create/?advertiser_id={{advertiser_id}}&video_id={{video_id}}&music_ids={{music_ids}}&video_volume=0.5&music_volume=0.5&name_prefix=test_string&callback_info={{callback_info}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `video_id` | `string` | Yes | Example: `{{video_id}}` |
| `music_ids` | `string` | Yes | Example: `{{music_ids}}` |
| `video_volume` | `string` | Yes | Example: `0.5` |
| `music_volume` | `string` | Yes | Example: `0.5` |
| `name_prefix` | `string` | Yes | Example: `test_string` |
| `callback_info` | `string` | Yes | Example: `{{callback_info}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/creative/video_soundtrack/create/?advertiser_id={{advertiser_id}}&video_id={{video_id}}&music_ids={{music_ids}}&video_volume=0.5&music_volume=0.5&name_prefix=test_string&callback_info={{callback_info}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-quick-optimization"></a>
### Quick Optimization

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/quick_optimization/create/?advertiser_id={{advertiser_id}}&video_id={{video_id}}&callback_info={{callback_info}}&title=test_title&description=test_description`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `video_id` | `string` | Yes | Example: `{{video_id}}` |
| `callback_info` | `string` | Yes | Example: `{{callback_info}}` |
| `title` | `string` | Yes | Example: `test_title` |
| `description` | `string` | Yes | Example: `test_description` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/creative/quick_optimization/create/?advertiser_id={{advertiser_id}}&video_id={{video_id}}&callback_info={{callback_info}}&title=test_title&description=test_description" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-smart-video-create"></a>
### Smart Video create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/smart_video/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
        "advertiser_id": {{advertiser_id}},
        "style": "PEACEFUL",
        "layout": "VERTICAL",
        "videos": [
            {
                "video_id": {{video_id}},
                "start_time": 1,
                "end_time": 6
            }
        ],
        "images": [
            {
                "image_id": {{image_id}}
            }
        ],
        "text_list": [
            {
                "value": "1100",
                "tag": "original_price"
            },
            {
                "value": "150",
                "tag":"price"
            },
            {
                "value": "产品卖点测试1",
                "tag": "selling_points"
            },
            {
                "value": "产品卖点测试2",
                "tag": "selling_points"
            },

            {
                "value": "营销信息测试",
                "tag": "description"
            }
        ],
        "music_type": "RECOMMEND",
        "frame": [
            {
                "frame_type": "FINAL_FRAME",
                "material_type": "VIDEO",
                "video_id": {{video_id}}
            }
        ],
        "callback_info": {
            "callback_url": {{callback_url}},
            "callback_extra_info": {
                "info": "auto-test",
                "subject": "dvg"
            }
        }
}

```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/creative/smart_video/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
        "advertiser_id": {{advertiser_id}},
        "style": "PEACEFUL",
        "layout": "VERTICAL",
        "videos": [
            {
                "video_id": {{video_id}},
                "start_time": 1,
                "end_time": 6
            }
        ],
        "images": [
            {
                "image_id": {{image_id}}
            }
        ],
        "text_list": [
            {
                "value": "1100",
                "tag": "original_price"
            },
            {
                "value": "150",
                "tag":"price"
            },
            {
                "value": "产品卖点测试1",
                "tag": "selling_points"
            },
            {
                "value": "产品卖点测试2",
                "tag": "selling_points"
            },

            {
                "value": "营销信息测试",
                "tag": "description"
            }
        ],
        "music_type": "RECOMMEND",
        "frame": [
            {
                "frame_type": "FINAL_FRAME",
                "material_type": "VIDEO",
                "video_id": {{video_id}}
            }
        ],
        "callback_info": {
            "callback_url": {{callback_url}},
            "callback_extra_info": {
                "info": "auto-test",
                "subject": "dvg"
            }
        }
}
'
```
---

<a id="creative-tools-portfolio-create"></a>
### Portfolio Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/portfolio/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "creative_portfolio_type": "CTA",
    "portfolio_content": [
        {
            "asset_ids": [
                "{{asset_id}}",
                "{{asset_id}}"
            ],
            "asset_content": "Learn More"
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/creative/portfolio/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "creative_portfolio_type": "CTA",
    "portfolio_content": [
        {
            "asset_ids": [
                "{{asset_id}}",
                "{{asset_id}}"
            ],
            "asset_content": "Learn More"
        }
    ]
}'
```
---

<a id="creative-tools-portfolio-create-premium-badge"></a>
### Portfolio create premium badge

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/portfolio/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
        "advertiser_id" : {{advertiser_id}},
        "creative_portfolio_type": "PREMIUM_BADGE",
        "portfolio_content" : [
            {
                "asset_ids": [
                    {{asset_ids}}
                ],
                "asset_content": "learn_more",
                "badge_show_time": 4,
                "call_to_action_text": "learn_more",
                "badge_position": {
                    "position_x": 0.4,
                    "position_y": 0.4
                },
                "badge_image_info": {
                    "image_id": {{image_id}}
                }
            }
        ]
    }


```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/creative/portfolio/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
        "advertiser_id" : {{advertiser_id}},
        "creative_portfolio_type": "PREMIUM_BADGE",
        "portfolio_content" : [
            {
                "asset_ids": [
                    {{asset_ids}}
                ],
                "asset_content": "learn_more",
                "badge_show_time": 4,
                "call_to_action_text": "learn_more",
                "badge_position": {
                    "position_x": 0.4,
                    "position_y": 0.4
                },
                "badge_image_info": {
                    "image_id": {{image_id}}
                }
            }
        ]
    }

'
```
---

<a id="creative-tools-portfolio-get"></a>
### Portfolio get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/portfolio/get/?advertiser_id={{advertiser_id}}&creative_portfolio_id={{creative_portfolio_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `creative_portfolio_id` | `string` | Yes | Example: `{{creative_portfolio_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/creative/portfolio/get/?advertiser_id={{advertiser_id}}&creative_portfolio_id={{creative_portfolio_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-portfolio-get-premium-badge"></a>
### Portfolio get premium badge

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/portfolio/get/?advertiser_id={{advertiser_id}}&creative_portfolio_id={{creative_portfolio_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `creative_portfolio_id` | `string` | Yes | Example: `{{creative_portfolio_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/creative/portfolio/get/?advertiser_id={{advertiser_id}}&creative_portfolio_id={{creative_portfolio_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-creative-status-get"></a>
### Creative status get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/status/get/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/creative/status/get/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creative-tools-asset-share"></a>
### Asset share

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/asset/share/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "asset_type": "MUSIC",
    "material_ids": [
        "{{material_id}}"
    ],
    "shared_advertiser_ids": [
        "{{shared_advertiser_id}}"
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/creative/asset/share/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "asset_type": "MUSIC",
    "material_ids": [
        "{{material_id}}"
    ],
    "shared_advertiser_ids": [
        "{{shared_advertiser_id}}"
    ]
}'
```
---

<a id="creative-tools-creative-fatigue-detect"></a>
### Creative fatigue detect

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative_fatigue/get/?advertiser_id={{advertiser_id}}&ad_id={{ad_id}}&filtering={"start_date": "2023-05-22", "end_date": "2023-05-24"}&page=1&page_size=100`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `ad_id` | `string` | Yes | Example: `{{ad_id}}` |
| `filtering` | `string` | Yes | Example: `{"start_date": "2023-05-22", "end_date": "2023-05-24"}` |
| `page` | `string` | Yes | Example: `1` |
| `page_size` | `string` | Yes | Example: `100` |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "ad_id": "{{ad_id}}",
    "filtering": {
        "start_date": "2023-05-22",
        "end_date": "2023-05-24"
    },
    "page": 1,
    "page_size": 500
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/creative_fatigue/get/?advertiser_id={{advertiser_id}}&ad_id={{ad_id}}&filtering={\"start_date\": \"2023-05-22\", \"end_date\": \"2023-05-24\"}&page=1&page_size=100" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "ad_id": "{{ad_id}}",
    "filtering": {
        "start_date": "2023-05-22",
        "end_date": "2023-05-24"
    },
    "page": 1,
    "page_size": 500
}'
```
---

<a id="creative-tools-cta-recommend"></a>
### CTA recommend

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/creative/cta/recommend/?advertiser_id={{advertiser_id}}&asset_type=CTA_AUTO_OPTIMIZED&content_type=APP_DOWNLOAD`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `asset_type` | `string` | Yes | Example: `CTA_AUTO_OPTIMIZED` |
| `content_type` | `string` | Yes | Example: `APP_DOWNLOAD` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/creative/cta/recommend/?advertiser_id={{advertiser_id}}&asset_type=CTA_AUTO_OPTIMIZED&content_type=APP_DOWNLOAD" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="insights-reports-billing-group"></a>
## Insights Reports + Billing Group

<a id="insights-reports-billing-group-billing-group-get"></a>
### Billing group get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/billing_group/get/?bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/billing_group/get/?bc_id={{bc_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="insights-reports-billing-group-billing-group-update"></a>
### Billing group update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/billing_group/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "bc_id": {{bc_id}},
    "billing_group_id": {{billing_group_id}},
    "new_billing_group_name": {{name}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/billing_group/update/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "bc_id": {{bc_id}},
    "billing_group_id": {{billing_group_id}},
    "new_billing_group_name": {{name}}
}'
```
---

<a id="insights-reports-billing-group-ad-benchmark-get"></a>
### Ad benchmark get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/report/ad_benchmark/get/?advertiser_id={{advertiser_id}}&dimensions=["LOCATION"]&filtering={{filtering}}&sort_field=AD_ID&sort_type=ASC&page=1&page_size=10&metrics_fields=["cost","impression", "click", "cpa"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `dimensions` | `string` | Yes | Example: `["LOCATION"]` |
| `filtering` | `string` | Yes | Example: `{{filtering}}` |
| `sort_field` | `string` | Yes | Example: `AD_ID` |
| `sort_type` | `string` | Yes | Example: `ASC` |
| `page` | `string` | Yes | Example: `1` |
| `page_size` | `string` | Yes | Example: `10` |
| `metrics_fields` | `string` | Yes | Example: `["cost","impression", "click", "cpa"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/report/ad_benchmark/get/?advertiser_id={{advertiser_id}}&dimensions=[\"LOCATION\"]&filtering={{filtering}}&sort_field=AD_ID&sort_type=ASC&page=1&page_size=10&metrics_fields=[\"cost\",\"impression\", \"click\", \"cpa\"]" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="insights-reports-billing-group-video-performance"></a>
### Video Performance

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/report/video_performance/get/?advertiser_id={{advertiser_id}}&dimensions=["LOCATION"]&filtering={{filtering}}&sort_field=CREATE_TIME&sort_type=ASC&page=1&page_size=10&metrics_fields=["view_count"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `dimensions` | `string` | Yes | Example: `["LOCATION"]` |
| `filtering` | `string` | Yes | Example: `{{filtering}}` |
| `sort_field` | `string` | Yes | Example: `CREATE_TIME` |
| `sort_type` | `string` | Yes | Example: `ASC` |
| `page` | `string` | Yes | Example: `1` |
| `page_size` | `string` | Yes | Example: `10` |
| `metrics_fields` | `string` | Yes | Example: `["view_count"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/report/video_performance/get/?advertiser_id={{advertiser_id}}&dimensions=[\"LOCATION\"]&filtering={{filtering}}&sort_field=CREATE_TIME&sort_type=ASC&page=1&page_size=10&metrics_fields=[\"view_count\"]" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="insights-reports-billing-group-get-ads"></a>
### Get Ads

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/get/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/ad/get/?advertiser_id={{advertiser_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="insights-reports-billing-group-billing-group-create"></a>
### Billing group create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/billing_group/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "bc_id": {{bc_id}},
    "advertiser_ids": {{advertiser_ids}},
    "billing_group_name": {{name}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/billing_group/create/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "bc_id": {{bc_id}},
    "advertiser_ids": {{advertiser_ids}},
    "billing_group_name": {{name}}
}'
```
---

<a id="insights-reports-billing-group-billing-group-advertiser-list"></a>
### Billing Group Advertiser list

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/billing_group/advertiser/list/?bc_id={{bc_id}}&billing_group_id={{billing_group_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `billing_group_id` | `string` | Yes | Example: `{{billing_group_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/billing_group/advertiser/list/?bc_id={{bc_id}}&billing_group_id={{billing_group_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="insights-reports-billing-group-video-perf-get"></a>
### Video Perf Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/report/video_performance/get/?advertiser_id={{advertiser_id}}&filtering={{filtering}}&order_field=CREATE_TIME&order_type=ASC&page=1&page_size=10`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `filtering` | `string` | Yes | Example: `{{filtering}}` |
| `order_field` | `string` | Yes | Example: `CREATE_TIME` |
| `order_type` | `string` | Yes | Example: `ASC` |
| `page` | `string` | Yes | Example: `1` |
| `page_size` | `string` | Yes | Example: `10` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/report/video_performance/get/?advertiser_id={{advertiser_id}}&filtering={{filtering}}&order_field=CREATE_TIME&order_type=ASC&page=1&page_size=10" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-invoice"></a>
## BC invoice

<a id="bc-invoice-bc-invoice-get"></a>
### BC Invoice get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/invoice/get/?bc_id={{bc_id}}&invoice_types=["RECON", "CREDIT"]&start_time=2018-06-01 00:00:00&page_size=1&end_time=2022-03-02 00:00:00`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `invoice_types` | `string` | Yes | Example: `["RECON", "CREDIT"]` |
| `start_time` | `string` | Yes | Example: `2018-06-01 00:00:00` |
| `page_size` | `string` | Yes | Example: `1` |
| `end_time` | `string` | Yes | Example: `2022-03-02 00:00:00` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/invoice/get/?bc_id={{bc_id}}&invoice_types=[\"RECON\", \"CREDIT\"]&start_time=2018-06-01 00:00:00&page_size=1&end_time=2022-03-02 00:00:00" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-invoice-bc-invoice-unpaid-get"></a>
### BC Invoice Unpaid get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/invoice/unpaid/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
	"bc_id": {{advertiser_id}},
    "invoice_type": "RECON"
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/invoice/unpaid/get/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
	"bc_id": {{advertiser_id}},
    "invoice_type": "RECON"
}'
```
---

<a id="bc-invoice-bc-invoice-download"></a>
### BC Invoice download

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/invoice/download/?bc_id={{bc_id}}&invoice_id={{invoice_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `invoice_id` | `string` | Yes | Example: `{{invoice_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/invoice/download/?bc_id={{bc_id}}&invoice_id={{invoice_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-invoice-bc-invoice-task-list"></a>
### BC invoice task list

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/invoice/task/list/?bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/invoice/task/list/?bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-invoice-bc-invoice-task-create"></a>
### BC invoice task create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/invoice/task/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "bc_id": {{bc_id}},
    "download_type": "INVOICE_LIST",
    "filtering":{
        "billing_group_id": {{billing_group_id}},
        "pay_statuses": ["UNPAID", "NO_NEED"]
    }
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/invoice/task/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "bc_id": {{bc_id}},
    "download_type": "INVOICE_LIST",
    "filtering":{
        "billing_group_id": {{billing_group_id}},
        "pay_statuses": ["UNPAID", "NO_NEED"]
    }
}'
```
---

<a id="bc-invoice-bc-invoice-task-get"></a>
### BC Invoice task get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/invoice/task/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
	"bc_id": {{bc_id}},
    "task_id": {{task_id}}

}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/invoice/task/get/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
	"bc_id": {{bc_id}},
    "task_id": {{task_id}}

}'
```
---

<a id="leads"></a>
## Leads

<a id="leads-create-mock-lead"></a>
### Create mock lead

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/page/lead/mock/create/?advertiser_id={{advertiser_id}}&page_id={{page_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `page_id` | `string` | Yes | Example: `{{page_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/page/lead/mock/create/?advertiser_id={{advertiser_id}}&page_id={{page_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="leads-get-mock-lead"></a>
### Get mock lead

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/page/lead/mock/get/?advertiser_id={{advertiser_id}}&page_id={{page_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `page_id` | `string` | Yes | Example: `{{page_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/page/lead/mock/get/?advertiser_id={{advertiser_id}}&page_id={{page_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="leads-delete-mock-lead"></a>
### Delete mock lead

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/page/lead/mock/delete/?advertiser_id={{advertiser_id}}&lead_id={{lead_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `lead_id` | `string` | Yes | Example: `{{lead_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/page/lead/mock/delete/?advertiser_id={{advertiser_id}}&lead_id={{lead_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="leads-create-lead-download-task"></a>
### Create lead download task

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/page/lead/task/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/page/lead/task/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="leads-download-leads"></a>
### Download leads

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/page/lead/task/download/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/page/lead/task/download/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="leads-transfer-page-library"></a>
### Transfer page library

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/page/library/transfer/?advertiser_id={{advertiser_id}}&bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/page/library/transfer/?advertiser_id={{advertiser_id}}&bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="leads-get-page-library"></a>
### Get page library

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/page/library/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "bc_id": {{bc_id}}
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/page/library/get/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "bc_id": {{bc_id}}
}'
```
---

<a id="leads-get-instant-page-fields"></a>
### Get instant page fields

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/page/field/get/?advertiser_id={{advertiser_id}}&page_id={{page_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `page_id` | `string` | Yes | Example: `{{page_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/page/field/get/?advertiser_id={{advertiser_id}}&page_id={{page_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="reporting"></a>
## Reporting

<a id="reporting-sync-report"></a>
### Sync Report

<a id="reporting-sync-report-run-a-synchronous-report"></a>
#### Run a synchronous report

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/report/integrated/get/?advertiser_id={{advertiser_id}}&page=1&data_level=AUCTION_AD&report_type=BASIC&dimensions=["ad_id","stat_time_hour"]&metrics=["clicks"]&page_size=1&start_date=2022-07-17&end_date=2022-07-17&filtering=[{"field_name":"create_time","filter_type":"BETWEEN","filter_value": "[\"2022-02-24 11:57:51\",\"2022-03-24 11:57:51\"]"}]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access-token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `page` | `string` | Yes | Example: `1` |
| `data_level` | `string` | Yes | Example: `AUCTION_AD` |
| `report_type` | `string` | Yes | Example: `BASIC` |
| `dimensions` | `string` | Yes | Example: `["ad_id","stat_time_hour"]` |
| `metrics` | `string` | Yes | Example: `["clicks"]` |
| `page_size` | `string` | Yes | Example: `1` |
| `start_date` | `string` | Yes | Example: `2022-07-17` |
| `end_date` | `string` | Yes | Example: `2022-07-17` |
| `filtering` | `string` | Yes | Example: `[{"field_name":"create_time","filter_type":"BETWEEN","filter_value": "[\"2022-02-24 11:57:51\",\"2022-03-24 11:57:51\"]"}]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/report/integrated/get/?advertiser_id={{advertiser_id}}&page=1&data_level=AUCTION_AD&report_type=BASIC&dimensions=[\"ad_id\",\"stat_time_hour\"]&metrics=[\"clicks\"]&page_size=1&start_date=2022-07-17&end_date=2022-07-17&filtering=[{\"field_name\":\"create_time\",\"filter_type\":\"BETWEEN\",\"filter_value\": \"[\\\"2022-02-24 11:57:51\\\",\\\"2022-03-24 11:57:51\\\"]\"}]" \
  -H "Access-Token: {{access-token}}"
```
---

<a id="reporting-async-report"></a>
### Async Report

<a id="reporting-async-report-create-an-asynchronous-report-task"></a>
#### Create an asynchronous report task

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/report/task/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access-token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "page":1,
    "data_level":"AUCTION_AD",
    "report_type":"BASIC",
    "dimensions": ["ad_id","stat_time_hour"],
    "metrics": ["clicks"],
    "page_size": 1,
    "start_date": "2022-07-17",
    "end_date": "2022-07-17",
    "output_format": "CSV_DOWNLOAD",
    "file_name": "test",
    "filtering": [
        {
        "field_name":"create_time",
        "filter_type":"BETWEEN",
        "filter_value": "[\"2022-02-24 11:57:51\",\"2022-03-24 11:57:51\"]"
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/report/task/create/" \
  -H "Access-Token: {{access-token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "page":1,
    "data_level":"AUCTION_AD",
    "report_type":"BASIC",
    "dimensions": ["ad_id","stat_time_hour"],
    "metrics": ["clicks"],
    "page_size": 1,
    "start_date": "2022-07-17",
    "end_date": "2022-07-17",
    "output_format": "CSV_DOWNLOAD",
    "file_name": "test",
    "filtering": [
        {
        "field_name":"create_time",
        "filter_type":"BETWEEN",
        "filter_value": "[\"2022-02-24 11:57:51\",\"2022-03-24 11:57:51\"]"
        }
    ]
}'
```
---

<a id="reporting-async-report-get-asynchronous-task-status"></a>
#### Get asynchronous task status

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/report/task/check/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access-token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/report/task/check/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access-token}}"
```
---

<a id="reporting-async-report-download-asynchronous-report-data"></a>
#### Download asynchronous report data

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/report/task/download/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access-token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/report/task/download/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access-token}}"
```
---

<a id="business-account"></a>
## Business Account

<a id="business-account-business-user-get"></a>
### Business user get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/get/?business_id={{business_id}}&fields=[ "audience_countries", "audience_genders", "followers_count", "display_name", "username", "likes"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `business_id` | `string` | Yes | Example: `{{business_id}}` |
| `fields` | `string` | Yes | Example: `[ "audience_countries", "audience_genders", "followers_count", "display_name", "username", "likes"]` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/business/get/?business_id={{business_id}}&fields=[ \"audience_countries\", \"audience_genders\", \"followers_count\", \"display_name\", \"username\", \"likes\"]" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="business-account-business-video-list"></a>
### Business video list

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/video/list/?business_id={{business_id}}&filters={{filters}}&fields=["item_id", "thumbnail_url", "caption", "likes", "comments", "shares", "video_views", "create_time", "total_time_watched", "average_time_watched", "reach", "full_video_watched_rate", "impression_sources", "audience_countries"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `business_id` | `string` | Yes | Example: `{{business_id}}` |
| `filters` | `string` | Yes | Example: `{{filters}}` |
| `fields` | `string` | Yes | Example: `["item_id", "thumbnail_url", "caption", "likes", "comments", "shares", "video_views", "create_time", "total_time_watched", "average_time_watched", "reach", "full_video_watched_rate", "impression_sources", "audience_countries"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/business/video/list/?business_id={{business_id}}&filters={{filters}}&fields=[\"item_id\", \"thumbnail_url\", \"caption\", \"likes\", \"comments\", \"shares\", \"video_views\", \"create_time\", \"total_time_watched\", \"average_time_watched\", \"reach\", \"full_video_watched_rate\", \"impression_sources\", \"audience_countries\"]" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="business-account-business-comment-list"></a>
### Business comment list

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/comment/list/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "status": "PUBLIC"
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/business/comment/list/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "status": "PUBLIC"
}'
```
---

<a id="business-account-business-comment-reply"></a>
### Business comment reply

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/comment/reply/list/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "comment_id": {{comment_id}},
    "status": "ALL"
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/business/comment/reply/list/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "comment_id": {{comment_id}},
    "status": "ALL"
}'
```
---

<a id="business-account-business-comment-create"></a>
### Business comment create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/comment/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "text": {{text}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/business/comment/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "text": {{text}}
}'
```
---

<a id="business-account-business-comment-reply-create"></a>
### Business comment reply create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/comment/reply/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "comment_id": {{comment_id}},
    "text": "text"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/business/comment/reply/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "comment_id": {{comment_id}},
    "text": "text"
}'
```
---

<a id="business-account-business-comment-delete"></a>
### Business comment delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/comment/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "business_id" : {{business_id}},
    "comment_id": {{comment_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/business/comment/delete/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "business_id" : {{business_id}},
    "comment_id": {{comment_id}}
}'
```
---

<a id="business-account-business-comment-like"></a>
### Business comment like

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/comment/like/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "business_id" : {{business_id}},
    "comment_id": {{comment_id}},
    "action": "UNLIKE"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/business/comment/like/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "business_id" : {{business_id}},
    "comment_id": {{comment_id}},
    "action": "UNLIKE"
}'
```
---

<a id="business-account-business-comment-hide"></a>
### Business comment hide

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/comment/hide/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "comment_id": {{comment_id}},
    "action": "UNHIDE"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/business/comment/hide/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "comment_id": {{comment_id}},
    "action": "UNHIDE"
}'
```
---

<a id="business-account-business-comment-pin"></a>
### Business comment pin

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/comment/pin/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "comment_id": {{comment_id}},
    "action": "PIN"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/business/comment/pin/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "business_id" : {{business_id}},
    "video_id": {{video_id}},
    "comment_id": {{comment_id}},
    "action": "PIN"
}'
```
---

<a id="business-account-business-video-publish"></a>
### Business video publish

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/business/video/publish/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json

{
    "business_id": {{business_id}},
    "video_url":{{video_url}},"post_info":{"caption":"Test.","disable_comment":false,"disable_duet":false,"disable_stitch":false}}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/business/video/publish/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '
{
    "business_id": {{business_id}},
    "video_url":{{video_url}},"post_info":{"caption":"Test.","disable_comment":false,"disable_duet":false,"disable_stitch":false}}'
```
---

<a id="ad-comments"></a>
## Ad Comments

<a id="ad-comments-comment-task-export-v1-3"></a>
### Comment Task Export V1.3

**Method:** `GET`

**Endpoint:** `{{base_ur}}/v1.3/comment/task/download/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "{{base_ur}}/v1.3/comment/task/download/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="ad-comments-comment-task-check-v1-3"></a>
### Comment Task Check V1.3

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/comment/task/check/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/comment/task/check/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="ad-comments-comment-task-create-v1-3"></a>
### Comment Task Create V1.3

**Method:** `POST`

**Endpoint:** `{{base_ur}}/v1.3/comment/task/check/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X POST "{{base_ur}}/v1.3/comment/task/check/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="ad-comments-comment-delete-v1-3"></a>
### Comment Delete V1.3

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/comment/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "comment_id": {{comment_id}},
    "ad_id": {{ad_id}},
    "identity_id": {{identity_id}},
    "identity_type": {{identity_type}},
    "tiktok_item_id": {{tiktok_item_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/comment/delete/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "comment_id": {{comment_id}},
    "ad_id": {{ad_id}},
    "identity_id": {{identity_id}},
    "identity_type": {{identity_type}},
    "tiktok_item_id": {{tiktok_item_id}}
}'
```
---

<a id="ad-comments-comment-top-v1-3"></a>
### Comment Top V1.3

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/comment/pinned/get/?advertiser_id={{advertiser_id}}&ad_id={{ad_Id}}&identity_id={{identity_id}}&identity_type={{identity_type}}&tiktok_item_id={{tiktok_item_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `ad_id` | `string` | Yes | Example: `{{ad_Id}}` |
| `identity_id` | `string` | Yes | Example: `{{identity_id}}` |
| `identity_type` | `string` | Yes | Example: `{{identity_type}}` |
| `tiktok_item_id` | `string` | Yes | Example: `{{tiktok_item_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/comment/pinned/get/?advertiser_id={{advertiser_id}}&ad_id={{ad_Id}}&identity_id={{identity_id}}&identity_type={{identity_type}}&tiktok_item_id={{tiktok_item_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="ad-comments-comment-pin-v1-3"></a>
### Comment Pin V1.3

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/comment/pin/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "comment_id": {{comment_id}},
    "pin_type": "PIN",
    "ad_id": {{ad_id}},
    "identity_id": {{identity_id}},
    "identity_type": "TT_USER",
    "tiktok_item_id": {{tiktok_item_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/comment/pin/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "comment_id": {{comment_id}},
    "pin_type": "PIN",
    "ad_id": {{ad_id}},
    "identity_id": {{identity_id}},
    "identity_type": "TT_USER",
    "tiktok_item_id": {{tiktok_item_id}}
}'
```
---

<a id="ad-comments-comment-post-v1-3"></a>
### Comment Post V1.3

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/comment/post/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "comment_id": {{comment_id}},
    "comment_type": "REPLY",
    "ad_id": {{ad_id}},
    "identity_id": {{identity_id}},
    "identity_type": "TT_USER",
    "tiktok_item_id": {{tiktok_item_id}},
    "text": "Coco is an amazing kitten 6!"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/comment/post/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "comment_id": {{comment_id}},
    "comment_type": "REPLY",
    "ad_id": {{ad_id}},
    "identity_id": {{identity_id}},
    "identity_type": "TT_USER",
    "tiktok_item_id": {{tiktok_item_id}},
    "text": "Coco is an amazing kitten 6!"
}'
```
---

<a id="ad-comments-comment-status-update-v1-3"></a>
### Comment Status Update V1.3

**Method:** `POST`

**Endpoint:** `{{base_ur;l}}/v1.3/comment/status/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "comment_ids": {{comment_id}},
    "operation": "PUBLIC"
}
```
##### Example Request (curl)

```bash
curl -X POST "{{base_ur;l}}/v1.3/comment/status/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "comment_ids": {{comment_id}},
    "operation": "PUBLIC"
}'
```
---

<a id="ad-comments-comment-reference-v1-3"></a>
### Comment Reference V1.3

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/comment/reference/?advertiser_id={{advertiser_id}}&comment_id={{comment_id}}&comment_type=COMMENT`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `comment_id` | `string` | Yes | Example: `{{comment_id}}` |
| `comment_type` | `string` | Yes | Example: `COMMENT` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/comment/reference/?advertiser_id={{advertiser_id}}&comment_id={{comment_id}}&comment_type=COMMENT" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="ad-comments-comment-list-v1-3"></a>
### Comment List V1.3

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/comment/list/?advertiser_id={{advertiser_id}}&search_field=ADGROUP_ID&search_value={{value}}&page=6&ad_type=BIDDING&start_time=2022-06-30&end_time=2022-07-04`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `search_field` | `string` | Yes | Example: `ADGROUP_ID` |
| `search_value` | `string` | Yes | Example: `{{value}}` |
| `page` | `string` | Yes | Example: `6` |
| `ad_type` | `string` | Yes | Example: `BIDDING` |
| `start_time` | `string` | Yes | Example: `2022-06-30` |
| `end_time` | `string` | Yes | Example: `2022-07-04` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/comment/list/?advertiser_id={{advertiser_id}}&search_field=ADGROUP_ID&search_value={{value}}&page=6&ad_type=BIDDING&start_time=2022-06-30&end_time=2022-07-04" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="subscription"></a>
## Subscription

<a id="subscription-subscribe-v1-3"></a>
### Subscribe V1.3

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/subscription/subscribe/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "app_id": {{app_id}},
    "secret": {{secret}},
    "subscription_detail": {
        "access_token": {{access_token}},
        "advertiser_id": {{advertiser_id}},
        "ad_id": {{ad_id}}
    },
    "subscribe_entity": "CREATIVE_FATIGUE",
    "callback_url": {{callback_url}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/subscription/subscribe/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "app_id": {{app_id}},
    "secret": {{secret}},
    "subscription_detail": {
        "access_token": {{access_token}},
        "advertiser_id": {{advertiser_id}},
        "ad_id": {{ad_id}}
    },
    "subscribe_entity": "CREATIVE_FATIGUE",
    "callback_url": {{callback_url}}
}'
```
---

<a id="subscription-unsubscribe-v1-3"></a>
### Unsubscribe V1.3

**Method:** `POST`

**Endpoint:** `{{base_path}}/v1.3/subscription/unsubscribe/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "app_id": {{app_id}},
    "secret": {{secret}},
    "subscription_id": {{subscription_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "{{base_path}}/v1.3/subscription/unsubscribe/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "app_id": {{app_id}},
    "secret": {{secret}},
    "subscription_id": {{subscription_id}}
}'
```
---

<a id="subscription-get-subscriptions-v1-3"></a>
### Get Subscriptions V1.3

**Method:** `GET`

**Endpoint:** `{{base_path}}/v1.3/subscription/get/?app_id={{app_id}}&secret={{secret}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `app_id` | `string` | Yes | Example: `{{app_id}}` |
| `secret` | `string` | Yes | Example: `{{secret}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "{{base_path}}/v1.3/subscription/get/?app_id={{app_id}}&secret={{secret}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="aco"></a>
## ACO

<a id="aco-aco-get"></a>
### ACO get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/aco/get/?advertiser_id={{advertiser_id}}&adgroup_ids={{adgroup_ids}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `adgroup_ids` | `string` | Yes | Example: `{{adgroup_ids}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/ad/aco/get/?advertiser_id={{advertiser_id}}&adgroup_ids={{adgroup_ids}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="aco-aco-update"></a>
### ACO update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/aco/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "title_list": [
        {
            "title": "",
            "material_id": {{material_id}},
            "material_operation_status": "ENABLE"
        }
    ],
    "media_info_list": [
        {
            "media_info": {
                "identity_type": "TT_USER",
                "identity_id": {{identity_id}},
                "tiktok_item_id": {{tiktok_item_id}}
            },
            "material_id": {{material_id}},
            "material_operation_status": "ENABLE"
        }
    ],
    "advertiser_id": {{advertiser_id}},
    "common_material": {
        "creative_authorized": true,
        "playable_url": "",
        "ad_name": "test",
        "identity_type": "CUSTOMIZED_USER",
        "identity_id": {{identity_id}}
    },
    "adgroup_id": {{adgroup_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/ad/aco/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "title_list": [
        {
            "title": "",
            "material_id": {{material_id}},
            "material_operation_status": "ENABLE"
        }
    ],
    "media_info_list": [
        {
            "media_info": {
                "identity_type": "TT_USER",
                "identity_id": {{identity_id}},
                "tiktok_item_id": {{tiktok_item_id}}
            },
            "material_id": {{material_id}},
            "material_operation_status": "ENABLE"
        }
    ],
    "advertiser_id": {{advertiser_id}},
    "common_material": {
        "creative_authorized": true,
        "playable_url": "",
        "ad_name": "test",
        "identity_type": "CUSTOMIZED_USER",
        "identity_id": {{identity_id}}
    },
    "adgroup_id": {{adgroup_id}}
}'
```
---

<a id="aco-aco-create"></a>
### ACO create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/aco/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{acess_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "title_list": [
        {
            "title": "",
            "material_id": {{material_id}},
            "material_operation_status": "ENABLE"
        }
    ],
    "media_info_list": [
        {
            "media_info": {
                "identity_type": "TT_USER",
                "identity_id": {{identity_id}},
                "tiktok_item_id": {{tiktok_item_id}}
            },
            "material_id": {{material_id}},
            "material_operation_status": "ENABLE"
        }
    ],
    "advertiser_id": {{advertiser_id}},
    "common_material": {
        "creative_authorized": true,
        "playable_url": "",
        "ad_name": "test",
        "identity_type": "CUSTOMIZED_USER",
        "identity_id": {{identity_id}}
    },
    "adgroup_id": {{adgroup_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/ad/aco/create/" \
  -H "Access-Token: {{acess_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "title_list": [
        {
            "title": "",
            "material_id": {{material_id}},
            "material_operation_status": "ENABLE"
        }
    ],
    "media_info_list": [
        {
            "media_info": {
                "identity_type": "TT_USER",
                "identity_id": {{identity_id}},
                "tiktok_item_id": {{tiktok_item_id}}
            },
            "material_id": {{material_id}},
            "material_operation_status": "ENABLE"
        }
    ],
    "advertiser_id": {{advertiser_id}},
    "common_material": {
        "creative_authorized": true,
        "playable_url": "",
        "ad_name": "test",
        "identity_type": "CUSTOMIZED_USER",
        "identity_id": {{identity_id}}
    },
    "adgroup_id": {{adgroup_id}}
}'
```
---

<a id="aco-aco-material-update"></a>
### ACO material update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/aco/material_status/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "ad_group_id":{{adgroup_id}},
    "material_ids": {{material_ids}},
    "material_status": "ENABLE"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/ad/aco/material_status/update/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "ad_group_id":{{adgroup_id}},
    "material_ids": {{material_ids}},
    "material_status": "ENABLE"
}'
```
---

<a id="reach-and-frequency"></a>
## Reach and Frequency

<a id="reach-and-frequency-rf-inventory-estimate"></a>
### RF inventory estimate

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/rf/inventory/estimate/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{acess_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "audience_info": {
        "location_ids": [
            {{location_ids}}
        ],
        "network_types": ["5G"]
    },
    "schedule_start_time": "2022-09-12 05:00:00",
    "schedule_end_time": "2022-09-15 04:59:59",
    "frequency": 3,
    "frequency_schedule": 7,
    "objective_type": "RF_REACH",
    "rf_purchased_type": "FIXED_REACH",
    "budget": 508.0,
    "purchased_reach":141,
    "purchased_impression":175
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/rf/inventory/estimate/" \
  -H "Access-Token: {{acess_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "audience_info": {
        "location_ids": [
            {{location_ids}}
        ],
        "network_types": ["5G"]
    },
    "schedule_start_time": "2022-09-12 05:00:00",
    "schedule_end_time": "2022-09-15 04:59:59",
    "frequency": 3,
    "frequency_schedule": 7,
    "objective_type": "RF_REACH",
    "rf_purchased_type": "FIXED_REACH",
    "budget": 508.0,
    "purchased_reach":141,
    "purchased_impression":175
}'
```
---

<a id="reach-and-frequency-rf-delivery-timezone"></a>
### RF delivery timezone

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/rf/delivery/timezone/?advertiser_id={{advertiser_Id}}&region_codes=["US","JP","IN"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{acess_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_Id}}` |
| `region_codes` | `string` | Yes | Example: `["US","JP","IN"]` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/rf/delivery/timezone/?advertiser_id={{advertiser_Id}}&region_codes=[\"US\",\"JP\",\"IN\"]" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{acess_token}}"
```
---

<a id="reach-and-frequency-rf-order-cancel"></a>
### RF Order cancel

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/rf/order/cancel/?advertiser_id={{advertiser_id}}&adgroup_ids={{adgroup_ids}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `adgroup_ids` | `string` | Yes | Example: `{{adgroup_ids}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/rf/order/cancel/?advertiser_id={{advertiser_id}}&adgroup_ids={{adgroup_ids}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="reach-and-frequency-adgroup-rf-update"></a>
### Adgroup RF Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/rf/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "adgroup_id": {{adgroup_id}},
    "comment_disabled": true,
    "share_disabled": true,
    "optimization_goal": "REACH",
    "rf_purchased_type": "FIXED_BUDGET",
    "purchased_reach": 105,
    "purchased_impression": 141,
    "video_download_enabled": false,
    "pixel_id": 123,
    "age_groups": [
        "AGE_18_24"
    ],
    "operating_systems": [
        "IOS"
    ],
    "network_types": [
        "WIFI",
        "5G"
    ],
    "brand_safety_type": "NO_BRAND_SAFETY",
    "feed_type": "STANDARD_FEED",
    "delivery_mode": "STANDARD",
    "interest_category_ids": [
        "12",
        "15"
    ],
    "carrier_ids": [
        {{carrier_ids}}
    ],
    "excluded_audience_ids":{{excluded_audience_ids}},
    "device_price_ranges": [
        50,
        1000
    ],
    "interest_keyword_ids": [
        {{interest_keyword_ids}}
    ],
    "advertiser_id": {{advertiser_id}},
    "schedule_start_time": "2023-01-10 05:00:00",
    "schedule_end_time": "2023-02-12 04:59:59",
    "frequency": 3,
    "frequency_schedule": 7,
    "location_ids": [
        {{location_ids}}
    ],
    "request_id": {{request_id}},
    "campaign_id": {{campaign_id}},
    "budget": 677.34,
    "promotion_type": "WEBSITE_OR_DISPLAY"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/adgroup/rf/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "adgroup_id": {{adgroup_id}},
    "comment_disabled": true,
    "share_disabled": true,
    "optimization_goal": "REACH",
    "rf_purchased_type": "FIXED_BUDGET",
    "purchased_reach": 105,
    "purchased_impression": 141,
    "video_download_enabled": false,
    "pixel_id": 123,
    "age_groups": [
        "AGE_18_24"
    ],
    "operating_systems": [
        "IOS"
    ],
    "network_types": [
        "WIFI",
        "5G"
    ],
    "brand_safety_type": "NO_BRAND_SAFETY",
    "feed_type": "STANDARD_FEED",
    "delivery_mode": "STANDARD",
    "interest_category_ids": [
        "12",
        "15"
    ],
    "carrier_ids": [
        {{carrier_ids}}
    ],
    "excluded_audience_ids":{{excluded_audience_ids}},
    "device_price_ranges": [
        50,
        1000
    ],
    "interest_keyword_ids": [
        {{interest_keyword_ids}}
    ],
    "advertiser_id": {{advertiser_id}},
    "schedule_start_time": "2023-01-10 05:00:00",
    "schedule_end_time": "2023-02-12 04:59:59",
    "frequency": 3,
    "frequency_schedule": 7,
    "location_ids": [
        {{location_ids}}
    ],
    "request_id": {{request_id}},
    "campaign_id": {{campaign_id}},
    "budget": 677.34,
    "promotion_type": "WEBSITE_OR_DISPLAY"
}'
```
---

<a id="reach-and-frequency-adgroup-rf-create"></a>
### Adgroup RF create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/rf/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "comment_disabled": false,
    "share_disabled": false,
    "optimization_goal": "REACH",
    "rf_purchased_type": "FIXED_BUDGET",
    "purchased_reach": 118,
    "purchased_impression": 141,
    "video_download_disabled": true,
    "age_groups": ["AGE_18_24"],
    "operating_systems": ["IOS"],
    "network_types": ["WIFI"],
    "brand_safety_type": "NO_BRAND_SAFETY",
    "external_action": "STANDARD_FEED",
    "advertiser_id":{{advertise_id}},
    "schedule_start_time":"2023-01-10 05:00:00",
    "schedule_end_time":"2023-02-12 04:59:59",
    "frequency":3,
    "frequency_schedule":7,
    "objective_type":"RF_REACH",
    "location_ids":[{{location_ids}}],
    "request_id":{{request_Id}},
    "campaign_id":{{campaign_id}},
    "rf_buy_type":"FIXED_SHOW",
    "optimize_goal":"REACH",
    "budget":677.34,
    "adgroup_name":{{adgroup_name}},
    "promotion_type":"APP_IOS",
    "display_mode":"STANDARD",
    "excluded_audience_ids": [
        {{excluded_audience_ids}}
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/adgroup/rf/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "comment_disabled": false,
    "share_disabled": false,
    "optimization_goal": "REACH",
    "rf_purchased_type": "FIXED_BUDGET",
    "purchased_reach": 118,
    "purchased_impression": 141,
    "video_download_disabled": true,
    "age_groups": ["AGE_18_24"],
    "operating_systems": ["IOS"],
    "network_types": ["WIFI"],
    "brand_safety_type": "NO_BRAND_SAFETY",
    "external_action": "STANDARD_FEED",
    "advertiser_id":{{advertise_id}},
    "schedule_start_time":"2023-01-10 05:00:00",
    "schedule_end_time":"2023-02-12 04:59:59",
    "frequency":3,
    "frequency_schedule":7,
    "objective_type":"RF_REACH",
    "location_ids":[{{location_ids}}],
    "request_id":{{request_Id}},
    "campaign_id":{{campaign_id}},
    "rf_buy_type":"FIXED_SHOW",
    "optimize_goal":"REACH",
    "budget":677.34,
    "adgroup_name":{{adgroup_name}},
    "promotion_type":"APP_IOS",
    "display_mode":"STANDARD",
    "excluded_audience_ids": [
        {{excluded_audience_ids}}
    ]
}'
```
---

<a id="reach-and-frequency-rf-estimated-info"></a>
### RF Estimated info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/rf/estimated/info/?advertiser_id={{advertiser_id}}&adgroup_ids={{adgroup_ids}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `adgroup_ids` | `string` | Yes | Example: `{{adgroup_ids}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/adgroup/rf/estimated/info/?advertiser_id={{advertiser_id}}&adgroup_ids={{adgroup_ids}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="reach-and-frequency-rf-contract-query"></a>
### RF contract query

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/rf/contract/query/?advertiser_id={{advetiser_id}}&adgroup_ids={{adgroup_ids}}&included_date=2020-09-18`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advetiser_id}}` |
| `adgroup_ids` | `string` | Yes | Example: `{{adgroup_ids}}` |
| `included_date` | `string` | Yes | Example: `2020-09-18` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/rf/contract/query/?advertiser_id={{advetiser_id}}&adgroup_ids={{adgroup_ids}}&included_date=2020-09-18" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="ads"></a>
## Ads

<a id="ads-ad-status-update"></a>
### Ad Status Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/status/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_Id}},
    "ad_ids":[],
    "aco_ad_ids": {{aco_ad_ids}},
    "operation_status": "ENABLE"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/ad/status/update/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_Id}},
    "ad_ids":[],
    "aco_ad_ids": {{aco_ad_ids}},
    "operation_status": "ENABLE"
}'
```
---

<a id="ads-campaign-create"></a>
### Campaign Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "budget_mode": "BUDGET_MODE_TOTAL",
    "objective_type": "TRAFFIC",
    "campaign_name": "test_v1.3",
    "budget": 5000,
    "optimization_goal": "CLICK"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/campaign/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "budget_mode": "BUDGET_MODE_TOTAL",
    "objective_type": "TRAFFIC",
    "campaign_name": "test_v1.3",
    "budget": 5000,
    "optimization_goal": "CLICK"
}'
```
---

<a id="ads-campaign-get"></a>
### Campaign Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/get/?advertiser_id={{advertiser_id}}&filtering={"campaign_ids":["{{campaign_id}}"]}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `filtering` | `string` | Yes | Example: `{"campaign_ids":["{{campaign_id}}"]}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/campaign/get/?advertiser_id={{advertiser_id}}&filtering={\"campaign_ids\":[\"{{campaign_id}}\"]}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="ads-campaign-update"></a>
### Campaign Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
	"advertiser_id": "{{advertiser_id}}",
    "campaign_id": "{{campaign_id}}",
    "campaign_name": "name"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/campaign/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
	"advertiser_id": "{{advertiser_id}}",
    "campaign_id": "{{campaign_id}}",
    "campaign_name": "name"
}'
```
---

<a id="ads-ad-group-create"></a>
### Ad Group Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "campaign_id": "campaign_id",
    "adgroup_name": "name",
    "placement_type": "PLACEMENT_TYPE_NORMAL",
    "placement": [
        "PLACEMENT_TIKTOK"
    ],
    "promotion_type": "LIVE_SHOPPING",
    "identity_type": "BC_AUTH_TT",
    "identity_id": "{{identity_id}}",
    "identity_authorized_bc_id": "{{identity_authorized_bc_id}}",
    "location_ids": [
        {{location_ids}}
    ],
    "budget": 380,
    "budget_mode": "BUDGET_MODE_TOTAL",
    "schedule_type": "SCHEDULE_START_END",
    "schedule_start_time": "2037-12-12 23:23:23",
    "schedule_end_time": "2038-01-01 00:00:00",
    "optimization_goal": "CLICK",
    "pacing": "PACING_MODE_SMOOTH",
    "billing_event": "CPC",
    "bid_proce": 1,
    "comment_disabled": true,
    "secondary_optimization_event": "ACTIVE",
    "deep_cpa_bid": 2,
    "next_day_retention": 0.2,
    "skip_learning_phase": false,
    "conversion_bid_price": 1.3,
    "video_download_disabled": true,
    "search_result_enabled": true
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/adgroup/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "campaign_id": "campaign_id",
    "adgroup_name": "name",
    "placement_type": "PLACEMENT_TYPE_NORMAL",
    "placement": [
        "PLACEMENT_TIKTOK"
    ],
    "promotion_type": "LIVE_SHOPPING",
    "identity_type": "BC_AUTH_TT",
    "identity_id": "{{identity_id}}",
    "identity_authorized_bc_id": "{{identity_authorized_bc_id}}",
    "location_ids": [
        {{location_ids}}
    ],
    "budget": 380,
    "budget_mode": "BUDGET_MODE_TOTAL",
    "schedule_type": "SCHEDULE_START_END",
    "schedule_start_time": "2037-12-12 23:23:23",
    "schedule_end_time": "2038-01-01 00:00:00",
    "optimization_goal": "CLICK",
    "pacing": "PACING_MODE_SMOOTH",
    "billing_event": "CPC",
    "bid_proce": 1,
    "comment_disabled": true,
    "secondary_optimization_event": "ACTIVE",
    "deep_cpa_bid": 2,
    "next_day_retention": 0.2,
    "skip_learning_phase": false,
    "conversion_bid_price": 1.3,
    "video_download_disabled": true,
    "search_result_enabled": true
}'
```
---

<a id="ads-ad-group-update"></a>
### Ad Group Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
	"advertiser_id": "{{advertiser_id}}",
    "adgroup_id": "{{adgroup_id}}",
    "adgroup_name": "{{name}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/adgroup/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
	"advertiser_id": "{{advertiser_id}}",
    "adgroup_id": "{{adgroup_id}}",
    "adgroup_name": "{{name}}"
}'
```
---

<a id="ads-ad-group-get"></a>
### Ad Group Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/get/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/adgroup/get/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="ads-ad-create"></a>
### Ad Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "adgroup_id": "{{adgroup_id}}",
    "creatives": [
        {
            "call_to_action": "CONTACT_US",
            "ad_name": "{{name}}",
            "ad_text": "{{text}}",
            "ad_format": "SINGLE_VIDEO",
            "image_ids": [
                "{{image_id}}"
            ],
            "app_name": "{{app_name}}",
            "display_name": "{{display_name}}",
            "avatar_icon_web_uri": "{{url}}",
            "landing_page_url": "{{landing_page_url}}",
            "identity_id": "{{identity_id}}",
            "identity_type": "{{identity_type}}"
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/ad/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "adgroup_id": "{{adgroup_id}}",
    "creatives": [
        {
            "call_to_action": "CONTACT_US",
            "ad_name": "{{name}}",
            "ad_text": "{{text}}",
            "ad_format": "SINGLE_VIDEO",
            "image_ids": [
                "{{image_id}}"
            ],
            "app_name": "{{app_name}}",
            "display_name": "{{display_name}}",
            "avatar_icon_web_uri": "{{url}}",
            "landing_page_url": "{{landing_page_url}}",
            "identity_id": "{{identity_id}}",
            "identity_type": "{{identity_type}}"
        }
    ]
}'
```
---

<a id="ads-ad-update"></a>
### Ad Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "adgroup_id": "{{adgroup_id}}",
    "advertiser_id": "{{advertiser_id}}",
    "creatives": [
        {
            "ad_id": "{{ad_id}}",
            "ad_name": "{{ad_name}}",
            "identity_id": "{{identity_id}}",
            "identity_type": "CUSTOMIZED_USER",
            "ad_format": "SINGLE_VIDEO",
            "video_id": "{{video_id}}",
            "image_ids": [
                "{{image_id}}"
            ],
            "ad_text": "{{ad_text}}",
            "call_to_action": "{{call_to_action}}",
            "landing_page_url": "{{landing_page_url}}",
            "deeplink": "{{}}",
            "avatar_icon_web_uri": "{{avatar_icon_web_uri}}",
            "deeplink_type": "NORMAL",
            "app_name": "{{app_name}}",
            "display_name": "{{display_name}}"
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/ad/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "adgroup_id": "{{adgroup_id}}",
    "advertiser_id": "{{advertiser_id}}",
    "creatives": [
        {
            "ad_id": "{{ad_id}}",
            "ad_name": "{{ad_name}}",
            "identity_id": "{{identity_id}}",
            "identity_type": "CUSTOMIZED_USER",
            "ad_format": "SINGLE_VIDEO",
            "video_id": "{{video_id}}",
            "image_ids": [
                "{{image_id}}"
            ],
            "ad_text": "{{ad_text}}",
            "call_to_action": "{{call_to_action}}",
            "landing_page_url": "{{landing_page_url}}",
            "deeplink": "{{}}",
            "avatar_icon_web_uri": "{{avatar_icon_web_uri}}",
            "deeplink_type": "NORMAL",
            "app_name": "{{app_name}}",
            "display_name": "{{display_name}}"
        }
    ]
}'
```
---

<a id="ads-ad-get"></a>
### Ad Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/get/?advertiser_id={{advertiser_id}}&filtering={"ad_ids":["{{ad_ids}}"]}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `filtering` | `string` | Yes | Example: `{"ad_ids":["{{ad_ids}}"]}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/ad/get/?advertiser_id={{advertiser_id}}&filtering={\"ad_ids\":[\"{{ad_ids}}\"]}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="changelog"></a>
## Changelog

<a id="changelog-task-create"></a>
### Task Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/changelog/task/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
   "advertiser_id":{{advertiser_id}},
   "start_time":"2021-01-14 08:00:00",
   "end_time":"2021-02-13 08:00:00"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/changelog/task/create/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
   "advertiser_id":{{advertiser_id}},
   "start_time":"2021-01-14 08:00:00",
   "end_time":"2021-02-13 08:00:00"
}'
```
---

<a id="changelog-task-check"></a>
### Task check

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/changelog/task/check/?advertiser_id={{advertiser_Id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_Id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/changelog/task/check/?advertiser_id={{advertiser_Id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="changelog-task-download"></a>
### Task download

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/changelog/task/download/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/changelog/task/download/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="identity"></a>
## Identity

<a id="identity-identity-create"></a>
### Identity create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/identity/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "display_name": "testuser1",
    "image_uri": {{image_uri}}


}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/identity/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "display_name": "testuser1",
    "image_uri": {{image_uri}}


}'
```
---

<a id="identity-identity-get"></a>
### Identity get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/identity/get/?advertiser_id={{advertiser_id}}&identity_type={{identity_type}}&identity_authorized_bc_id={{identity_authorized_bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `identity_type` | `string` | Yes | Example: `{{identity_type}}` |
| `identity_authorized_bc_id` | `string` | Yes | Example: `{{identity_authorized_bc_id}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/identity/get/?advertiser_id={{advertiser_id}}&identity_type={{identity_type}}&identity_authorized_bc_id={{identity_authorized_bc_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="identity-identity-video"></a>
### Identity Video

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/identity/video/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "identity_id": {{identity_id}},
    "advertiser_id": {{advertiser_Id}},
    "identity_type": "TT_USER",
    "count": 1
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/identity/video/get/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "identity_id": {{identity_id}},
    "advertiser_id": {{advertiser_Id}},
    "identity_type": "TT_USER",
    "count": 1
}'
```
---

<a id="identity-identity-music-authorization"></a>
### Identity Music Authorization

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/identity/music/authorization/?identity_id={{identity_id}}&advertiser_id={{advertiser_id}}&identity_type=BC_AUTH_TT&video_id={{video_id}}&locations=["US"]&start_time=2021-03-01 00:00:00&end_time=2022-03-29 00:00:00&identity_authorized_bc_id={{identity_authorized_bc}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `identity_id` | `string` | Yes | Example: `{{identity_id}}` |
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `identity_type` | `string` | Yes | Example: `BC_AUTH_TT` |
| `video_id` | `string` | Yes | Example: `{{video_id}}` |
| `locations` | `string` | Yes | Example: `["US"]` |
| `start_time` | `string` | Yes | Example: `2021-03-01 00:00:00` |
| `end_time` | `string` | Yes | Example: `2022-03-29 00:00:00` |
| `identity_authorized_bc_id` | `string` | Yes | Example: `{{identity_authorized_bc}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/identity/music/authorization/?identity_id={{identity_id}}&advertiser_id={{advertiser_id}}&identity_type=BC_AUTH_TT&video_id={{video_id}}&locations=[\"US\"]&start_time=2021-03-01 00:00:00&end_time=2022-03-29 00:00:00&identity_authorized_bc_id={{identity_authorized_bc}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="identity-identity-video-info"></a>
### Identity Video Info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/identity/video/info/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "identity_id": {{identity_id}},
    "advertiser_id": {{advertiser_id}},
    "identity_type": "BC_AUTH_TT",
    "video_id": {{video_id}},
    "identity_authorized_bc_id": {{identity_authorized_bc_id}}
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/identity/video/info/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "identity_id": {{identity_id}},
    "advertiser_id": {{advertiser_id}},
    "identity_type": "BC_AUTH_TT",
    "video_id": {{video_id}},
    "identity_authorized_bc_id": {{identity_authorized_bc_id}}
}'
```
---

<a id="identity-identity-info"></a>
### Identity info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/identity/info/?advertiser_id={{advertiser_Id}}&identity_id={{identity_id}}&identity_type={{identity_type}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_Id}}` |
| `identity_id` | `string` | Yes | Example: `{{identity_id}}` |
| `identity_type` | `string` | Yes | Example: `{{identity_type}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/identity/info/?advertiser_id={{advertiser_Id}}&identity_id={{identity_id}}&identity_type={{identity_type}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="identity-identity-delete"></a>
### Identity delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/identity/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "display_name": "testuser1",
    "image_uri": {{image_uri}}


}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/identity/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "display_name": "testuser1",
    "image_uri": {{image_uri}}


}'
```
---

<a id="creator-marketplace"></a>
## Creator Marketplace

<a id="creator-marketplace-tcm-campaign-create"></a>
### TCM campaign create

**Method:** `POST`

**Endpoint:** `{{base_path}}/v1.3/tcm/campaign/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

| Field | Type | Required | Description | Value |
|---|---|---|---|---|
| `tcm_account_id` | `text` | Yes |  | `{{tcm_account_id}}` |
| `advertiser_id` | `text` | Yes |  | `{{advertiser_id}}` |
| `contact_email` | `text` | Yes |  | `{{contact_email}}` |
| `campaign_name` | `text` | Yes |  | `{{campaign_name}}` |
| `contact_name` | `text` | Yes |  | `{{contact_name}}|` |
| `brand_name` | `text` | Yes |  | `{{brand_name}}` |
| `main_goal` | `text` | Yes |  | `{{main_goal}}` |
| `brand_brief` | `text` | Yes |  | `{{brand_brief}}` |
| `negotiate_payment` | `text` | Yes |  | `false` |
| `brand_website` | `text` | Yes |  | `{{brand_website}}` |
| `brand_description` | `text` | Yes |  | `{{brand_description}}` |
| `product_name` | `text` | Yes |  | `{{product_name}}` |
| `industry_id` | `text` | Yes |  | `{{industry_id}}` |
| `proposed_payment` | `text` | Yes |  | `{{proposed_payment}}` |
##### Example Request (curl)

```bash
curl -X POST "{{base_path}}/v1.3/tcm/campaign/create/" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-similar-creators"></a>
### TCM similar creators

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/similar/creator/?tcm_account_id={{tcm_account_id}}&handle_name={{handle_name}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
| `handle_name` | `string` | Yes | Example: `{{handle_name}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tcm/similar/creator/?tcm_account_id={{tcm_account_id}}&handle_name={{handle_name}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-spark-ad-status-get"></a>
### TCM spark ad status get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/spark_ad/status/get/?tcm_account_id={{tcm_account_id}}&order_id={{order_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
| `order_id` | `string` | Yes | Example: `{{order_id}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tcm/spark_ad/status/get/?tcm_account_id={{tcm_account_id}}&order_id={{order_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-spark-ad-apply"></a>
### TCM spark ad apply

**Method:** `POST`

**Endpoint:** `{{business_api}}/v1.3/tcm/spark_ad/apply/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tcm_account_id": {{tcm_account_id}},
    "order_id": {{order_id}},
    "authorization_days": 7
}
```
##### Example Request (curl)

```bash
curl -X POST "{{business_api}}/v1.3/tcm/spark_ad/apply/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tcm_account_id": {{tcm_account_id}},
    "order_id": {{order_id}},
    "authorization_days": 7
}'
```
---

<a id="creator-marketplace-tcm-video-audit-status-update"></a>
### TCM video audit status update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/video/audit_status/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tcm_account_id": "{{tcm_account_id}}",
    "order_id":{{order_id}},
    "operation_type": "REJECT"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/tcm/video/audit_status/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tcm_account_id": "{{tcm_account_id}}",
    "order_id":{{order_id}},
    "operation_type": "REJECT"
}'
```
---

<a id="creator-marketplace-tcm-video-audit-status"></a>
### TCM video audit status

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/video/audit_status/get/?tcm_account_id={{tcm_account_id}}&order_id={{order_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
| `order_id` | `string` | Yes | Example: `{{order_id}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tcm/video/audit_status/get/?tcm_account_id={{tcm_account_id}}&order_id={{order_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-campaign-get"></a>
### TCM campaign get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/campaign/get/?tcm_account_id={{tcm_account_id}}&filter={"campaign_ids": [{{campaign_id}}]]}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
| `filter` | `string` | Yes | Example: `{"campaign_ids": [{{campaign_id}}]]}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tcm/campaign/get/?tcm_account_id={{tcm_account_id}}&filter={\"campaign_ids\": [{{campaign_id}}]]}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-order-create"></a>
### TCM order create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/order/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}},
    "invited_creator_ids": [{{creator_ids}}],
    "order_infos": [
        {
            "currency": "USD",
            "budget": 45,
            "order_source": 2
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/tcm/order/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}},
    "invited_creator_ids": [{{creator_ids}}],
    "order_infos": [
        {
            "currency": "USD",
            "budget": 45,
            "order_source": 2
        }
    ]
}'
```
---

<a id="creator-marketplace-tcm-order-update"></a>
### TCM order update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/order/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}},
    "order_id": {{order_id}},
    "status": "CANCEL",
    "cancel_type": "ADVERTISER_DENIED",
    "cancel_reason_enum": ["DENY_REASON_OTHER"],
    "cancel_reason": "Did not need it.",
    "order_source": 1
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/tcm/order/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}},
    "order_id": {{order_id}},
    "status": "CANCEL",
    "cancel_type": "ADVERTISER_DENIED",
    "cancel_reason_enum": ["DENY_REASON_OTHER"],
    "cancel_reason": "Did not need it.",
    "order_source": 1
}'
```
---

<a id="creator-marketplace-tcm-campaign-creator-update"></a>
### TCM campaign Creator Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/order/update/creator/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}},
    "creator_id": {{creator_id}},
    "order_id": {{order_id}},
    "status": "ACCEPT"

}

```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/tcm/order/update/creator/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}},
    "creator_id": {{creator_id}},
    "order_id": {{order_id}},
    "status": "ACCEPT"

}
'
```
---

<a id="creator-marketplace-tcm-order-get"></a>
### TCM order get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/order/get/?tcm_account_id={{tcm_account_id}}&filtering={"tcm_order_ids": [{{tcm_order_id}}]}&page=1&page_size=1`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
| `filtering` | `string` | Yes | Example: `{"tcm_order_ids": [{{tcm_order_id}}]}` |
| `page` | `string` | Yes | Example: `1` |
| `page_size` | `string` | Yes | Example: `1` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/tcm/order/get/?tcm_account_id={{tcm_account_id}}&filtering={\"tcm_order_ids\": [{{tcm_order_id}}]}&page=1&page_size=1" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-reports-get"></a>
### TCM reports Get

**Method:** `GET`

**Endpoint:** `{{vase_url}}/v1.3/tcm/report/get/?tcm_account_id={{tcm_account_id}}&data_level=CAMPAIGN&filtering=[{"field_name": "campaign_ids","filter_type": "IN","filter_value": {{campaign_ids}}}}]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
| `data_level` | `string` | Yes | Example: `CAMPAIGN` |
| `filtering` | `string` | Yes | Example: `[{"field_name": "campaign_ids","filter_type": "IN","filter_value": {{campaign_ids}}}}]` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "{{vase_url}}/v1.3/tcm/report/get/?tcm_account_id={{tcm_account_id}}&data_level=CAMPAIGN&filtering=[{\"field_name\": \"campaign_ids\",\"filter_type\": \"IN\",\"filter_value\": {{campaign_ids}}}}]" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-creator-discover"></a>
### TCM creator discover

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/creator/discover/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tcm_account_id": {{tcm_account_id}},
    "country_code": "US",
    "fast_growing": true
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/tcm/creator/discover/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tcm_account_id": {{tcm_account_id}},
    "country_code": "US",
    "fast_growing": true
}'
```
---

<a id="creator-marketplace-tcm-campaign-code-create"></a>
### TCM campaign code create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/campaign/code/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}}

}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/tcm/campaign/code/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}}

}'
```
---

<a id="creator-marketplace-tcm-campaign-delete"></a>
### TCM campaign delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/tcm/campaign/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/tcm/campaign/delete/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tcm_account_id": {{tcm_account_id}},
    "campaign_id": {{campaign_id}}
}'
```
---

<a id="creator-marketplace-tcm-creator-authorized"></a>
### TCM Creator authorized

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/authorized/?creator_id={{creator_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `creator_id` | `string` | Yes | Example: `{{creator_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/authorized/?creator_id={{creator_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-creator-invite"></a>
### TCM Creator invite

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/invite/?handler_names={{["handle_name"]}}&tcm_account_id={{tcm_account_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `handler_names` | `string` | Yes | Example: `{{["handle_name"]}}` |
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/invite/?handler_names={{[\"handle_name\"]}}&tcm_account_id={{tcm_account_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-creator-status-get"></a>
### TCM Creator status get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/status/get/?handler_names={{["handle_name"]}}&tcm_account_id={{tcm_account_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `handler_names` | `string` | Yes | Example: `{{["handle_name"]}}` |
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/status/get/?handler_names={{[\"handle_name\"]}}&tcm_account_id={{tcm_account_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-creator-public-insights"></a>
### TCM Creator public insights

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/public/?handle_name={{handle_name}}&tcm_account_id={{tcm_account_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `handle_name` | `string` | Yes | Example: `{{handle_name}}` |
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/public/?handle_name={{handle_name}}&tcm_account_id={{tcm_account_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-creator-public-video-insights"></a>
### TCM Creator public video insights

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/public/video/list/?handle_name={{handle_name}}&tcm_account_id={{tcm_account_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `handle_name` | `string` | Yes | Example: `{{handle_name}}` |
| `tcm_account_id` | `string` | Yes | Example: `{{tcm_account_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/public/video/list/?handle_name={{handle_name}}&tcm_account_id={{tcm_account_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="creator-marketplace-tcm-creator-authorized-video-list"></a>
### TCM Creator authorized video list

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/authorized/video/list/?creator_id={{creator_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{Access-Token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `creator_id` | `string` | Yes | Example: `{{creator_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/tcm/creator/authorized/video/list/?creator_id={{creator_id}}" \
  -H "Access-Token: {{Access-Token}}"
```
---

<a id="bc-payments"></a>
## BC payments

<a id="bc-payments-advertiser-balance-get"></a>
### Advertiser Balance Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/advertiser/balance/get/?bc_id={{bc_id}}&page=1&page_size=5`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `page` | `string` | Yes | Example: `1` |
| `page_size` | `string` | Yes | Example: `5` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/advertiser/balance/get/?bc_id={{bc_id}}&page=1&page_size=5" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-payments-advertiser-transaction-get"></a>
### Advertiser Transaction Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/advertiser/transaction/get/?bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/advertiser/transaction/get/?bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-payments-bc-balance-get"></a>
### BC Balance Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/bc/balance/get/?bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/bc/balance/get/?bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-payments-bc-transfer"></a>
### Bc Transfer

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/bc/transfer/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "bc_id": "{{bc_id}}",
    "transfer_type": "RECHARGE"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/bc/transfer/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "bc_id": "{{bc_id}}",
    "transfer_type": "RECHARGE"
}'
```
---

<a id="bc-payments-bc-transaction-get"></a>
### BC Transaction Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/transaction/get/?bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/transaction/get/?bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="ad-review"></a>
## Ad Review

<a id="ad-review-adgroup-review"></a>
### Adgroup review

**Method:** `GET`

**Endpoint:** `{{base_info}}/v1.3/adgroup/review_info/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id":{{advertiser_id}},
    "adgroup_ids":[{{adgroup_ids}}]
}
```
##### Example Request (curl)

```bash
curl -X GET "{{base_info}}/v1.3/adgroup/review_info/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id":{{advertiser_id}},
    "adgroup_ids":[{{adgroup_ids}}]
}'
```
---

<a id="ad-review-adgroup-review-info"></a>
### Adgroup Review Info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/review_info/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id":{{advertiser_id}},
    "ad_ids":{{ad_ids}}
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/ad/review_info/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id":{{advertiser_id}},
    "ad_ids":{{ad_ids}}
}'
```
---

<a id="ad-review-adgroup-appeal"></a>
### Adgroup Appeal

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/appeal/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "adgroup_id": {{adgroup_id}},
    "advertiser_id": {{advertiser_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/adgroup/appeal/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "adgroup_id": {{adgroup_id}},
    "advertiser_id": {{advertiser_id}}
}'
```
---

<a id="ad-groups"></a>
## Ad Groups

<a id="ad-groups-adgroup-update"></a>
### Adgroup Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "adgroup_name": "{{adgroup_name}}",
    "adgroup_id": "{{adgroup_id}}",
    "budget": 20,
    "conversion_bid_price": 0.3
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/adgroup/update/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "adgroup_name": "{{adgroup_name}}",
    "adgroup_id": "{{adgroup_id}}",
    "budget": 20,
    "conversion_bid_price": 0.3
}'
```
---

<a id="ad-groups-adgroup-update-status"></a>
### Adgroup Update Status

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/status/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "adgroup_ids": {{adgroup_ids}},
    "operation_status": "ENABLE"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/adgroup/status/update/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "adgroup_ids": {{adgroup_ids}},
    "operation_status": "ENABLE"
}'
```
---

<a id="ad-groups-adgroup-update-budget"></a>
### Adgroup Update Budget

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/adgroup/budget/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "budget": [
        {
            "adgroup_id": {{adgroup_id}},
            "budget": 30
        }
    ],
    "scheduled_budget": [
        {
            "adgroup_id": {{adgroup_id}},
            "scheduled_budget": 40
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/adgroup/budget/update/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "budget": [
        {
            "adgroup_id": {{adgroup_id}},
            "budget": 30
        }
    ],
    "scheduled_budget": [
        {
            "adgroup_id": {{adgroup_id}},
            "scheduled_budget": 40
        }
    ]
}'
```
---

<a id="ad-groups-ad-audience-size-estimate"></a>
### Ad Audience Size Estimate

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/ad/audience_size/estimate/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "placement_type": "PLACEMENT_TYPE_AUTOMATIC",
    "objective_type": "REACH",
    "optimization_goal": "CLICK",
    "location_ids": [
        {{location_ids}}
    ],
    "auto_targeting_enabled": true
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/ad/audience_size/estimate/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "placement_type": "PLACEMENT_TYPE_AUTOMATIC",
    "objective_type": "REACH",
    "optimization_goal": "CLICK",
    "location_ids": [
        {{location_ids}}
    ],
    "auto_targeting_enabled": true
}'
```
---

<a id="ad-groups-adgroup-create"></a>
### Adgroup Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-token` | `{{access_token}}` | Yes |
| `content-type` | `application/json` | Yes |
##### Request Body

```json
 {
     "advertiser_id": "{{advertiser_id}}",
     "campaign_id": "{{campaign_id}}",
     "adgroup_name": "test_adgroup_name",
     "budget": 100,
     "budget_mode": "BUDGET_MODE_TOTAL",
     "schedule_type": "SCHEDULE_START_END",
     "schedule_start_time": "2024-05-14 13:09:20",
     "schedule_end_time": "2024-05-19 13:09:20",
     "pacing": "PACING_MODE_SMOOTH",
     "billing_event": "OCPM",
     "location_ids": [
         "{{location_id}}"
     ],
     "promotion_type": "WEBSITE",
     "optimization_goal": "CONVERT",
     "placement_type": "PLACEMENT_TYPE_AUTOMATIC",
     "promotion_website_type": "UNSET",
     "app_id": "{{app_id}}",
     "operating_systems": [
         "ANDROID"
     ],
     "pixel_id": "{{pixel_id}}",
     "optimization_event": "FORM",
     "click_attribution_window": "TWENTY_EIGHT_DAYS",
     "view_attribution_window": "ONE_DAY",
     "attribution_event_count": "EVERY"
 }
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/adgroup/create/" \
  -H "Access-token: {{access_token}}" \
  -H "content-type: application/json" \
  --data-raw ' {
     "advertiser_id": "{{advertiser_id}}",
     "campaign_id": "{{campaign_id}}",
     "adgroup_name": "test_adgroup_name",
     "budget": 100,
     "budget_mode": "BUDGET_MODE_TOTAL",
     "schedule_type": "SCHEDULE_START_END",
     "schedule_start_time": "2024-05-14 13:09:20",
     "schedule_end_time": "2024-05-19 13:09:20",
     "pacing": "PACING_MODE_SMOOTH",
     "billing_event": "OCPM",
     "location_ids": [
         "{{location_id}}"
     ],
     "promotion_type": "WEBSITE",
     "optimization_goal": "CONVERT",
     "placement_type": "PLACEMENT_TYPE_AUTOMATIC",
     "promotion_website_type": "UNSET",
     "app_id": "{{app_id}}",
     "operating_systems": [
         "ANDROID"
     ],
     "pixel_id": "{{pixel_id}}",
     "optimization_event": "FORM",
     "click_attribution_window": "TWENTY_EIGHT_DAYS",
     "view_attribution_window": "ONE_DAY",
     "attribution_event_count": "EVERY"
 }'
```
---

<a id="ad-groups-adgroup-get"></a>
### Adgroup Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/get/?advertiser_id={{advertiser_id}}&page_size=100&page=1&filtering={"adgroup_ids":["{{adgroup_id}}"]}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{Access-Token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `page_size` | `string` | Yes | Example: `100` |
| `page` | `string` | Yes | Example: `1` |
| `filtering` | `string` | Yes | Example: `{"adgroup_ids":["{{adgroup_id}}"]}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/adgroup/get/?advertiser_id={{advertiser_id}}&page_size=100&page=1&filtering={\"adgroup_ids\":[\"{{adgroup_id}}\"]}" \
  -H "Access-Token: {{Access-Token}}"
```
---

<a id="ad-groups-adgroup-quota"></a>
### Adgroup Quota

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/adgroup/get/?advertiser_id={{advertiser_id}}&page_size=100&page=1&filtering={"adgroup_ids":["{{adgroup_id}}"]}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{Access-Token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `page_size` | `string` | Yes | Example: `100` |
| `page` | `string` | Yes | Example: `1` |
| `filtering` | `string` | Yes | Example: `{"adgroup_ids":["{{adgroup_id}}"]}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/adgroup/get/?advertiser_id={{advertiser_id}}&page_size=100&page=1&filtering={\"adgroup_ids\":[\"{{adgroup_id}}\"]}" \
  -H "Access-Token: {{Access-Token}}"
```
---

<a id="campaign"></a>
## Campaign

<a id="campaign-status-update"></a>
### Status update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/status/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "campaign_ids": {{campaign_ids}},
    "operation_status": "ENABLE"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/campaign/status/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "campaign_ids": {{campaign_ids}},
    "operation_status": "ENABLE"
}'
```
---

<a id="campaign-quota-get"></a>
### Quota Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/quota/get/?advertiser_id={{advertiser_id}}&app_id={{app_id}}&campaign_id={{campaign_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `app_id` | `string` | Yes | Example: `{{app_id}}` |
| `campaign_id` | `string` | Yes | Example: `{{campaign_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/campaign/quota/get/?advertiser_id={{advertiser_id}}&app_id={{app_id}}&campaign_id={{campaign_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="campaign-campaign-update"></a>
### Campaign update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "campaign_id": {{campaign_id}},
    "campaign_name": "test_capaign_name",
    "budget": 50.5
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/campaign/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "campaign_id": {{campaign_id}},
    "campaign_name": "test_capaign_name",
    "budget": 50.5
}'
```
---

<a id="campaign-campaign-create"></a>
### Campaign create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-token` | `{{access_token}}` | Yes |
| `content-type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "campaign_name": "test_capaign_name",
    "objective_type": "TRAFFIC",
    "budget_mode": "BUDGET_MODE_TOTAL",
    "budget": 50
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/campaign/create/" \
  -H "Access-token: {{access_token}}" \
  -H "content-type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "campaign_name": "test_capaign_name",
    "objective_type": "TRAFFIC",
    "budget_mode": "BUDGET_MODE_TOTAL",
    "budget": 50
}'
```
---

<a id="campaign-campaign-get"></a>
### Campaign get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/get/?advertiser_id={{advertiser_Id}}&exclude_field_types_in_response=["NULL_FIELD"]&filtering={"campaign_ids": ["{{campaign_id}}"]}&page=1&page_size=10`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_Id}}` |
| `exclude_field_types_in_response` | `string` | Yes | Example: `["NULL_FIELD"]` |
| `filtering` | `string` | Yes | Example: `{"campaign_ids": ["{{campaign_id}}"]}` |
| `page` | `string` | Yes | Example: `1` |
| `page_size` | `string` | Yes | Example: `10` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/campaign/get/?advertiser_id={{advertiser_Id}}&exclude_field_types_in_response=[\"NULL_FIELD\"]&filtering={\"campaign_ids\": [\"{{campaign_id}}\"]}&page=1&page_size=10" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="campaign-campaign-status-update"></a>
### Campaign status update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/status/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "campaign_ids": [
        "{{campaign_id}}"
    ],
    "operation_status": "DISABLE",
    "postback_window_mode": "POSTBACK_WINDOW_MODE1"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/campaign/status/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "campaign_ids": [
        "{{campaign_id}}"
    ],
    "operation_status": "DISABLE",
    "postback_window_mode": "POSTBACK_WINDOW_MODE1"
}'
```
---

<a id="campaign-quota-info"></a>
### Quota Info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/quota/info/?advertiser_id={{advertiser_id}}&app_id={{app_id}}&has_advertiser_quota=True`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `app_id` | `string` | Yes | Example: `{{app_id}}` |
| `has_advertiser_quota` | `string` | Yes | Example: `True` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/campaign/quota/info/?advertiser_id={{advertiser_id}}&app_id={{app_id}}&has_advertiser_quota=True" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="events"></a>
## Events

<a id="events-pixel-create"></a>
### Pixel Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_apiv1.3/pixel/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "pixel_category": "ONLINE_STORE",
    "pixel_name": {{pixel_name}},
    "partner_name": {{partner_name}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_apiv1.3/pixel/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "pixel_category": "ONLINE_STORE",
    "pixel_name": {{pixel_name}},
    "partner_name": {{partner_name}}
}'
```
---

<a id="events-pixel-get"></a>
### Pixel Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_apiv1.3/pixel/list/?advertiser_id={{advertiser_id}}&page=1&order_by=LATEST_CREATE&name={{name}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `page` | `string` | Yes | Example: `1` |
| `order_by` | `string` | Yes | Example: `LATEST_CREATE` |
| `name` | `string` | Yes | Example: `{{name}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_apiv1.3/pixel/list/?advertiser_id={{advertiser_id}}&page=1&order_by=LATEST_CREATE&name={{name}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="events-pixel-update"></a>
### Pixel Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/pixel/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "pixel_name": {{pixel_name}},
    "pixel_id": {{pixel_id}},
    "advanced_matching_fields": {
        "EMAIL": true,
        "PHONE_NUMBER": true
    }
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/pixel/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "pixel_name": {{pixel_name}},
    "pixel_id": {{pixel_id}},
    "advanced_matching_fields": {
        "EMAIL": true,
        "PHONE_NUMBER": true
    }
}'
```
---

<a id="events-pixel-event-create"></a>
### Pixel event create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/pixel/event/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "pixel_id": {{pixel_id}},
    "pixel_events": [
        {
            "currency_value": "-1",
            "name": {{name}},
            "event_type": "ON_WEB_CART",
            "statistic_type": "ONCE",
            "rules": [
                {
                    "variable": "ELEMENT",
                    "operator": "OPERATORTYPE_EQUALS",
                    "trigger": "TRIGGERTYPE_CLICK",
                    "value": {{value}}
                }
            ]
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/pixel/event/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "pixel_id": {{pixel_id}},
    "pixel_events": [
        {
            "currency_value": "-1",
            "name": {{name}},
            "event_type": "ON_WEB_CART",
            "statistic_type": "ONCE",
            "rules": [
                {
                    "variable": "ELEMENT",
                    "operator": "OPERATORTYPE_EQUALS",
                    "trigger": "TRIGGERTYPE_CLICK",
                    "value": {{value}}
                }
            ]
        }
    ]
}'
```
---

<a id="events-pixel-event-delete"></a>
### Pixel event delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/pixel/event/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "event_id": {{event_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/pixel/event/delete/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "event_id": {{event_id}}
}'
```
---

<a id="events-pixel-event-update"></a>
### Pixel event update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/pixel/event/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "event_id": {{event_id}},
    "event_name": {{event_name}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/pixel/event/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "event_id": {{event_id}},
    "event_name": {{event_name}}
}'
```
---

<a id="events-pixel-stats"></a>
### Pixel stats

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/pixel/event/stats/?advertiser_id={{advertiser_id}}&pixel_ids=[{{pixel_ids}}]&date_range={"start_date":"2021-02-24","end_date":"2021-03-01"}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `pixel_ids` | `string` | Yes | Example: `[{{pixel_ids}}]` |
| `date_range` | `string` | Yes | Example: `{"start_date":"2021-02-24","end_date":"2021-03-01"}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/pixel/event/stats/?advertiser_id={{advertiser_id}}&pixel_ids=[{{pixel_ids}}]&date_range={\"start_date\":\"2021-02-24\",\"end_date\":\"2021-03-01\"}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="events-pixel-instant-page-event"></a>
### Pixel instant page event

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/pixel/instant_page/event/?advertiser_id={{advertiser_id}}&objective_type=CONVERSIONS&optimization_goal=CONVERT&is_retargeting=true`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `objective_type` | `string` | Yes | Example: `CONVERSIONS` |
| `optimization_goal` | `string` | Yes | Example: `CONVERT` |
| `is_retargeting` | `string` | Yes | Example: `true` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/pixel/instant_page/event/?advertiser_id={{advertiser_id}}&objective_type=CONVERSIONS&optimization_goal=CONVERT&is_retargeting=true" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="events-list-app"></a>
### List App

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/app/list/?advertiser_id={{advertiser_id}}&app_platform_ids=["com.zhiliaoapp.musically", {{app_platform_ids}}]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `app_platform_ids` | `string` | Yes | Example: `["com.zhiliaoapp.musically", {{app_platform_ids}}]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/app/list/?advertiser_id={{advertiser_id}}&app_platform_ids=[\"com.zhiliaoapp.musically\", {{app_platform_ids}}]" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="events-app-info"></a>
### App Info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/app/info/?advertiser_id={{advertiser_id}}&app_id={{app_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `app_id` | `string` | Yes | Example: `{{app_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/app/info/?advertiser_id={{advertiser_id}}&app_id={{app_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="events-create-app"></a>
### Create App

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/app/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "download_url": {{url}},
    "tracking_url": {
        "click_url": {{click_url}},
        "impression_url": ""
    },
    "partner": "Salesforce",
    "enable_retargeting": "NON_RETARGETING"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/app/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "download_url": {{url}},
    "tracking_url": {
        "click_url": {{click_url}},
        "impression_url": ""
    },
    "partner": "Salesforce",
    "enable_retargeting": "NON_RETARGETING"
}'
```
---

<a id="events-update-app"></a>
### Update App

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/app/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "app_id": {{app_id}},
    "download_url": {{ur}},
    "tracking_url": {
        "click_url": {{click_url}},
        "impression_url": ""
    },
    "partner": "Salesforce",
    "enable_retargeting": "NON_RETARGETING",
    "platform": "IOS"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/app/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "app_id": {{app_id}},
    "download_url": {{ur}},
    "tracking_url": {
        "click_url": {{click_url}},
        "impression_url": ""
    },
    "partner": "Salesforce",
    "enable_retargeting": "NON_RETARGETING",
    "platform": "IOS"
}'
```
---

<a id="events-app-external-action"></a>
### App external action

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/app/optimization_event/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "app_id": {{app_id}},
    "placement": [
        "PLACEMENT_TIKTOK",
        "PLACEMENT_TOPBUZZ",
        "PLACEMENT_HELO",
        "PLACEMENT_PANGLE"
    ],
    "objective": "APP_INSTALL",
    "available_only": false,
    "optimization_goal": "IN_APP_EVENT",
    "is_skan": false
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/app/optimization_event/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "app_id": {{app_id}},
    "placement": [
        "PLACEMENT_TIKTOK",
        "PLACEMENT_TOPBUZZ",
        "PLACEMENT_HELO",
        "PLACEMENT_PANGLE"
    ],
    "objective": "APP_INSTALL",
    "available_only": false,
    "optimization_goal": "IN_APP_EVENT",
    "is_skan": false
}'
```
---

<a id="events-app-optimization-event-retargeting"></a>
### App optimization event retargeting

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/app/optimization_event/retargeting/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "app_id": {{app}}
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/app/optimization_event/retargeting/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "app_id": {{app}}
}'
```
---

<a id="events-appevent-track"></a>
### AppEvent Track

**Method:** `POST`

**Endpoint:** `{{open_api}}/v1.3/app/track/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tiktok_app_id": {{tiktok_app_id}},
    "event": "ADD_TO_CART",
    "timestamp": "2020-09-17T19:49:27Z",
    "context": {
        "app": {
            "id": "123",
            "name": {{name}},
            "namespace": {{namespace}},
            "version": {{version}},
            "build": "122",
            "tiktok_app_ids": [
                "123",
                "456"
            ]
        },
        "device": {
            "att_status": "DENIED",
            "platform": "iOS",
            "idfa": {{idfa}},
            "idfv": "XXXXXXXX–XXXXXXXXXXXXXXXX",
            "gaid": {{gaid}}
        },
        "locale": "zh-CN",
        "ip": {{ip}},
        "user_agent": {{user_agent}},
        "user": {
            "anonymous_id": "12345678",
            "external_id": "12345678",
            "phone_number": {{phone_number}},
            "email": {{email}},
            "pgchid": "pgchid"
        },
        "library": {
            "name": {{name}},
            "version": "2"
        },
        "ori_attribution_partner": "FB",
        "origin_url": "ads.tiktok.com",
        "ad": {
            "callback": {{callback}},
            "isRetargeting": "false",
            "campaign_id": {{cmapaign_id}},
            "attributed": "true",
            "ad_id": {{ad_id}},
            "attributionType": "click_through",
            "creative_id": {{creative_id}},
            "attribution_provider": "mmp"
        },
        "location": {
            "country": "ID",
            "city": "Tanjung Riau"
        }
    },
    "properties": {
        "contents": [
            {
                "price": 8,
                "quantity": 2,
                "content_type": "socks",
                "content_id": {{content_id}}
            },
            {
                "price": 30,
                "quantity": 1,
                "content_type": "dress",
                "content_id": {{content_id}}
            }
        ],
        "currency": "USD",
        "value": 10,
        "quantity": 5,
        "price": 9.9
    },
    "event_source": "APP_EVENTS_API",
    "partner_name": "Segment",
    "test_event_code": "VIDMOB"
}
```
##### Example Request (curl)

```bash
curl -X POST "{{open_api}}/v1.3/app/track/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tiktok_app_id": {{tiktok_app_id}},
    "event": "ADD_TO_CART",
    "timestamp": "2020-09-17T19:49:27Z",
    "context": {
        "app": {
            "id": "123",
            "name": {{name}},
            "namespace": {{namespace}},
            "version": {{version}},
            "build": "122",
            "tiktok_app_ids": [
                "123",
                "456"
            ]
        },
        "device": {
            "att_status": "DENIED",
            "platform": "iOS",
            "idfa": {{idfa}},
            "idfv": "XXXXXXXX–XXXXXXXXXXXXXXXX",
            "gaid": {{gaid}}
        },
        "locale": "zh-CN",
        "ip": {{ip}},
        "user_agent": {{user_agent}},
        "user": {
            "anonymous_id": "12345678",
            "external_id": "12345678",
            "phone_number": {{phone_number}},
            "email": {{email}},
            "pgchid": "pgchid"
        },
        "library": {
            "name": {{name}},
            "version": "2"
        },
        "ori_attribution_partner": "FB",
        "origin_url": "ads.tiktok.com",
        "ad": {
            "callback": {{callback}},
            "isRetargeting": "false",
            "campaign_id": {{cmapaign_id}},
            "attributed": "true",
            "ad_id": {{ad_id}},
            "attributionType": "click_through",
            "creative_id": {{creative_id}},
            "attribution_provider": "mmp"
        },
        "location": {
            "country": "ID",
            "city": "Tanjung Riau"
        }
    },
    "properties": {
        "contents": [
            {
                "price": 8,
                "quantity": 2,
                "content_type": "socks",
                "content_id": {{content_id}}
            },
            {
                "price": 30,
                "quantity": 1,
                "content_type": "dress",
                "content_id": {{content_id}}
            }
        ],
        "currency": "USD",
        "value": 10,
        "quantity": 5,
        "price": 9.9
    },
    "event_source": "APP_EVENTS_API",
    "partner_name": "Segment",
    "test_event_code": "VIDMOB"
}'
```
---

<a id="events-appevent-batch"></a>
### AppEvent Batch

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_apii/v1.3/app/batch/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "tiktok_app_id": {{tiktok_app_id}},
    "batch": [
        {
            "type": "track",
            "event": "ADD_TO_CART",
            "timestamp": "2020-09-17T19:49:27Z",
            "context": {
                "app": {
                    "id": "123",
                    "name": {{name}},
                    "namespace": {{namespace}},
                    "version": {{version}},
                    "build": "122",
                    "tiktok_app_ids": [
                        "123",
                        "456"
                    ]
                },
                "device": {
                    "att_status": "DENIED",
                    "platform": "iOS",
                    "idfa": {{idfa}},
                    "idfv": "XXXXXXXX–XXXXXXXXXXXXXXXX",
                    "gaid": {{gaid}}
                },
                "locale": "zh-CN",
                "ip": {{ip}},
                "user_agent": {{user_agent}},
                "user": {
                    "anonymous_id": "12345678",
                    "external_id": {{external_id}},
                    "phone_number": {{phone_number}},
                    "email": {{email_id}},
                    "pgchid": "pgchid"
                },
                "library": {
                    "name": {{name}},
                    "version": "2"
                },
                "ori_attribution_partner": "FB",
                "origin_url": "ads.tiktok.com",
                "ad": {
                    "callback": {{callback}},
                    "isRetargeting": "false",
                    "campaign_id": {{campaign_id}},
                    "attributed": "true",
                    "ad_id": {{ad_id}},
                    "attributionType": "click_through",
                    "creative_id": {{creative_id}},
                    "attribution_provider": "mmp"
                },
                "location": {
                    "country": "ID",
                    "city": "Tanjung Riau"
                }
            },
            "properties": {
                "contents": [
                    {
                        "price": 8,
                        "quantity": 2,
                        "content_type": "socks",
                        "content_id": {{content_id}}
                    },
                    {
                        "price": 30,
                        "quantity": 1,
                        "content_type": "dress",
                        "content_id": {{content_id}}
                    }
                ],
                "currency": "USD",
                "value": 10,
                "quantity": 5,
                "price": 9.9
            }
        }
    ],
    "event_source": "APP_EVENTS_API",
    "partner_name": "Segment",
    "test_event_code": "VIDMOB"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_apii/v1.3/app/batch/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "tiktok_app_id": {{tiktok_app_id}},
    "batch": [
        {
            "type": "track",
            "event": "ADD_TO_CART",
            "timestamp": "2020-09-17T19:49:27Z",
            "context": {
                "app": {
                    "id": "123",
                    "name": {{name}},
                    "namespace": {{namespace}},
                    "version": {{version}},
                    "build": "122",
                    "tiktok_app_ids": [
                        "123",
                        "456"
                    ]
                },
                "device": {
                    "att_status": "DENIED",
                    "platform": "iOS",
                    "idfa": {{idfa}},
                    "idfv": "XXXXXXXX–XXXXXXXXXXXXXXXX",
                    "gaid": {{gaid}}
                },
                "locale": "zh-CN",
                "ip": {{ip}},
                "user_agent": {{user_agent}},
                "user": {
                    "anonymous_id": "12345678",
                    "external_id": {{external_id}},
                    "phone_number": {{phone_number}},
                    "email": {{email_id}},
                    "pgchid": "pgchid"
                },
                "library": {
                    "name": {{name}},
                    "version": "2"
                },
                "ori_attribution_partner": "FB",
                "origin_url": "ads.tiktok.com",
                "ad": {
                    "callback": {{callback}},
                    "isRetargeting": "false",
                    "campaign_id": {{campaign_id}},
                    "attributed": "true",
                    "ad_id": {{ad_id}},
                    "attributionType": "click_through",
                    "creative_id": {{creative_id}},
                    "attribution_provider": "mmp"
                },
                "location": {
                    "country": "ID",
                    "city": "Tanjung Riau"
                }
            },
            "properties": {
                "contents": [
                    {
                        "price": 8,
                        "quantity": 2,
                        "content_type": "socks",
                        "content_id": {{content_id}}
                    },
                    {
                        "price": 30,
                        "quantity": 1,
                        "content_type": "dress",
                        "content_id": {{content_id}}
                    }
                ],
                "currency": "USD",
                "value": 10,
                "quantity": 5,
                "price": 9.9
            }
        }
    ],
    "event_source": "APP_EVENTS_API",
    "partner_name": "Segment",
    "test_event_code": "VIDMOB"
}'
```
---

<a id="events-pixel-events-track-prod"></a>
### Pixel Events Track prod

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/pixel/track/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "pixel_code": {{pixel_code}},
    "event": "Purchase",
    "event_id": "123asdios_1234",
    "limited_data_use": true,
    "opt_out": false,
    "data_processing_options": [
        "option1"
    ],
    "data_processing_options_country": 1,
    "data_processing_options_state": 0,
    "timestamp": "2020-09-17T19:49:27Z",
    "context": {
        "ad": {
            "callback": {{callback}}
        },
        "page": {
            "url": {{url}},
            "referrer": {{referral_url}}
        },
        "user": {
            "email": {{email}},
            "phone_number": {{phone_number}},
            "external_id": "fb123",
            "lead_id": "123",
            "subscription_id": "123",
            "lead_event_source": "web",
            "ttp": "123"
        },
        "user_agent": "Mozilla/5.0 (platform; rv:geckoversion) Gecko/geckotrail Firefox/firefoxversion",
        "ip": {{ip}}
    },
    "properties": {
        "contents": [
            {
                "price": 8,
                "quantity": 2,
                "content_type": "socks",
                "content_id": {{content_id}}
            },
            {
                "price": 30,
                "quantity": 1,
                "content_type": "dress",
                "content_id": {{content_id}},
                "status": "submitted",
                "product_url": "www.tiktok.com",
                "image_url": "image_1",
                "availability": "in stock",
                "brand": "Nike",
                "content_name": "name1",
                "content_category": "category"
            }
        ],
        "currency": "USD",
        "value": 46.00,
        "description": "test",
        "query": "test",
        "payment_breakdown": {},
        "affiliate_commission_total": {},
        "affiliate_commission_percent": 1.3,
        "checkin_date": "2022-01-01",
        "checkout_date": "2022-01-01",
        "num_people": 5,
        "num_children": 2,
        "hotel_city": "San Jose",
        "hotel_region": "CA",
        "hotel_country": "US",
        "departing_date": "2022-01-01",
        "returning_date": "2022-01-01",
        "flight_class": "UA8",
        "departing_airport": "SJC",
        "returning_airport": "SJC",
        "filght_city": "SJC",
        "flight_region": "CA",
        "flight_country": "US"
    },
    "event_source": "PHONE",
    "partner_name": "Segment",
    "test_event_code": "VIDMOB"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/pixel/track/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "pixel_code": {{pixel_code}},
    "event": "Purchase",
    "event_id": "123asdios_1234",
    "limited_data_use": true,
    "opt_out": false,
    "data_processing_options": [
        "option1"
    ],
    "data_processing_options_country": 1,
    "data_processing_options_state": 0,
    "timestamp": "2020-09-17T19:49:27Z",
    "context": {
        "ad": {
            "callback": {{callback}}
        },
        "page": {
            "url": {{url}},
            "referrer": {{referral_url}}
        },
        "user": {
            "email": {{email}},
            "phone_number": {{phone_number}},
            "external_id": "fb123",
            "lead_id": "123",
            "subscription_id": "123",
            "lead_event_source": "web",
            "ttp": "123"
        },
        "user_agent": "Mozilla/5.0 (platform; rv:geckoversion) Gecko/geckotrail Firefox/firefoxversion",
        "ip": {{ip}}
    },
    "properties": {
        "contents": [
            {
                "price": 8,
                "quantity": 2,
                "content_type": "socks",
                "content_id": {{content_id}}
            },
            {
                "price": 30,
                "quantity": 1,
                "content_type": "dress",
                "content_id": {{content_id}},
                "status": "submitted",
                "product_url": "www.tiktok.com",
                "image_url": "image_1",
                "availability": "in stock",
                "brand": "Nike",
                "content_name": "name1",
                "content_category": "category"
            }
        ],
        "currency": "USD",
        "value": 46.00,
        "description": "test",
        "query": "test",
        "payment_breakdown": {},
        "affiliate_commission_total": {},
        "affiliate_commission_percent": 1.3,
        "checkin_date": "2022-01-01",
        "checkout_date": "2022-01-01",
        "num_people": 5,
        "num_children": 2,
        "hotel_city": "San Jose",
        "hotel_region": "CA",
        "hotel_country": "US",
        "departing_date": "2022-01-01",
        "returning_date": "2022-01-01",
        "flight_class": "UA8",
        "departing_airport": "SJC",
        "returning_airport": "SJC",
        "filght_city": "SJC",
        "flight_region": "CA",
        "flight_country": "US"
    },
    "event_source": "PHONE",
    "partner_name": "Segment",
    "test_event_code": "VIDMOB"
}'
```
---

<a id="events-pixel-events-batch-prod"></a>
### Pixel Events Batch prod

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/pixel/batch/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "pixel_code": {{pixel_code}},
    "batch": [
        {
            "type": "track",
            "event": "Purchase",
            "event_id": "123asdios_1234",
            "limited_data_use": true,
            "opt_out": false,
            "data_processing_options": [
                "option1"
            ],
            "data_processing_options_country": 1,
            "data_processing_options_state": 0,
            "timestamp": "2020-09-17T19:49:27Z",
            "context": {
                "ad": {
                    "callback": {{callback}}
                },
                "page": {
                    "url": {{url}},
                    "referrer": {{referral_url}}
                },
                "user": {
                    "email": {{email}},
                    "phone_number": {{phone_number}},
                    "external_id": "fb123",
                    "lead_id": "123",
                    "subscription_id": "123",
                    "lead_event_source": "web",
                    "ttp": "123"
                },
                "user_agent": {{user_agent}},
                "ip": {{ip}}
            },
            "properties": {
                "contents": [
                    {
                        "price": 8,
                        "quantity": 2,
                        "content_type": "socks",
                        "content_id": {{content_id}}
                    },
                    {
                        "price": 30,
                        "quantity": 1,
                        "content_type": "dress",
                        "content_id": {{content_id}},
                        "status": "submitted",
                        "product_url": "www.tiktok.com",
                        "image_url": "image_1",
                        "availability": "in stock",
                        "brand": "Nike",
                        "content_name": "name1",
                        "content_category": "category"
                    }
                ],
                "currency": "USD",
                "value": 46.00,
                "description": "test",
                "query": "test",
                "payment_breakdown": {},
                "affiliate_commission_total": {},
                "affiliate_commission_percent": 1.3,
                "checkin_date": "2022-01-01",
                "checkout_date": "2022-01-01",
                "num_people": 5,
                "num_children": 2,
                "hotel_city": "San Jose",
                "hotel_region": "CA",
                "hotel_country": "US",
                "departing_date": "2022-01-01",
                "returning_date": "2022-01-01",
                "flight_class": "UA8",
                "departing_airport": "SJC",
                "returning_airport": "SJC",
                "filght_city": "SJC",
                "flight_region": "CA",
                "flight_country": "US"
            }
        }
    ],
    "event_source": "PHONE",
    "partner_name": "Segment",
    "test_event_code": "VIDMOB",
    "data_tracking_options": "LDU"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/pixel/batch/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "pixel_code": {{pixel_code}},
    "batch": [
        {
            "type": "track",
            "event": "Purchase",
            "event_id": "123asdios_1234",
            "limited_data_use": true,
            "opt_out": false,
            "data_processing_options": [
                "option1"
            ],
            "data_processing_options_country": 1,
            "data_processing_options_state": 0,
            "timestamp": "2020-09-17T19:49:27Z",
            "context": {
                "ad": {
                    "callback": {{callback}}
                },
                "page": {
                    "url": {{url}},
                    "referrer": {{referral_url}}
                },
                "user": {
                    "email": {{email}},
                    "phone_number": {{phone_number}},
                    "external_id": "fb123",
                    "lead_id": "123",
                    "subscription_id": "123",
                    "lead_event_source": "web",
                    "ttp": "123"
                },
                "user_agent": {{user_agent}},
                "ip": {{ip}}
            },
            "properties": {
                "contents": [
                    {
                        "price": 8,
                        "quantity": 2,
                        "content_type": "socks",
                        "content_id": {{content_id}}
                    },
                    {
                        "price": 30,
                        "quantity": 1,
                        "content_type": "dress",
                        "content_id": {{content_id}},
                        "status": "submitted",
                        "product_url": "www.tiktok.com",
                        "image_url": "image_1",
                        "availability": "in stock",
                        "brand": "Nike",
                        "content_name": "name1",
                        "content_category": "category"
                    }
                ],
                "currency": "USD",
                "value": 46.00,
                "description": "test",
                "query": "test",
                "payment_breakdown": {},
                "affiliate_commission_total": {},
                "affiliate_commission_percent": 1.3,
                "checkin_date": "2022-01-01",
                "checkout_date": "2022-01-01",
                "num_people": 5,
                "num_children": 2,
                "hotel_city": "San Jose",
                "hotel_region": "CA",
                "hotel_country": "US",
                "departing_date": "2022-01-01",
                "returning_date": "2022-01-01",
                "flight_class": "UA8",
                "departing_airport": "SJC",
                "returning_airport": "SJC",
                "filght_city": "SJC",
                "flight_region": "CA",
                "flight_country": "US"
            }
        }
    ],
    "event_source": "PHONE",
    "partner_name": "Segment",
    "test_event_code": "VIDMOB",
    "data_tracking_options": "LDU"
}'
```
---

<a id="creative-insight"></a>
## Creative Insight

<a id="creative-insight-audit-machine-audit"></a>
### Audit Machine audit

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/audit/machine_audit/?advertiser_id={{advertiser_id}}&video_ids= ["{{video_id}}"]&image_ids= ["{{image_id}}"]&display_names= ["{{display_names}}"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `video_ids` | `string` | Yes | Example: ` ["{{video_id}}"]` |
| `image_ids` | `string` | Yes | Example: ` ["{{image_id}}"]` |
| `display_names` | `string` | Yes | Example: ` ["{{display_names}}"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/audit/machine_audit/?advertiser_id={{advertiser_id}}&video_ids= [\"{{video_id}}\"]&image_ids= [\"{{image_id}}\"]&display_names= [\"{{display_names}}\"]" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="automated-rules"></a>
## Automated rules

<a id="automated-rules-optimizer-rule-result-get"></a>
### Optimizer rule result get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/result/get/?advertiser_id={{advertiser_id}}&result_detail=[{"exec_id": "{{exec_id}}","rule_id": "{{rule_id}}" }]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `result_detail` | `string` | Yes | Example: `[{"exec_id": "{{exec_id}}","rule_id": "{{rule_id}}" }]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/result/get/?advertiser_id={{advertiser_id}}&result_detail=[{\"exec_id\": \"{{exec_id}}\",\"rule_id\": \"{{rule_id}}\" }]" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="automated-rules-optimizer-rule-result-list"></a>
### Optimizer rule result list

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/result/list/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/result/list/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="automated-rules-optimizer-rule-batch-bind"></a>
### Optimizer rule batch bind

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/batch_bind/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "bind_info": [
        {
            "rule_id": "{{rule_id}}",
            "dimension": "ADGROUP",
            "dimension_ids": [
                "{{dimension_ids}}"
            ],
            "bind_type": "BIND"
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/batch_bind/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "bind_info": [
        {
            "rule_id": "{{rule_id}}",
            "dimension": "ADGROUP",
            "dimension_ids": [
                "{{dimension_ids}}"
            ],
            "bind_type": "BIND"
        }
    ]
}'
```
---

<a id="automated-rules-optimizer-rule-update-status"></a>
### Optimizer rule update status

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/update/status/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "rule_ids": [
        "{{rule_ids}}"
    ],
    "operate_type": "TURN_OFF"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/update/status/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "rule_ids": [
        "{{rule_ids}}"
    ],
    "operate_type": "TURN_OFF"
}'
```
---

<a id="automated-rules-optimizer-rule-update"></a>
### Optimizer rule update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "rules": [
        {
            "apply_objects": [
                {
                    "dimension": "ADGROUP",
                    "dimension_ids": [
                        "{{dimension_ids}}"
                    ],
                    "pre_condition_type": "SELECTED"
                }
            ],
            "conditions": [
                {
                    "subject_type": "NO_CONDITION"
                }
            ],
            "actions": [
                {
                    "subject_type": "MESSAGE"
                }
            ],
            "notification": {
                "notification_type": "TASK_FINISH"
            },
            "rule_exec_info": {
                "exec_time_type": "PER_HALF_HOUR"
            },
            "name": "{{name}}",
            "rule_id": "{{rule_id}}"
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "rules": [
        {
            "apply_objects": [
                {
                    "dimension": "ADGROUP",
                    "dimension_ids": [
                        "{{dimension_ids}}"
                    ],
                    "pre_condition_type": "SELECTED"
                }
            ],
            "conditions": [
                {
                    "subject_type": "NO_CONDITION"
                }
            ],
            "actions": [
                {
                    "subject_type": "MESSAGE"
                }
            ],
            "notification": {
                "notification_type": "TASK_FINISH"
            },
            "rule_exec_info": {
                "exec_time_type": "PER_HALF_HOUR"
            },
            "name": "{{name}}",
            "rule_id": "{{rule_id}}"
        }
    ]
}'
```
---

<a id="automated-rules-optimizer-rule-create"></a>
### Optimizer rule create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "rules":[
        {
            "apply_objects": [
                {
                    "dimension": "ADGROUP",
                    "dimension_ids": [
                        "{{dimension_ids}}"
                    ],
                    "pre_condition_type": "SELECTED"
                }
            ],
            "conditions": [
                {
                    "subject_type": "NO_CONDITION"
                }
            ],
            "actions": [
                {
                    "subject_type": "MESSAGE"
                }
            ],
            "notification": {
                "notification_type": "TASK_FINISH"
            },
            "rule_exec_info": {
                "exec_time_type": "PER_HALF_HOUR"
            },
            "name": "{{name}}"
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/create/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "rules":[
        {
            "apply_objects": [
                {
                    "dimension": "ADGROUP",
                    "dimension_ids": [
                        "{{dimension_ids}}"
                    ],
                    "pre_condition_type": "SELECTED"
                }
            ],
            "conditions": [
                {
                    "subject_type": "NO_CONDITION"
                }
            ],
            "actions": [
                {
                    "subject_type": "MESSAGE"
                }
            ],
            "notification": {
                "notification_type": "TASK_FINISH"
            },
            "rule_exec_info": {
                "exec_time_type": "PER_HALF_HOUR"
            },
            "name": "{{name}}"
        }
    ]
}'
```
---

<a id="automated-rules-optimizer-rule-get"></a>
### Optimizer rule get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/get/?advertiser_id={{advertiser_id}}&rule_ids=["{{rule_ids}}"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `rule_ids` | `string` | Yes | Example: `["{{rule_ids}}"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/get/?advertiser_id={{advertiser_id}}&rule_ids=[\"{{rule_ids}}\"]" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="automated-rules-optimizer-rule-list"></a>
### Optimizer rule list

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/list/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/optimizer/rule/list/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="catalog"></a>
## Catalog

<a id="catalog-video-package"></a>
### Video package

<a id="catalog-video-package-catalog-video-package-create"></a>
#### Catalog video package create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/video_package/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "bc_id": "{{bc_id}}",
    "catalog_id": "{{catalog_id}}",
    "video_package_type": "THIRD_PARTY",
    "video_package_name": "{{video_package_name}}"
 
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/video_package/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "bc_id": "{{bc_id}}",
    "catalog_id": "{{catalog_id}}",
    "video_package_type": "THIRD_PARTY",
    "video_package_name": "{{video_package_name}}"
 
}'
```
---

<a id="catalog-video-package-catalog-video-package-get"></a>
#### Catalog video package get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/video_package/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/video_package/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-video-package-catalog-video-package-audit"></a>
#### Catalog video package audit

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/video_package/audit/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "bc_id": "{{bc_id}}",
    "catalog_id": "{{catalog_id}}",
    "shopping_ads_video_package_id": "{{shopping_ads_video_package_id}}",
    "template_video_url": "{{url}}"

}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/video_package/audit/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "bc_id": "{{bc_id}}",
    "catalog_id": "{{catalog_id}}",
    "shopping_ads_video_package_id": "{{shopping_ads_video_package_id}}",
    "template_video_url": "{{url}}"

}'
```
---

<a id="catalog-catalog-feed"></a>
### Catalog Feed

<a id="catalog-catalog-feed-catalog-feed-get"></a>
#### Catalog feed get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-feed-catalog-location-currency-get"></a>
#### Catalog location currency get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/location_currency/get/?catalog_id={{catalog_id}}&bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/location_currency/get/?catalog_id={{catalog_id}}&bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-feed-catalog-feed-log"></a>
#### Catalog feed log

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/log/?catalog_id={{catalog_id}}&bc_id={{bc_id}}&feed_id={{feed_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `feed_id` | `string` | Yes | Example: `{{feed_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/log/?catalog_id={{catalog_id}}&bc_id={{bc_id}}&feed_id={{feed_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-feed-catalog-feed-create"></a>
#### Catalog feed create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "catalog_id": "{{catalog_id}}",
    "bc_id": "{{bc_id}}",
    "feed_name": "feed_name",
    "update_mode": "OVERWRITE",
    "schedule_param": {
        "source":{
            "uri": "http://www.example.com",
            "username": "{{username}}",
            "password": "{{password}}"
        },
        "interval_type": "DAILY",
        "timezone": "Africa/Accra"
    }
   
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "catalog_id": "{{catalog_id}}",
    "bc_id": "{{bc_id}}",
    "feed_name": "feed_name",
    "update_mode": "OVERWRITE",
    "schedule_param": {
        "source":{
            "uri": "http://www.example.com",
            "username": "{{username}}",
            "password": "{{password}}"
        },
        "interval_type": "DAILY",
        "timezone": "Africa/Accra"
    }
   
}'
```
---

<a id="catalog-catalog-feed-catalog-feed-update"></a>
#### Catalog feed update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "catalog_id": "{{catalog_id}}",
    "bc_id": "{{bc_id}}",
    "feed_name": "feed_name",
    "update_mode": "OVERWRITE",
    "feed_id": "{{feed_id}}"

}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "catalog_id": "{{catalog_id}}",
    "bc_id": "{{bc_id}}",
    "feed_name": "feed_name",
    "update_mode": "OVERWRITE",
    "feed_id": "{{feed_id}}"

}'
```
---

<a id="catalog-catalog-feed-catalog-feed-delete"></a>
#### Catalog feed delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "catalog_id": "{{catalog_id}}",
    "bc_id": "{{bc_id}}",
    "feed_id": "{{feed_id}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/delete/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "catalog_id": "{{catalog_id}}",
    "bc_id": "{{bc_id}}",
    "feed_id": "{{feed_id}}"
}'
```
---

<a id="catalog-catalog-feed-catalog-feed-switch"></a>
#### Catalog feed switch

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/switch/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "catalog_id": "{{catalog_id}}",
    "bc_id": "{{bc_id}}",
    "feed_id": "{{feed_id}}",
    "status": "OFF"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/feed/switch/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "catalog_id": "{{catalog_id}}",
    "bc_id": "{{bc_id}}",
    "feed_id": "{{feed_id}}",
    "status": "OFF"
}'
```
---

<a id="catalog-catalog-capitalize"></a>
### Catalog capitalize

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/capitalize/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "bc_id":"{{bc_id}}",
    "catalog_id": "{{catalog_id}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/capitalize/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "bc_id":"{{bc_id}}",
    "catalog_id": "{{catalog_id}}"
}'
```
---

<a id="catalog-catalog-create"></a>
### Catalog create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "bc_id": "{{business_center_id}}",
    "name": "{{name}}",
    "catalog_type": "ECOM",
    "catalog_conf": {
        "currency": "USD",
        "region_code": "US",
        "channel": "CLIENT"
    }
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "bc_id": "{{business_center_id}}",
    "name": "{{name}}",
    "catalog_type": "ECOM",
    "catalog_conf": {
        "currency": "USD",
        "region_code": "US",
        "channel": "CLIENT"
    }
}'
```
---

<a id="catalog-catalog-update"></a>
### Catalog update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "name": "{{name}}"

}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "name": "{{name}}"

}'
```
---

<a id="catalog-catalog-delete"></a>
### Catalog delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}"

}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/delete/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}"

}'
```
---

<a id="catalog-catalog-get"></a>
### Catalog get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-product-get"></a>
### Catalog product get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/catalog/product/get/?bc_id={{bc_id}}&product_ids=["{{products_ids}}"]&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `product_ids` | `string` | Yes | Example: `["{{products_ids}}"]` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/catalog/product/get/?bc_id={{bc_id}}&product_ids=[\"{{products_ids}}\"]&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-product-log"></a>
### Catalog product log

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/product/log/?advertiser_id={{advertiser_id}}&feed_log_id={{feed_log_id}}&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `feed_log_id` | `string` | Yes | Example: `{{feed_log_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/product/log/?advertiser_id={{advertiser_id}}&feed_log_id={{feed_log_id}}&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-lexicon-get"></a>
### Catalog lexicon get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/lexicon/get/?advertiser_id={{advertiser_id}}&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/lexicon/get/?advertiser_id={{advertiser_id}}&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-available-country-get"></a>
### Catalog available country get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/available_country/get/?bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/available_country/get/?bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-product-upload"></a>
### Catalog product upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/product/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "products": [
        {
            "sku_id": "{{sku_id}}",
            "brand": "{{brand_name}}",
            "price_info": {
                "price": 1783.0,
                "sale_price_effective_date": "2022-01-01 00:00",
                "sale_price": 1783.0
            },
            "title": "{{Title}}",
            "product_detail": {
                "material": "cotton",
                "age_group": "NEW_BORN",
                "size": "small",
                "condition": "NEW",
                "gender": "UNISEX",
                "color": "LightPink",
                "pattern": "stripes6",
                "product_category": "Women > Shoes > Sandals >"
            },
            "availability": "IN_STOCK",
            "description": "Green Neon     Plain Other    Shoes",
            "image_url": "{{image_url}}",
            "additional_image_urls": [
                "{{additional_image_urls}}"
            ],
            "landing_page": {
                "android_app_name": "SHEIN-Fashion Shopping Online",
                "ios_url": "{{ios_url}}",
                "ipad_app_store_id": "",
                "iphone_app_store_id": "",
                "android_url": "{{android_url}}",
                "ios_app_store_id": "{{ios_app_store_id}}",
                "ios_app_name": "{{ios_app_name}}",
                "iphone_app_name": "",
                "ipad_app_name": "",
                "android_package": "{{android_package}}",
                "landing_page_url": "{{landing_page_url}}"
            }
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/product/upload/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "products": [
        {
            "sku_id": "{{sku_id}}",
            "brand": "{{brand_name}}",
            "price_info": {
                "price": 1783.0,
                "sale_price_effective_date": "2022-01-01 00:00",
                "sale_price": 1783.0
            },
            "title": "{{Title}}",
            "product_detail": {
                "material": "cotton",
                "age_group": "NEW_BORN",
                "size": "small",
                "condition": "NEW",
                "gender": "UNISEX",
                "color": "LightPink",
                "pattern": "stripes6",
                "product_category": "Women > Shoes > Sandals >"
            },
            "availability": "IN_STOCK",
            "description": "Green Neon     Plain Other    Shoes",
            "image_url": "{{image_url}}",
            "additional_image_urls": [
                "{{additional_image_urls}}"
            ],
            "landing_page": {
                "android_app_name": "SHEIN-Fashion Shopping Online",
                "ios_url": "{{ios_url}}",
                "ipad_app_store_id": "",
                "iphone_app_store_id": "",
                "android_url": "{{android_url}}",
                "ios_app_store_id": "{{ios_app_store_id}}",
                "ios_app_name": "{{ios_app_name}}",
                "iphone_app_name": "",
                "ipad_app_name": "",
                "android_package": "{{android_package}}",
                "landing_page_url": "{{landing_page_url}}"
            }
        }
    ]
}'
```
---

<a id="catalog-catalog-product-update"></a>
### Catalog product update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/product/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "products": [
        {
            "sku_id": "{{sku_id}}",
            "brand": "{{brand_name}}",
            "title": "{{title}}",
            "availability": "IN_STOCK",
            "description": "Green Neon     Plain Other    Shoes"
        }
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/product/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "products": [
        {
            "sku_id": "{{sku_id}}",
            "brand": "{{brand_name}}",
            "title": "{{title}}",
            "availability": "IN_STOCK",
            "description": "Green Neon     Plain Other    Shoes"
        }
    ]
}'
```
---

<a id="catalog-catalog-product-delete"></a>
### Catalog product delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/product/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "feed_id": "{{feed_id}}",
    "catalog_id": "{{catalog_id}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/product/delete/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "feed_id": "{{feed_id}}",
    "catalog_id": "{{catalog_id}}"
}'
```
---

<a id="catalog-catalog-set-get"></a>
### Catalog set get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/get/?advertiser_id={{advertiser_id}}&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/get/?advertiser_id={{advertiser_id}}&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-set-product-get"></a>
### Catalog set product get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/product/get/?advertiser_id={{advertiser_id}}&catalog_id={{catalog_id}}&product_set_id={{product_set_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
| `product_set_id` | `string` | Yes | Example: `{{product_set_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/product/get/?advertiser_id={{advertiser_id}}&catalog_id={{catalog_id}}&product_set_id={{product_set_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-set-create"></a>
### Catalog set create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "product_set_name": "{{product_set_name}}",
    "conditions": {
        "and": [
            {
                "field": "age_group",
                "value": [
                    "NEW_BORN"
                ],
                "operation": "EQUAL"
            }
        ]
    }
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "product_set_name": "{{product_set_name}}",
    "conditions": {
        "and": [
            {
                "field": "age_group",
                "value": [
                    "NEW_BORN"
                ],
                "operation": "EQUAL"
            }
        ]
    }
}'
```
---

<a id="catalog-catalog-set-update"></a>
### Catalog set update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "product_set_name": "{{product_set_name}}",
    "product_set_id": "{{product_set_id}}",
    "conditions": {
        "and": [
            {
                "field": "age_group",
                "value": [
                    "NEW_BORN"
                ],
                "operation": "EQUAL"
            }
        ]
    }
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/update/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "product_set_name": "{{product_set_name}}",
    "product_set_id": "{{product_set_id}}",
    "conditions": {
        "and": [
            {
                "field": "age_group",
                "value": [
                    "NEW_BORN"
                ],
                "operation": "EQUAL"
            }
        ]
    }
}'
```
---

<a id="catalog-catalog-set-delete"></a>
### Catalog set delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "product_set_ids": [
        "{{product_set_id}}"
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/set/delete/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "catalog_id": "{{catalog_id}}",
    "product_set_ids": [
        "{{product_set_id}}"
    ]
}'
```
---

<a id="catalog-catalog-video-package-get"></a>
### Catalog video package get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/video_package/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/video_package/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-eventsource-bind-get"></a>
### Catalog eventsource bind get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/eventsource_bind/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

```json

```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/eventsource_bind/get/?bc_id={{bc_id}}&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="catalog-catalog-eventsource-unbind"></a>
### Catalog eventsource unbind

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/eventsource/unbind/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "bc_id": "{{bc_id}}",
    "catalog_id": "{{catalog_id}}",
    "advertiser_id": "{{advertiser_id}}",
    "pixel_code": "{{pixel_code}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/eventsource/unbind/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "bc_id": "{{bc_id}}",
    "catalog_id": "{{catalog_id}}",
    "advertiser_id": "{{advertiser_id}}",
    "pixel_code": "{{pixel_code}}"
}'
```
---

<a id="catalog-catalog-template-preview-create"></a>
### Catalog template preview create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/template_preview/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "bc_id": "{{bc_id}}",
    "catalog_ids": [
        "{{catalog_id}}"
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/template_preview/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "bc_id": "{{bc_id}}",
    "catalog_ids": [
        "{{catalog_id}}"
    ]
}'
```
---

<a id="catalog-catalogoverview"></a>
### Catalogoverview

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/overview/?bc_id={{bc_id}}&catalog_id={{catalog_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `catalog_id` | `string` | Yes | Example: `{{catalog_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/catalog/overview/?bc_id={{bc_id}}&catalog_id={{catalog_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="authentication"></a>
## Authentication

<a id="authentication-oauth2-access-token"></a>
### /oauth2/access_token/

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/" \
  -H "Content-Type: application/json" \
  --data-raw '{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}'
```
---

<a id="authentication-oauth2-revoke-token"></a>
### /oauth2/revoke_token/

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/" \
  -H "Content-Type: application/json" \
  --data-raw '{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}'
```
---

<a id="authentication-tt-user-oauth2-token"></a>
### /tt_user/oauth2/token/

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/" \
  -H "Content-Type: application/json" \
  --data-raw '{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}'
```
---

<a id="authentication-tt-user-oauth2-refresh-token"></a>
### /tt_user/oauth2/refresh_token/

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/" \
  -H "Content-Type: application/json" \
  --data-raw '{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}'
```
---

<a id="authentication-oauth-token"></a>
### /oauth/token/

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/access_token/" \
  -H "Content-Type: application/json" \
  --data-raw '{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}'
```
---

<a id="authentication-oauth2-creator-token"></a>
### /oauth2/creator_token/

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/creator_token/?business=tt_user`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `business` | `string` | Yes | Example: `tt_user` |
##### Request Body

```json
{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/creator_token/?business=tt_user" \
  -H "Content-Type: application/json" \
  --data-raw '{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"auth_code": "{{auth_code}}"
}'
```
---

<a id="authentication-user-info"></a>
### /user/info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/user/info/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/user/info/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="authentication-oauth2-advertiser-get"></a>
### /oauth2/advertiser/get/

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/oauth2/advertiser/get/?app_id={{app_id}}&secret={{secret}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `app_id` | `string` | Yes | Example: `{{app_id}}` |
| `secret` | `string` | Yes | Example: `{{secret}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/oauth2/advertiser/get/?app_id={{app_id}}&secret={{secret}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="authentication-oauth2-creator-get"></a>
### /oauth2/creator/get/

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/creator/get/?access_token={{access_token}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `access_token` | `string` | Yes | Example: `{{access_token}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/creator/get/?access_token={{access_token}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="authentication-oauth2-revoke-token-2"></a>
### /oauth2/revoke_token/

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/revoke_token/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"access_token": "{{access_token}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/oauth2/revoke_token/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
	"app_id": "{{app_id}}",
	"secret": "{{secret}}",
	"access_token": "{{access_token}}"
}'
```
---

<a id="dynamic-scene"></a>
## Dynamic Scene

<a id="dynamic-scene-dynamic-scene-material-submit"></a>
### /dynamic_scene/material/submit/

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/dynamic_scene/material/submit/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "slots": [{
        "order": 0,
        "tag": "asd",
        "video_ids": ["{{video_id}}"]
        
    }],
    "advertiser_id": "{{advertiser_id}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/dynamic_scene/material/submit/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "slots": [{
        "order": 0,
        "tag": "asd",
        "video_ids": ["{{video_id}}"]
        
    }],
    "advertiser_id": "{{advertiser_id}}"
}'
```
---

<a id="dynamic-scene-dynamic-scene-task-create"></a>
### Dynamic scene task create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/dynamic_scene/task/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "material_package_id": "{{material_package_id}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/dynamic_scene/task/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "material_package_id": "{{material_package_id}}"
}'
```
---

<a id="dynamic-scene-dynamic-scene-task-get"></a>
### Dynamic scene task get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/dynamic_scene/task/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "task_id": "{{task_id}}"
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/dynamic_scene/task/get/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "task_id": "{{task_id}}"
}'
```
---

<a id="dynamic-scene-dynamic-scene-get"></a>
### Dynamic scene get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.2/dynamic_scene/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "material_package_id": "{{material_package_id}}"
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.2/dynamic_scene/get/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "material_package_id": "{{material_package_id}}"
}'
```
---

<a id="dynamic-scene-dynamic-scene-report-get"></a>
### Dynamic scene report get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/dynamic_scene/report/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "data_level": "ADGROUP",
    "input_ids": ["{{input_id}}"],
    "dimensions": ["advertiser_id", "adgroup_id", "story_arc", "order", "video_id"],
    "order_field": "complete_plays",
    "start_time": "2022-06-09",
    "end_time": "2022-06-15",
    "filters": [
        {"field_name": "story_arc", "filter_type": "IN", "filter_value": "[\"wing display\", \"wing display\", \"wing display\", \"wing display\", \"Ending CTA\"]"},
        {"field_name": "order", "filter_type": "IN", "filter_value": "[\"-1\"]"}
    ]
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/dynamic_scene/report/get/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "data_level": "ADGROUP",
    "input_ids": ["{{input_id}}"],
    "dimensions": ["advertiser_id", "adgroup_id", "story_arc", "order", "video_id"],
    "order_field": "complete_plays",
    "start_time": "2022-06-09",
    "end_time": "2022-06-15",
    "filters": [
        {"field_name": "story_arc", "filter_type": "IN", "filter_value": "[\"wing display\", \"wing display\", \"wing display\", \"wing display\", \"Ending CTA\"]"},
        {"field_name": "order", "filter_type": "IN", "filter_value": "[\"-1\"]"}
    ]
}'
```
---

<a id="dynamic-scene-video-fix-task-create"></a>
### Video fix task create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/video/fix/task/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "tasks": [
        {"video_id": "{{video_id}}"},
        {"video_id": "{{video_id}}"}
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/video/fix/task/create/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "tasks": [
        {"video_id": "{{video_id}}"},
        {"video_id": "{{video_id}}"}
    ]
}'
```
---

<a id="dynamic-scene-video-fix-task-get"></a>
### Video fix task get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/video/fix/task/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "task_id": "{{task_id}}"
}
```
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/video/fix/task/get/" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "task_id": "{{task_id}}"
}'
```
---

<a id="tiktok-store"></a>
## TikTok Store

<a id="tiktok-store-create-store"></a>
### Create Store

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
  "business_center_id": "{{business_center_id}}",
  "store_name": "{{store_name}}",
  "store_url": "{{store_url}}",
  "creation_source": "{{creation_source}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/create/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
  "business_center_id": "{{business_center_id}}",
  "store_name": "{{store_name}}",
  "store_url": "{{store_url}}",
  "creation_source": "{{creation_source}}"
}'
```
---

<a id="tiktok-store-get-product-in-store"></a>
### Get Product in Store

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/product/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
  "store_id": "{{store_id}}",
  "spu_id": "{{spu_id}}",
  "title": "{{title}}",
  "brand": "{{brand}}",
  "storefront_status": {{storefront_status}},
  "review_status": ["{{review_status}}"],
  "page_offset": {{page_offset}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/product/get/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
  "store_id": "{{store_id}}",
  "spu_id": "{{spu_id}}",
  "title": "{{title}}",
  "brand": "{{brand}}",
  "storefront_status": {{storefront_status}},
  "review_status": ["{{review_status}}"],
  "page_offset": {{page_offset}}
}'
```
---

<a id="tiktok-store-get-stores"></a>
### Get Stores

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
  "business_center_id": "{{bc_id}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/get/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
  "business_center_id": "{{bc_id}}"
}'
```
---

<a id="tiktok-store-create-store-for-trusted-partner"></a>
### Create Store for Trusted Partner

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/trusted_create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
  "business_center_id": "{{business_center_id}}",
  "store_name": "{{store_name}}",
  "store_url": "{{store_url}}",
  "creation_source": {{creation_source}},
  "business_platform": "{{business_platform}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/trusted_create/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
  "business_center_id": "{{business_center_id}}",
  "store_name": "{{store_name}}",
  "store_url": "{{store_url}}",
  "creation_source": {{creation_source}},
  "business_platform": "{{business_platform}}"
}'
```
---

<a id="tiktok-store-bind-store-to-catalog"></a>
### Bind Store to Catalog

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/bind_to_catalog/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
  "business_center_id": "{{business_center_id}}",
  "store_id": "{{store_id}}",
  "catalog_id": "{{catalog_id}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/store/bind_to_catalog/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
  "business_center_id": "{{business_center_id}}",
  "store_id": "{{store_id}}",
  "catalog_id": "{{catalog_id}}"
}'
```
---

<a id="tiktok-store-manage-storefront"></a>
### Manage Storefront

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/window/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
  "business_center_id": "{{business_center_id}}",
  "store_id": "{{store_id}}",
  "storefront_id": "{{storefront_id}}",
  "spu_product_ids": ["{{spu_product_id}}"],
  "action": "{{action}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/commerce/window/update/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
  "business_center_id": "{{business_center_id}}",
  "store_id": "{{store_id}}",
  "storefront_id": "{{storefront_id}}",
  "spu_product_ids": ["{{spu_product_id}}"],
  "action": "{{action}}"
}'
```
---

<a id="segment-api"></a>
## Segment API

<a id="segment-api-segment-audience"></a>
### Segment Audience

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/segment/audience/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "custom_audience_name": "{{audience_name}}",
    "advertiser_id": "{{adv_id}}",
    "id_type": "{{id_type}}",
    "action": "{{action}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/segment/audience/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "custom_audience_name": "{{audience_name}}",
    "advertiser_id": "{{adv_id}}",
    "id_type": "{{id_type}}",
    "action": "{{action}}"
}'
```
---

<a id="segment-api-segment-mapping"></a>
### Segment Mapping

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/segment/mapping/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
  "advertiser_ids": ["{{adv_id}}"],
  "data": [
    {
      "id": "{{user_id}}",
      "id_type": "{{id_type}}",
      "audience_ids": ["{{audience_id}}"]
     }
  ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/segment/mapping/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
  "advertiser_ids": ["{{adv_id}}"],
  "data": [
    {
      "id": "{{user_id}}",
      "id_type": "{{id_type}}",
      "audience_ids": ["{{audience_id}}"]
     }
  ]
}'
```
---

<a id="audience"></a>
## Audience

<a id="audience-dmp-rule-based-audience-create"></a>
### Dmp rule based audience create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/rule/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "custom_audience_name": "test_name",
    "audience_type": "OFFLINE",
    "rule_spec": {
        "inclusion_rule_set": {
            "operator": "OR",
            "rules": [
                {
                    "event_source_ids": [
                        "{{event_source_id}}"
                    ],
                    "retention_days": 7,
                    "filter_set": {
                        "operator": "AND",
                        "filters": [
                            {
                                "field": "EVENT",
                                "operator": "EQ",
                                "value": "OFFLINE COMPLETE PAYMENT"
                            }
                        ]
                    }
                }
            ]
        }
    }
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/rule/create/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "custom_audience_name": "test_name",
    "audience_type": "OFFLINE",
    "rule_spec": {
        "inclusion_rule_set": {
            "operator": "OR",
            "rules": [
                {
                    "event_source_ids": [
                        "{{event_source_id}}"
                    ],
                    "retention_days": 7,
                    "filter_set": {
                        "operator": "AND",
                        "filters": [
                            {
                                "field": "EVENT",
                                "operator": "EQ",
                                "value": "OFFLINE COMPLETE PAYMENT"
                            }
                        ]
                    }
                }
            ]
        }
    }
}'
```
---

<a id="audience-dmp-audience-create"></a>
### Dmp audience create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "custom_audience_name": "test_new",
    "file_paths": ["{{file_paths}}"],
    "calculate_type": "{{calculate_type}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/create/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "custom_audience_name": "test_new",
    "file_paths": ["{{file_paths}}"],
    "calculate_type": "{{calculate_type}}"
}'
```
---

<a id="audience-dmp-audience-delete"></a>
### Dmp audience delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "custom_audience_ids": ["{{custom_audience_ids}}"]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/delete/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "custom_audience_ids": ["{{custom_audience_ids}}"]
}'
```
---

<a id="audience-dmp-file-upload"></a>
### Dmp file upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.2/dmp/custom_audience/file/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `multipart/form-data` | Yes |
##### Request Body

| Field | Type | Required | Description | Value |
|---|---|---|---|---|
| `file` | `file` | Yes |  | `None` |
| `advertiser_id` | `text` | Yes |  | `{{advertiser_id}}` |
| `file_signature` | `text` | Yes |  | `{{file_signature}}` |
| `calculate_type` | `text` | Yes |  | `IDFA_MD5` |
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.2/dmp/custom_audience/file/upload/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: multipart/form-data"
```
---

<a id="audience-dmp-get"></a>
### Dmp get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/get/?advertiser_id={{advertiser_id}}&custom_audience_ids= [{{custom_audience_ids}}]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `custom_audience_ids` | `string` | Yes | Example: ` [{{custom_audience_ids}}]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/get/?advertiser_id={{advertiser_id}}&custom_audience_ids= [{{custom_audience_ids}}]" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="audience-dmp-list"></a>
### Dmp list

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/list/?advertiser_id={{advertiser_id}}&page=2&page_size=10`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `page` | `string` | Yes | Example: `2` |
| `page_size` | `string` | Yes | Example: `10` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/list/?advertiser_id={{advertiser_id}}&page=2&page_size=10" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="audience-dmp-lookalike-create"></a>
### Dmp lookalike create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/dmp/custom_audience/lookalike/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}", 
    "calculate_type": "CALCULATE_TYPE", 
    "custom_audience_name": "CUSTOM_AUDIENCE_NAME", 
    "lookalike_spec": {
        "source_audience_id": "{{source_audience_id}}",
        "include_source": true,
        "mobile_os": "ALL",
        "placement": "TikTok",
        "placements": ["TikTok"],
        "location_ids": ["JP", "US"],
        "audience_size": "NARROW"
    }
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/dmp/custom_audience/lookalike/create/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}", 
    "calculate_type": "CALCULATE_TYPE", 
    "custom_audience_name": "CUSTOM_AUDIENCE_NAME", 
    "lookalike_spec": {
        "source_audience_id": "{{source_audience_id}}",
        "include_source": true,
        "mobile_os": "ALL",
        "placement": "TikTok",
        "placements": ["TikTok"],
        "location_ids": ["JP", "US"],
        "audience_size": "NARROW"
    }
}'
```
---

<a id="audience-dmp-audience-update"></a>
### Dmp audience update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{

    "advertiser_id": "{{advertiser_id}}",
    "custom_audience_id": "{{customer_audiece_id}}",
    "custom_audience_name": "name_2"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/dmp/custom_audience/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{

    "advertiser_id": "{{advertiser_id}}",
    "custom_audience_id": "{{customer_audiece_id}}",
    "custom_audience_name": "name_2"
}'
```
---

<a id="audience-dmp-share"></a>
### Dmp share

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/dmp/custom_audience/share/log/?custom_audience_id={{customer_audience_id}}&advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `custom_audience_id` | `string` | Yes | Example: `{{customer_audience_id}}` |
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/dmp/custom_audience/share/log/?custom_audience_id={{customer_audience_id}}&advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="audience-dmp-share-log"></a>
### Dmp share log

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/dmp/custom_audience/share/log/?advertiser_id={{advertiser_id}}&custom_audience_id={{customer_audience_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `custom_audience_id` | `string` | Yes | Example: `{{customer_audience_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/dmp/custom_audience/share/log/?advertiser_id={{advertiser_id}}&custom_audience_id={{customer_audience_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="audience-dmp-share-cancel"></a>
### Dmp share cancel

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/dmp/custom_audience/share/cancel/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
        "advertiser_id": "{{advertiser_id}}",
        "custom_audience_id": "{{custom_audience_id}}",
        "shared_advertiser_id": "{{shared_advertiser_id}}"
    }
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/dmp/custom_audience/share/cancel/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
        "advertiser_id": "{{advertiser_id}}",
        "custom_audience_id": "{{custom_audience_id}}",
        "shared_advertiser_id": "{{shared_advertiser_id}}"
    }'
```
---

<a id="pangle"></a>
## Pangle

<a id="pangle-pangle-get"></a>
### Pangle get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_block_list/get/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_block_list/get/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="pangle-pangle-campaign-get"></a>
### Pangle campaign get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_block_list/campaign/get/?advertiser_id={{advertiser_id}}&campaign_id={{campaign_id}}&adgroup_id={{adgroup_id}}&block_id={{block_id}}&page=1&page_size=10`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `campaign_id` | `text` | Yes | Example: `{{campaign_id}}` |
| `adgroup_id` | `text` | Yes | Example: `{{adgroup_id}}` |
| `block_id` | `text` | Yes | Example: `{{block_id}}` |
| `page` | `text` | Yes | Example: `1` |
| `page_size` | `text` | Yes | Example: `10` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_block_list/campaign/get/?advertiser_id={{advertiser_id}}&campaign_id={{campaign_id}}&adgroup_id={{adgroup_id}}&block_id={{block_id}}&page=1&page_size=10" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="pangle-pangle-update"></a>
### Pangle Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_block_list/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
  "advertiser_id": "{{advertiser_id}}",
  "add_app_list": [
    "auto-test"
  ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_block_list/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
  "advertiser_id": "{{advertiser_id}}",
  "add_app_list": [
    "auto-test"
  ]
}'
```
---

<a id="pangle-pangle-campaign-update"></a>
### Pangle Campaign Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_block_list/campaign/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "campaign_id": "{{campaign_id}}",
    "adgroup_id": "{{adgroup_id}}",
    "clear_old_app": false,
    "add_block_id_list": [
        "test_block_id_01"
    ],
    "delete_block_id_list": [
        "test_block_id_02"
    ]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_block_list/campaign/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "campaign_id": "{{campaign_id}}",
    "adgroup_id": "{{adgroup_id}}",
    "clear_old_app": false,
    "add_block_id_list": [
        "test_block_id_01"
    ],
    "delete_block_id_list": [
        "test_block_id_02"
    ]
}'
```
---

<a id="pangle-pangle-flow-get"></a>
### Pangle flow get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_audience_package/get/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/pangle_audience_package/get/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="file-image"></a>
## File Image

<a id="file-image-file-image-info"></a>
### File image info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/file/image/ad/info/?advertiser_id={{advertiser_id}}}&image_ids=["{{image_ids}}"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}}` |
| `image_ids` | `string` | Yes | Example: `["{{image_ids}}"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/file/image/ad/info/?advertiser_id={{advertiser_id}}}&image_ids=[\"{{image_ids}}\"]" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="file-image-file-image-ad-search"></a>
### File image ad search

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/file/image/ad/search/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/file/image/ad/search/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="file-image-file-image-ad-upload"></a>
### File image ad upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/file/image/ad/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
        "advertiser_id": "{{advertiser_id}}",
        "file_name": "test_file_upload",
        "upload_type": "UPLOAD_BY_URL",
        "image_url": "{{image_url}}"
    }
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/file/image/ad/upload/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
        "advertiser_id": "{{advertiser_id}}",
        "file_name": "test_file_upload",
        "upload_type": "UPLOAD_BY_URL",
        "image_url": "{{image_url}}"
    }'
```
---

<a id="file-image-file-image-ad-update"></a>
### File image ad update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/file/image/ad/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "file_name": "test update",
    "image_id": "{{image_id}}"

}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/file/image/ad/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "file_name": "test update",
    "image_id": "{{image_id}}"

}'
```
---

<a id="file-music"></a>
## File Music

<a id="file-music-file-music-get"></a>
### File music get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/file/music/get/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/file/music/get/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="file-music-file-music-upload"></a>
### File music upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/file/music/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `multipart/form-data` | Yes |
##### Request Body

| Field | Type | Required | Description | Value |
|---|---|---|---|---|
| `advertiser_id` | `text` | Yes |  | `{{advertiser_id}}` |
| `upload_type` | `text` | Yes |  | `UPLOAD_BY_FILE` |
| `music_file` | `file` | Yes |  | `None` |
| `music_signature` | `text` | Yes |  | `{{music_signature}}` |
| `file_name` | `text` | Yes |  | `test` |
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/file/music/upload/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: multipart/form-data"
```
---

<a id="file-video"></a>
## File Video

<a id="file-video-file-video-upload"></a>
### File Video upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/file/video/ad/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `multipart/form-data` | Yes |
##### Request Body

| Field | Type | Required | Description | Value |
|---|---|---|---|---|
| `advertiser_id` | `text` | Yes |  | `{{advertiser_id}}` |
| `file_name` | `text` | Yes |  | `{{name}}` |
| `video_file` | `file` | Yes |  | `None` |
| `video_signature` | `text` | Yes |  | `{{video_signature}}` |
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/file/video/ad/upload/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: multipart/form-data"
```
---

<a id="file-video-file-video-ad-search"></a>
### File video ad search

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/file/video/ad/search/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/file/video/ad/search/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="file-video-file-video-update"></a>
### File video update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/file/video/ad/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "file_name": "test_update",
    "video_id": "{{video_id}}"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/file/video/ad/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "file_name": "test_update",
    "video_id": "{{video_id}}"
}'
```
---

<a id="file-video-file-video-suggestcover"></a>
### File video suggestcover

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/file/video/suggestcover/?advertiser_id={{advertiser_id}}&video_id={{video_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `video_id` | `string` | Yes | Example: `{{video_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/file/video/suggestcover/?advertiser_id={{advertiser_id}}&video_id={{video_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="ad-comments-blocked-words"></a>
## Ad Comments Blocked words

<a id="ad-comments-blocked-words-blockedword-create"></a>
### Blockedword Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "blocked_words": ["name"]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/create/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "blocked_words": ["name"]
}'
```
---

<a id="ad-comments-blocked-words-blockedword-delete"></a>
### Blockedword Delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "blocked_words": ["name"]
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/create/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "blocked_words": ["name"]
}'
```
---

<a id="ad-comments-blocked-words-blockedword-check"></a>
### Blockedword Check

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/check/?advertiser_id={{advertiser}}&blocked_words=["{{name}}"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser}}` |
| `blocked_words` | `string` | Yes | Example: `["{{name}}"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/check/?advertiser_id={{advertiser}}&blocked_words=[\"{{name}}\"]" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="ad-comments-blocked-words-blockedword-list"></a>
### Blockedword List

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/list/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/list/?advertiser_id={{advertiser_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="ad-comments-blocked-words-blockedword-task-check"></a>
### Blockedword Task Check

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/task/check/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/task/check/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="ad-comments-blocked-words-blockedword-task-create"></a>
### Blockedword Task Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/task/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "blocked_words": ["name"],
    "language": "EN"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/task/create/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "blocked_words": ["name"],
    "language": "EN"
}'
```
---

<a id="ad-comments-blocked-words-blockedword-update"></a>
### Blockedword Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": "{{advertiser_id}}",
    "new_word": "name",
    "old_word": "hate"

}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/blockedword/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": "{{advertiser_id}}",
    "new_word": "name",
    "old_word": "hate"

}'
```
---

<a id="ad-comments-blocked-words-blockedword-download"></a>
### Blockedword Download

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_apiopen_api/v1.3/blockedword/task/download/?advertiser_id={{advertiser_id}}&task_id={{task_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `task_id` | `string` | Yes | Example: `{{task_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_apiopen_api/v1.3/blockedword/task/download/?advertiser_id={{advertiser_id}}&task_id={{task_id}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="bc-admininstration"></a>
## BC admininstration

<a id="bc-admininstration-bc-get"></a>
### BC Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/bc/get/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/bc/get/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="bc-admininstration-bc-image-upload"></a>
### Bc image upload

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/image/upload/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `multipart/form-data` | Yes |
##### Request Body

| Field | Type | Required | Description | Value |
|---|---|---|---|---|
| `bc_id` | `text` | Yes |  | `{{bc_id}}` |
| `image_file` | `file` | Yes |  | `None` |
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/image/upload/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: multipart/form-data"
```
---

<a id="bc-admininstration-bc-get-2"></a>
### BC get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/get/?advertiser_id={{advertiser_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/get/?advertiser_id={{advertiser_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-admininstration-advertiser-update"></a>
### Advertiser Update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/advertiser/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
        "advertiser_id" : {{advertiser_id}},
        "company": "test_company",
        "contact_name": "test_name"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/advertiser/update/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
        "advertiser_id" : {{advertiser_id}},
        "company": "test_company",
        "contact_name": "test_name"
}'
```
---

<a id="bc-assets"></a>
## BC assets

<a id="bc-assets-bc-pixel-link-update"></a>
### BC Pixel link update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/pixel/link/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "bc_id": "{{bc_id}}",
    "pixel_code": "{{pixel_code}}",
    "advertiser_ids": ["{{advertiser_ids}}"],
    "relation_status": "LINK"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/pixel/link/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "bc_id": "{{bc_id}}",
    "pixel_code": "{{pixel_code}}",
    "advertiser_ids": ["{{advertiser_ids}}"],
    "relation_status": "LINK"
}'
```
---

<a id="bc-assets-bc-pixel-link-get"></a>
### BC Pixel Link Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/bc/pixel/link/get/?bc_id={{bc_id}}&pixel_code={{pixel_code}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `pixel_code` | `string` | Yes | Example: `{{pixel_code}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/bc/pixel/link/get/?bc_id={{bc_id}}&pixel_code={{pixel_code}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="bc-assets-bc-pixel-transfer"></a>
### BC Pixel Transfer

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/bc/pixel/transfer/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "bc_id":{{bc_id}},
    "pixel_code":{{pixel_code}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/bc/pixel/transfer/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "bc_id":{{bc_id}},
    "pixel_code":{{pixel_code}}
}'
```
---

<a id="bc-assets-bc-pixel-get"></a>
### BC pixel get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/pixel/link/get/?bc_id={{bc_id}}&pixel_code={{pixel_code}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `pixel_code` | `string` | Yes | Example: `{{pixel_code}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/pixel/link/get/?bc_id={{bc_id}}&pixel_code={{pixel_code}}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="bc-assets-bc-asset-admin-get"></a>
### BC asset admin get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/asset/admin/get/?bc_id={{bc_id}}&asset_type=ADVERTISER`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `asset_type` | `string` | Yes | Example: `ADVERTISER` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/asset/admin/get/?bc_id={{bc_id}}&asset_type=ADVERTISER" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-assets-bc-asset-partner-get"></a>
### BC Asset partner get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/asset/partner/get/?bc_id={{bc_id}}&asset_type=ADVERTISER&asset_id={{asset_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `asset_type` | `string` | Yes | Example: `ADVERTISER` |
| `asset_id` | `string` | Yes | Example: `{{asset_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/asset/partner/get/?bc_id={{bc_id}}&asset_type=ADVERTISER&asset_id={{asset_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-assets-bc-asset-get"></a>
### BC asset get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/asset/get/?bc_id={{bc_id}}&asset_type=ADVERTISER`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `asset_type` | `string` | Yes | Example: `ADVERTISER` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/asset/get/?bc_id={{bc_id}}&asset_type=ADVERTISER" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-assets-bc-admin-asset-deletion"></a>
### BC Admin asset deletion

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/bc/asset/admin/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
        "bc_id" : {{bc_id}},
        "asset_type": "LEAD",
        "asset_ids": {{asset_ids}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/open_api/v1.3/bc/asset/admin/delete/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
        "bc_id" : {{bc_id}},
        "asset_type": "LEAD",
        "asset_ids": {{asset_ids}}
}'
```
---

<a id="bc-assets-asset-bind-quota"></a>
### Asset Bind Quota

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/asset/bind/quota/?advertiser_id={{advertiser_id}}&asset_id={{asset_id}}&asset_type=IDENTITY`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `asset_id` | `string` | Yes | Example: `{{asset_id}}` |
| `asset_type` | `string` | Yes | Example: `IDENTITY` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/asset/bind/quota/?advertiser_id={{advertiser_id}}&asset_id={{asset_id}}&asset_type=IDENTITY" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="bc-members"></a>
## BC members

<a id="bc-members-bc-member-get"></a>
### BC Member Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/member/get/?bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/member/get/?bc_id={{bc_id}}" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-members-bc-create"></a>
### BC Create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "bc_name": "{{bc_name}}",
    "timezone": "America/Tijuana"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/create/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "bc_name": "{{bc_name}}",
    "timezone": "America/Tijuana"
}'
```
---

<a id="bc-members-bc-asset-member-get"></a>
### BC Asset Member Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/bc/member/get/?bc_id={{bc_id}}&filtering={"relation_status":"BOUND"}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `filtering` | `string` | Yes | Example: `{"relation_status":"BOUND"}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/bc/member/get/?bc_id={{bc_id}}&filtering={\"relation_status\":\"BOUND\"}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="bc-members-bc-member-invite"></a>
### BC Member invite

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/member/invite/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "bc_id": "{{bc_id}}",
    "emails": [
        "{{email}}"
    ],
    "user_role": "STANDARD",
    "asset_ids": [
        "{{asset_ids}}"
    ],
    "advertiser_role": "OPERATOR"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/member/invite/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "bc_id": "{{bc_id}}",
    "emails": [
        "{{email}}"
    ],
    "user_role": "STANDARD",
    "asset_ids": [
        "{{asset_ids}}"
    ],
    "advertiser_role": "OPERATOR"
}'
```
---

<a id="bc-members-bc-member-get-2"></a>
### BC member get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/member/get/?bc_id={{bc_id}}&page=1`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `page` | `string` | Yes | Example: `1` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/member/get/?bc_id={{bc_id}}&page=1" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-members-bc-member-update"></a>
### BC member update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/member/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
        "bc_id" : {{bc_id}},
        "user_id": {{user_id}},
        "user_role": "ADMIN",
        "ext_user_role": {"finance_role":"ANALYST"}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/member/update/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
        "bc_id" : {{bc_id}},
        "user_id": {{user_id}},
        "user_role": "ADMIN",
        "ext_user_role": {"finance_role":"ANALYST"}
}'
```
---

<a id="ad-account"></a>
## Ad Account

<a id="ad-account-advertiser-info"></a>
### Advertiser info

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/advertiser/info/?advertiser_ids=["{{advertiser_id}}"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_ids` | `string` | Yes | Example: `["{{advertiser_id}}"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/advertiser/info/?advertiser_ids=[\"{{advertiser_id}}\"]" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="bc-partner"></a>
## BC Partner

<a id="bc-partner-bc-partner-get"></a>
### BC partner get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/partner/get/?bc_id={{bc_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/partner/get/?bc_id={{bc_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="bc-partner-partner-asset-delete"></a>
### Partner asset delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/partner/asset/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "bc_id": {{bc_id}},
    "partner_id": {{partner_id}},
    "asset_type": "ADVERTISER",
    "asset_ids": {{asset_ids}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/partner/asset/delete/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "bc_id": {{bc_id}},
    "partner_id": {{partner_id}},
    "asset_type": "ADVERTISER",
    "asset_ids": {{asset_ids}}
}'
```
---

<a id="bc-partner-bc-partner-add"></a>
### BC partner add

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/partner/add/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
        "bc_id" : {{bc_id}},
        "partner_id": {{partner_id}},
        "asset_type": "ADVERTISER"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/partner/add/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
        "bc_id" : {{bc_id}},
        "partner_id": {{partner_id}},
        "asset_type": "ADVERTISER"
}'
```
---

<a id="bc-partner-bc-partner-delete"></a>
### BC partner delete

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/partner/delete/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
        "bc_id" : {{bc_id}},
        "partner_id": {{partner_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/partner/delete/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
        "bc_id" : {{bc_id}},
        "partner_id": {{partner_id}}
}'
```
---

<a id="bc-partner-bc-asset-assign"></a>
### BC asset assign

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/asset/assign/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
        "bc_id" : {{bc_id}},
        "user_id": {{user_id}},
        "asset_type": "ADVERTISER",
        "asset_id": {{asset_id}},
        "advertiser_role": "OPERATOR"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/asset/assign/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
        "bc_id" : {{bc_id}},
        "user_id": {{user_id}},
        "asset_type": "ADVERTISER",
        "asset_id": {{asset_id}},
        "advertiser_role": "OPERATOR"
}'
```
---

<a id="bc-partner-asset-unassign"></a>
### Asset unassign

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/asset/unassign/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Request Body

```json
{
    "bc_id" : {{bc_id}},
    "user_id": {{user_id}},
    "asset_type": "ADVERTISER",
    "asset_id": {{asset_id}}
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/bc/asset/unassign/" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}" \
  --data-raw '{
    "bc_id" : {{bc_id}},
    "user_id": {{user_id}},
    "asset_type": "ADVERTISER",
    "asset_id": {{asset_id}}
}'
```
---

<a id="bc-partner-bc-partner-asset"></a>
### BC partner asset

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/bc/partner/asset/get/?bc_id={{bc_id}}&asset_type=ADVERTISER&share_type=SHARING&partner_id={{partner_id}}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Content-Type` | `application/json` | Yes |
| `Access-Token` | `{{access_token}}` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bc_id` | `string` | Yes | Example: `{{bc_id}}` |
| `asset_type` | `string` | Yes | Example: `ADVERTISER` |
| `share_type` | `string` | Yes | Example: `SHARING` |
| `partner_id` | `string` | Yes | Example: `{{partner_id}}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/bc/partner/asset/get/?bc_id={{bc_id}}&asset_type=ADVERTISER&share_type=SHARING&partner_id={{partner_id}}" \
  -H "Content-Type: application/json" \
  -H "Access-Token: {{access_token}}"
```
---

<a id="smart-performance-campaign"></a>
## Smart Performance Campaign

<a id="smart-performance-campaign-campaign-spc-get"></a>
### Campaign Spc Get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/spc/get/?advertiser_id={{advertiser_id}}&campaign_ids=["{{campaign_id}}"]`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `campaign_ids` | `string` | Yes | Example: `["{{campaign_id}}"]` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/v1.3/campaign/spc/get/?advertiser_id={{advertiser_id}}&campaign_ids=[\"{{campaign_id}}\"]" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---

<a id="smart-performance-campaign-campaign-spc-create"></a>
### Campaign Spc create

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/spc/create/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
        "operation_status": "DISABLE",
        "advertiser_id": {{advertiser_id}},
        "objective_type": "APP_PROMOTION",
        "app_promotion_type": "APP_INSTALL",
        "campaign_type": "REGULAR_CAMPAIGN",
        "campaign_name": {{campaign_name}},
        "promotion_type": "APP_ANDROID",
        "app_id": {{app_id}},
        "placement_type": "PLACEMENT_TYPE_NORMAL",
        "placements": ["PLACEMENT_TIKTOK"],
        "location_ids": [{{location_ids}}],
        "budget_mode": "BUDGET_MODE_DAY",
        "budget": 20,
        "schedule_type": "SCHEDULE_START_END",
        "schedule_start_time": {{schedule_start_time}},
        "schedule_end_time": {{schedule_end_time}},
        "dayparting": {{dayparting}},
        "optimization_goal": "IN_APP_EVENT",
        "deep_bid_type": "AEO",
        "optimization_event": "ACTIVE_REGISTER",
        "bid_type": "BID_TYPE_NO_BID",
        "billing_event": "OCPM",
        "identity_id": {{identity_id}},
        "identity_type": "CUSTOMIZED_USER",
        "media_info_list": [
            {
                "media_info": {
                    "image_info": [{"web_uri": {{web_uri}}}],
                    "video_info": {"video_id": {{video_id}}},
                    "aigc_disclosure_type": "SELF_DISCLOSURE"
                }
            }
        ],
        "title_list": [{"title": {{title}}}],
        "call_to_action_id": {{call_to_action_id}},
        "call_to_action_list": [{"call_to_action": "DOWNLOAD_NOW"}],
        "impression_tracking_url": {{impression_tracking_url}}
    }
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/campaign/spc/create/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
        "operation_status": "DISABLE",
        "advertiser_id": {{advertiser_id}},
        "objective_type": "APP_PROMOTION",
        "app_promotion_type": "APP_INSTALL",
        "campaign_type": "REGULAR_CAMPAIGN",
        "campaign_name": {{campaign_name}},
        "promotion_type": "APP_ANDROID",
        "app_id": {{app_id}},
        "placement_type": "PLACEMENT_TYPE_NORMAL",
        "placements": ["PLACEMENT_TIKTOK"],
        "location_ids": [{{location_ids}}],
        "budget_mode": "BUDGET_MODE_DAY",
        "budget": 20,
        "schedule_type": "SCHEDULE_START_END",
        "schedule_start_time": {{schedule_start_time}},
        "schedule_end_time": {{schedule_end_time}},
        "dayparting": {{dayparting}},
        "optimization_goal": "IN_APP_EVENT",
        "deep_bid_type": "AEO",
        "optimization_event": "ACTIVE_REGISTER",
        "bid_type": "BID_TYPE_NO_BID",
        "billing_event": "OCPM",
        "identity_id": {{identity_id}},
        "identity_type": "CUSTOMIZED_USER",
        "media_info_list": [
            {
                "media_info": {
                    "image_info": [{"web_uri": {{web_uri}}}],
                    "video_info": {"video_id": {{video_id}}},
                    "aigc_disclosure_type": "SELF_DISCLOSURE"
                }
            }
        ],
        "title_list": [{"title": {{title}}}],
        "call_to_action_id": {{call_to_action_id}},
        "call_to_action_list": [{"call_to_action": "DOWNLOAD_NOW"}],
        "impression_tracking_url": {{impression_tracking_url}}
    }'
```
---

<a id="smart-performance-campaign-campaign-spc-update"></a>
### Campaign Spc update

**Method:** `POST`

**Endpoint:** `https://business-api.tiktok.com/open_api/v1.3/campaign/spc/update/`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Request Body

```json
{
    "advertiser_id": {{advertiser_id}},
    "campaign_id": {{campaign_id}},
    "campaign_name": "test_capaign_name"
}
```
##### Example Request (curl)

```bash
curl -X POST "https://business-api.tiktok.com/open_api/v1.3/campaign/spc/update/" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json" \
  --data-raw '{
    "advertiser_id": {{advertiser_id}},
    "campaign_id": {{campaign_id}},
    "campaign_name": "test_capaign_name"
}'
```
---

<a id="ad-diagnosis"></a>
## Ad Diagnosis

<a id="ad-diagnosis-tool-diagnosis-get"></a>
### Tool Diagnosis get

**Method:** `GET`

**Endpoint:** `https://business-api.tiktok.com/open_api/open_api/v1.3/tool/diagnosis/get/?advertiser_id={{advertiser_id}}&filters={"adgroup_ids": ["{{adgroup_id}}"]}`

##### Request Headers

| Header | Value | Required |
|---|---|---|
| `Access-Token` | `{{access_token}}` | Yes |
| `Content-Type` | `application/json` | Yes |
##### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | `string` | Yes | Example: `{{advertiser_id}}` |
| `filters` | `string` | Yes | Example: `{"adgroup_ids": ["{{adgroup_id}}"]}` |
##### Request Body

No request body documented.
##### Example Request (curl)

```bash
curl -X GET "https://business-api.tiktok.com/open_api/open_api/v1.3/tool/diagnosis/get/?advertiser_id={{advertiser_id}}&filters={\"adgroup_ids\": [\"{{adgroup_id}}\"]}" \
  -H "Access-Token: {{access_token}}" \
  -H "Content-Type: application/json"
```
---
