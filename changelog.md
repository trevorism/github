## 1.7.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

## 1.6.0

Use micronaut-utility-beans 3.0.2 and secure-http-utils 3.4.0: an app token is fetched once per process, shared by
concurrent callers, and refreshed a minute before it expires, so the fan-out to downstream services and the acceptance
suite stop minting a token per call.

## 1.5.0

Each instance accepts up to 50 concurrent requests, up from App Engine's default of 10, so the fan-out from a dashboard
load stays on the running instance instead of starting new ones.

## 1.4.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1. groovy-json now follows the platform's version.

## 1.3.0

Trust only auth's published key set for access tokens (micronaut-utility-beans 3.0.0): tokens signed with the former
shared HS512 key are refused, and the key set loads at startup and refreshes in the background, so requests never fetch
keys themselves.

## 1.2.0

Verify access tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0): RS256 tokens signed by a key in
auth's published key set are accepted alongside legacy HS512 tokens, which still need `signingKey`.

## 1.1.0

Update dependencies.

## 1.0.0

Update dependencies and access token.

## 0.10.0

Upgrade to Micronaut 5.0.0, Java 25, Gradle 9.5.1, and updated dependencies.

## 0.9.3

Update dependencies.

## 0.9.2

Update dependencies.

## 0.9.1

Rotate github PAT.

## 0.9.0

Add test and deploy events. Update dependencies.

## 0.8.0

Update to Micronaut 4, gradle 8.5, and rotate token.

## 0.7.0

Enable workflow dispatch input parameters, changing the API to accept 
any yaml/workflow input pairs.

## 0.6.0

Turn test type into a String parameter, upgrade dependencies

## 0.5.0

Migrate to micronaut, java 17 

## 0.4.0

Invoke github actions and view their status via the API

## 0.3.0

Move to github actions. Add ability to invoke actions, 
add/update secrets, and get latest release

## 0.2.2

Rotated API and Secret keys.

## 0.2.1

Rotated API key.

## 0.2.0

Updated dependencies to latest and improved documentation and testing.

## 0.1.0

Initial release with create/get/list/delete REST API for github repositories.
