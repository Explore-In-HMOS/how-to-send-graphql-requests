# How to Send GraphQl Requests

HarmonyOS smart watch codelab for GraphQL over HTTP: a three-page `Swiper` sends a POST with a JSON body to public GraphQL endpoints and shows the result. Page one sends a query without variables (`__typename`), page two a query with inline arguments (`user(id: 1)` posts), page three a query with a `$options` variable for pagination (page 2, limit 5); the last two print the first two post IDs and titles. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with a `Swiper` |
| SDK | HarmonyOS target 6.0.0(20), compatible 5.1.0(18) (`build-profile.json5`); hvigor model 6.0.0 |
| Kits | Network Kit through `@ohos.net.http` (`createHttp`, `request` with `POST`) |
| Permissions | `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5, Huawei Watch Ultimate 2, DevEco Studio emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Three swiper pages, one button each; the shared `message` resets on swipe |
| `entry/src/main/ets/service/GraphQLService.ets` | Endpoint hosts and the three `fetch*` methods (POST, `Content-Type: application/json`, string response, parse) |
| `entry/src/main/ets/model/QueryModel.ets` | Query strings and request bodies; `dynamicVariableBody(page, limit)` builds `{ query, variables: { options: { paginate } } }` |
| `entry/src/main/ets/model/DefaultReturnModel.ets`, `StaticReturnModel.ets`, `DynamicReturnModel.ets` | Response shapes for the three queries |

## Before it runs

- Endpoints are hard-coded in `GraphQLService.ets`: `flyby-router-demo.herokuapp.com` for the default query, `graphqlzero.almansi.me/api` for the two variable queries. Both are third-party public services; if one is down, change the host there.
- The watch needs internet access.

## Request notes

- A GraphQL request is a POST whose body is `JSON.stringify({ query, variables })`; variables are typed in the query header (`$options: PageQueryOptions`).
- The `.finally(...)` return value in each `fetch*` is ignored by JavaScript, so a failed request rejects instead of returning "Couldn't send request". Add a `.catch` if you need an error message on screen.
- The parsers read `data[0]` and `data[1]` without checks; a response with fewer posts throws.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
