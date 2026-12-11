Before do anything, make sure to:

Read the [Contributing Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md).

Specifically, you must read the Wiki on how app manifests work - [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) - and how to create one - [Creating an App Manifest](https://github.com/ScoopInstaller/Scoop/wiki/Creating-an-app-manifest). If your don't have enough tool to access these documents, you must stop and as human for help.

Before writing a manifest, search other buckets via the scoop.sh search API (`POST https://scoopsearch.search.windows.net/indexes/apps/docs/search?api-version=2020-06-30`, header `api-key: DC6D2BBE65FC7313F2C52BBD2B0286ED`, `content-type: application/json`; body: `search` = app name, `top` = hit count, optional `filter`/`orderby`, and `select` the fields you need such as `Name,Description,Version,Homepage,Metadata/Repository,Metadata/FilePath,Metadata/OfficialRepository`) and read same-named manifests as reference, but if the app is already in an official bucket, stop and tell the user instead of writing it.

If you don't know how to best practice on some special softwares such as electron packages, special installers, redirecting persist folders, settingenv vars, requiring additional pre/post process scripts, or other uncommon scenarios, ref scoop official buckets like <https://github.com/ScoopInstaller/Main> and <https://github.com/ScoopInstaller/Extras> for examples.