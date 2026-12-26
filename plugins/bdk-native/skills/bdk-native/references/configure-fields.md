# bdk_configure fields

Only the fields below can be written. Everything else is refused with a reason. Apply documented, customer-approved values only; if a value format is not documented here, use the portal instead of guessing.

## Writable fields

`app_name`, `launch_link`, `product_selected`, `statusbar_color`, `app_icon_link`, `app_orientation_ios`, `app_orientation_android`, `target_devices_ios`, `app_tracking_ios`, `background_audio_ios`, `background_location_enabled_android`, `location_precision_android`, `contacts_enabled_android`, `local_network_enabled_android`, `background_audio_enabled_android`, `message_apptracking`, `message_camera`, `message_contacts`, `message_geolocation`, `message_medialibrary`, `message_microphone`, `message_photos`, `android_notification_icon_zip`, `ios_listing_info`, `android_listing_info`, `apple_team_name`, `apple_entity_type`, `apple_account_holder_email`, `apple_team_id`, `ios_app_listing_id`, `ios_app_bundle_id`, `android_package_name`, `onesignal_app_id`, `push_enabled`, `push_prompt_mode`, `tnc_accepted`, plus the feature-group fields in the table.

Two need special care:
- `tnc_accepted`: set only after the customer explicitly says yes to the terms for this project (the `bdk_configure` tool description gives the terms address). Signing in or approving the connection is not acceptance.
- `product_selected`: set only after asking iOS / Android / Both. Prefer `confirm_product` on `bdk_next`.

## Values

| Field | Accepted values |
|---|---|
| `app_name`, `apple_team_name`, `onesignal_app_id` | Customer-approved text; use the customer's real team name and OneSignal app ID. |
| `launch_link`, `android_notification_icon_zip` | URL strings. `launch_link` changes what apps already on people's phones open, without a rebuild: read the exact URL back and get approval first. |
| `app_icon_link` | The `ref` that `bdk_upload` returned for this project with `purpose: "app_icon"`. External URLs are refused (`icon_upload_required`). Local files: portal upload. |
| `apple_team_id`, `ios_app_listing_id`, `ios_app_bundle_id`, `android_package_name` | Customer-approved, non-empty identifiers copied from their Apple team, App Store Connect record or existing app; never invent them. Bundle and package IDs apply only to an app built by another developer. After purchase only missing values can be added (`metadata_locked`). |
| `product_selected` | Exactly `iOS`, `Android` or `Both`, after confirmation. |
| `statusbar_color` | `#RRGGBB`. Updates apps already on phones without a rebuild, so get approval for the live change. |
| `app_orientation_ios`, `app_orientation_android` | `portrait`, `landscape` or `both`. |
| `target_devices_ios` | `iphone`, `ipad` or `both`. |
| `location_precision_android` | `none`, `coarse` or `precise`. `none` leaves location out of the Android app (it never asks, and location features report it as off). Background location is off while this is `none`; its saved choice is kept. `none` may be refused (see the Android 17 check); `coarse` and `precise` are always accepted. Needs a rebuild and store update. |
| `contacts_enabled_android` | `true` or `false` only (not `Yes` / `No`, not `null`); once chosen it cannot be cleared. On lets the Android app read the phone's contact list; Off still lets someone pick one contact through the system picker, so choose On only if the app shows the person's contact list. New projects start Off. Existing projects keep their current behaviour until chosen, unless the Android 17 check below asks first (`null` does not mean On; read `contacts_enabled_android_effective` from `bdk_projects`). Whenever the next Android build has contacts on, Google Play asks for a Contacts declaration. On some Android phones the picker returns only the name, so an invite flow needs a way to type the address. Android only. Needs a rebuild and store update. |
| `local_network_enabled_android` | `true` or `false` only; once chosen it cannot be cleared; not chosen means Off. On lets the Android app connect to devices on the same wifi (printers, tills, smart-home hubs). With Off, Android 17 and later block those connections once the app is built on BDK's Android 17 update; until then nothing changes. With On, Android 17 and later ask people for this permission and Google Play asks for a declaration. `true` may be refused (see the Android 17 check). Needs a rebuild and store update. |
| `background_audio_enabled_android` | `true` or `false` only; once chosen it cannot be cleared; not chosen means Off; separate from `background_audio_ios`. On keeps sound playing after someone leaves the Android app; Android shows a notification while it plays and Google Play asks for a foreground service declaration. With Off, Android 17 and later stop the sound when the app goes to the background. `true` may be refused (see the Android 17 check). Needs a rebuild and store update. |
| `app_tracking_ios`, `background_audio_ios` | Boolean or `Yes` / `No`. |
| `background_location_enabled_android` | Boolean or `Yes` / `No`. Android only, for a real location need; needs the Play background-location declaration and extra Play review; needs a rebuild and store update. |
| `push_enabled` | Boolean or `Yes` / `No`. On by default. `No` builds the app without push: no permission prompt, and no OneSignal, Firebase or APNs keys needed. Turning push off or on takes a rebuild and store update; stored keys are kept. While push is off, don't set `onesignal_app_id` or ask for push keys. |
| `push_prompt_mode` | `automatic` (ask when the app opens, the default) or `manual` (ask only when the web app requests permission through the SDK). Applies while push is on; cannot be cleared. Updates apps already on phones without a rebuild, so get approval for the live change. |
| Seven `message_*` fields | Customer-approved purpose text, up to 2,000 characters each. |
| `ios_listing_info`, `android_listing_info` | Existing-listing status, not listing copy: exactly `No`, `Yes, built with BDK Native` or `Yes, built by another developer`. |
| `apple_account_holder_email` | The account holder's email; only for Individual accounts. |
| `apple_entity_type` | Exactly `Individual` or `Company / Organization`. |
| `tnc_accepted` | `true` only after explicit acceptance for this project. |
| `app_platform` | `bubble` or `code`; scopes which settings show, not the purchased platform. |
| `app_platform_name` | Optional text, up to 80 characters after clean-up. |
| `feature_badge_autoclear_android` | `Yes` / `No`: clear notifications and badge when the Android app opens. |
| `feature_badge_autoclear_ios` | `Yes` / `No`: clear the iOS app icon badge and the app's notifications when the iOS app opens. Absent or `Yes` (the default) clears them; `No` keeps the badge. Only matters while push is on. Takes a rebuild. |
| `feature_nfc_enabled_ios`, `feature_nfc_enabled_android` | `Yes` / `No`, per platform. |
| `feature_nfc_usage_description` | 1–150 characters; required when NFC is on for iOS. |
| `feature_nfc_launch_domain` | Optional bare domain, up to 253 characters, no scheme, port or path. |
| `feature_nfc_launch_path_prefix` | Optional, up to 2,000 characters; starts with a forward slash, then letters, digits and any of . _ ~ % / - (nothing else). Needs a launch domain. |
| `feature_health_read_enabled_ios`, `feature_health_read_enabled_android` | `Yes` / `No`, per platform. |
| `feature_health_read_types` | Comma-separated, up to 2,000 characters; required when health read is on. Case-sensitive: `steps`, `distance`, `activeCalories`, `heartRate`, `restingHeartRate`, `weight`, `height`, `bloodOxygen`, `sleep`, `workouts`. |
| `feature_health_read_usage_description` | Optional, up to 2,000 characters; blank uses a generated description. |
| `feature_health_read_privacy_policy_url` | Absolute HTTPS URL, up to 2,000 characters; required when health read is on. |
| `feature_share_inbound_enabled`, `feature_share_inbound_open_app` | `Yes` / `No`: sharing into the app on both platforms / bring the app forward after sharing on iOS. |
| `feature_share_inbound_types` | Comma-separated, up to 2,000 characters; at least one when on: `text`, `url`, `image`, `video`, `file`. |
| `feature_share_inbound_upload_url` | Absolute HTTPS URL, up to 2,000 characters; required when types include `image`, `video` or `file`. |
| `feature_share_inbound_max_size_mb` | Digit string for 1–200; required when types include `image`, `video` or `file`. |
| `feature_push_data_enabled` | `Yes` / `No`: silent data-only messages. Needs push on. |

**Android 17 check.** It applies when the product includes Android. `bdk_next` returns `android_check` with two lists of field names, `missing` and `blocked`, and `can_request_now` is false while either has entries.

- `missing` lists `contacts_enabled_android`: the `ask_user` field of the same answer carries the question. Ask the customer whether the Android app shows people a list of their contacts (picking one contact only means No), save their answer with `bdk_configure` as `true` or `false`, read `bdk_next` again, then request with the customer's build approval. Never answer for the customer. A request without the answer is refused with `android_answer_required`.
- `blocked` is not empty: a saved setting cannot be built for this app, and a request is refused with `android_setting_unavailable`. With the customer's approval change it (Off, or `coarse` / `precise`), save, then request again.
- Three values can be unavailable for an app: `local_network_enabled_android` `true`, `background_audio_enabled_android` `true` and `location_precision_android` `none`. When `bdk_configure` refuses one with `android_setting_unavailable`, every other Build Settings field sent in the same call is refused with it, so send these on their own.
- iOS-only requests are never refused for these.

Feature text is trimmed; `null` or an empty string clears text and choice fields, subject to required fields. One invalid value can reject its whole batch, so send live changes separately and check uncertain results on the portal. Time-sensitive notification fields are refused (`alpha_field`); don't offer them or describe them as coming.

## Refused field classes

- `portal_only_secret`: `branchio_live_api_key`, `branchio_live_secret`, `branchio_test_api_key`, `branchio_test_secret`, `chottulink_sdk_api_key`, `feature_share_inbound_upload_headers`, `feature_health_read_reviewer_demo_instructions`. The last two can hold sign-in details: portal only, never chat. Upload headers are required on the portal when image, video or file sharing is on (`{}` if none); reviewer demo instructions are required when health read is on.
- `portal_only_pairing`: `branchio_deeplinks_enabled`, `chottulink_deeplinks_enabled`, `branchio_universal_links_domain`, `branchio_app_id`, `chottulink_domain`.
- `provisioner_or_locked`: `firebase_project_id`, `android_keystore_file_urls`.
- `metadata_locked`: identity fields after purchase, or when required context can't be read.
- `clearing_unsupported`: metadata fields can't be cleared; omit the key or send a replacement.
- `unknown_field`: anything not documented.
- `invalid`: a rejected value.

After purchase, saved `apple_team_name`, `apple_team_id`, `apple_entity_type`, `apple_account_holder_email`, `ios_app_bundle_id`, `ios_app_listing_id`, `android_package_name` and `onesignal_app_id` are locked; only missing values can be filled. Locked identity changes need BDK admin, through the portal support chat.

## Instant changes and rebuilds

The website updates in the app instantly. Three settings also change apps already on phones without a rebuild: the launch URL (`launch_link`), the status-bar colour (`statusbar_color`) and push prompt timing (`push_prompt_mode`). Prompt timing applies on the next app launch, only affects people not yet asked, and apps built before Android v2.21 or iOS v2.16 always ask at launch.

Everything else on the build-settings form is build-time: icon, the three screens, orientation, permission messages, the Android contacts, local wifi devices, background audio and location settings, push on/off and push setup, deep-link setup and the native feature groups. On a delivered app these take effect in the next rebuild.

Screens: the customer replaces a splash, loading or transition image in Build Settings → Screens on the portal and saves. Then call `bdk_check` with `run: true` and read the result again after a minute.
