# PrimeGraph Codemagic build scenario

This repository holds the one `codemagic.yaml` that Codemagic runs for every iOS and Android app
deployed from PrimeGraph. It holds no application code and no secrets.

## How it is used

Codemagic starts every build from a git repository and reads the build scenario from the
`codemagic.yaml` at its root. PrimeGraph registers this repository as the application in the
Codemagic account a project environment is linked to, and starts builds through the Codemagic API.

1. PrimeGraph assembles the final app of the deployed graph version and stores it as a `.tar.gz`
   archive behind a short-lived link.
2. PrimeGraph starts the `ios` or the `android` workflow, passing the link and the build
   parameters as environment variables.
3. The first step of the workflow downloads and unpacks the archive; the next steps build, sign
   and, when asked, publish the app.
4. PrimeGraph follows the build status and records the links to the build and its artifacts.

## Build variables

| Variable                                | Meaning                                                                        |
| --------------------------------------- | ------------------------------------------------------------------------------ |
| `PG_SOURCE_URL`                         | Short-lived HTTPS link to the application source archive                       |
| `PG_VERSION`                            | Version of the app: the semantic version of the deployed graph                 |
| `PG_DISTRIBUTION`                       | `build` (artifacts only), `testing` (TestFlight / internal track), `store`     |
| `PG_APP_NAME`                           | Name the artifacts carry: the package name of the deployed graph               |
| `PG_BUNDLE_ID`                          | iOS builds: the bundle identifier of the app                                   |
| `PG_PACKAGE_NAME`                       | Android builds: the application id of the app                                  |
| `PG_GRADLE_VERSION`, `PG_GRADLE_SHA256` | Android builds: the Gradle distribution the app is built with and its checksum |

The plain variables of the project environment the app reads travel as build variables under
their own names; secrets are never built into an app.

The build number is `PROJECT_BUILD_NUMBER`, the counter Codemagic keeps per application, so
every build of an application gets a greater number. The iOS build passes it to Xcode as the
project version; the Android build exports it as `PG_BUILD_NUMBER`, the version code the app
reads, 1 when unset.

Signing and store credentials come from a secure variable group of the Codemagic application;
`codemagic.yaml` lists their names.

## Store listing

The source archive carries a `store/` folder: `listing.json` names the app, its description file,
its logo and its screenshots. A build with `PG_DISTRIBUTION` set to `store` lays them out as the
listing of the app in the `en-US` locale and sends them to the store together with the app: to
App Store Connect with the name, the description and the screenshots, to Google Play with the
title, the full description, the icon and the phone screenshots. A build sent to testing carries
no listing.

## Versions

Builds are started from a tag of this repository, never from a branch, so a change of the scenario
never alters a deployment already made. The source of this repository lives in the PrimeGraph
monorepo; changes are made there and released here as a new tag.
