# Writing a resource manager

A resource manager is a program that owns a collection of photographs - a folder on a disk, a cloud drive, a photo service - and wants Photo Duplicates Manager to find the duplicates in it.

**You implement nothing.** There is no contract you serve, no endpoint PDM calls, no address you have to expose. Your manager is an API client: it holds credentials, it walks its own resource, it sends PDM what it finds, and it shows the user whatever it wants to show them on its own screens.

That is the shape [#254](https://github.com/Iskandarus/photo-duplicates-manager/issues/254) settled and [#278](https://github.com/Iskandarus/photo-duplicates-manager/issues/278) finished. There used to be a second contract - a manifest, a walk, a read, a thumbnail, file operations - that PDM called into your service. It is withdrawn; [`resource-manager-api.md`](resource-manager-api.md) is the record of what it was and why it went.

The one document is [`core-api.v1.yaml`](core-api.v1.yaml), and the prose beside it is [`core-api.md`](core-api.md).

## Where to get this

This document, the contract and the rest of the prose ship as one zip, from the releases of **`Iskandarus/photo-duplicates-manager-releases`**, under a tag that begins `sdk-v`:

```text
pdm-resource-manager-sdk-3.0.0.zip     core API 3.0, first publication
pdm-resource-manager-sdk-3.0.1.zip     the same contract, a clearer guide
pdm-resource-manager-sdk-3.1.0.zip     core API 3.1: a device may sign in with a code
pdm-resource-manager-sdk-3.2.0.zip     core API 3.2: a reference may have 870 characters, a result per account
pdm-resource-manager-sdk-3.3.0.zip     core API 3.3: a page of a result holds whole groups
pdm-resource-manager-sdk-3.3.1.zip     the same contract, which now names the temporary copies PDM makes
pdm-resource-manager-sdk-3.4.0.zip     core API 3.4: the stream says that a search was interrupted, and a lost walk can be reported
pdm-resource-manager-sdk-3.5.0.zip     core API 3.5: a declaration has a size limit, and a text that is too long refuses its photograph
```

The first two numbers are the **core API version**, which is what your client negotiates with the `PDM-Core-Version` header on every request; the third counts re-publications of the same contract and means nothing to a client. A `.sha256` sits beside the zip.

The same documents are readable without downloading anything, at [github.com/Iskandarus/photo-duplicates-manager-releases/tree/HEAD/sdk](https://github.com/Iskandarus/photo-duplicates-manager-releases/tree/HEAD/sdk). That copy is pushed by the same script that assembles the zip, so it cannot say something different; it is always the newest publication, and the version it is at is on the `README.md` beside it. Take the zip when you want the contract on your disk to generate a client from.

PDM's own source is private, so what is in that zip is the whole of what an implementer is given - which is why the guide is written to be enough on its own, and why every document it links to travels with it. Sentences here sometimes name a file in PDM's repository; in the published copy those are plain text rather than links into a tree you do not have.

There is nothing to install in order to *write* a manager: it is an HTTP client of the contract, in whatever language you like. There is one tool worth having in order to *check* one, and it is **on the same release, under the same number**:

```text
pdm-harness-3.5.0-win-x64.zip          one self-contained file, nothing to install
pdm-harness-3.5.0-linux-x64.tar.gz
pdm-harness-3.5.0-osx-arm64.tar.gz
pdm-harness-3.5.0-osx-x64.tar.gz
```

`pdm-harness` plays the core on a loopback port and tells you what your manager got wrong; section 11a below says what it is for and [`manager-harness.md`](manager-harness.md) is the whole of it. One version covers both halves on purpose - a tool and a guide out of one release cannot disagree about which contract they describe. On macOS and Linux, `chmod +x pdm-harness` after unpacking. (There used to be a different tool, `pdm-conformance`, which checked a manager against the contract it *served*. It went with that contract - see [`resource-manager-api.md`](resource-manager-api.md).)

---

## 1. What you are building

Three things, and only the first is required.

| | What it does |
| --- | --- |
| **A scan driver** | Walks your resource, declares what it found, uploads the images PDM asks for. This is the whole of the integration. |
| **A frontend** (optional) | Whatever you want the user to see: your library, your account screen, the duplicate groups PDM found. It talks to your own backend and nowhere else. |
| **An account link** (optional) | If your resource belongs to somebody - a cloud account - connecting it is yours end to end. PDM never sees a token of yours and never runs your OAuth. |

What PDM contributes is the part that is hard: embeddings, similarity, grouping, job orchestration, resume and cancellation, and the storage behind all of it.

What PDM never has is anything readable about a photograph. It holds an identifier, a reference you minted, and the manager the two belong to. Its name, its preview, its location and whether it still exists are yours, and your own screens are where a person reads them.

---

## 2. Ten minutes

```text
1  POST /core/v1/tokens/app        exchange your client credentials for an app token
2  POST /core/v1/searches          open a search over a folderRef of yours
3  count your own resource, then walk it
4  POST /core/v1/searches/{id}/items          declare a batch, with expectedTotal; PDM answers per item
5  PUT  /core/v1/searches/{id}/items/{ref}/content    send the ones it asked for
6  POST /core/v1/searches/{id}/complete       the walk is over
7  GET  /core/v1/searches/{id}     watch it, or hold GET /core/v1/stream open
8  GET  /core/v1/results/{id}/groups          the duplicates, as references you recognise
```

Steps 4 and 5 are the loop, and step 4 is where the cost is decided: PDM answers each declared item with `cached`, `needsContent` or `rejected`, and an unchanged library uploads nothing at all.

### Count first, because nobody else can

`expectedTotal` on a declaration is how many images your whole walk will find. It is the denominator of the progress dialog somebody watches for the length of a scan, and **PDM has no way of producing one**: it is handed one batch at a time and never sees a folder, so a scan of a photo library used to show a number that only climbed with nothing to read it against.

None of the four managers PDM ships gets it for free either - no cloud service here has an operation that answers how many images a folder holds - so each does a listing pass with nothing opened, nothing hashed and nothing downloaded, in front of a scan that downloads and embeds every photograph it finds. Write yours for counting rather than performing the walk twice: ask for no per-item data beyond what tells you whether an item is a photograph, and page at your service's own maximum rather than at the batch size PDM accepts.

Four rules, and none of them is a burden:

- **Count only what you would declare.** An item you are going to filter out - a format `GET /core/v1/capabilities` does not list, a file that is not a photograph - is one that will not be in the result. The number at the end of the walk has to be the number actually processed.
- **Send it on every declaration.** It rides a call you are making anyway, and repeating it is what gets the number to a PDM that restarted mid-scan.
- **Being wrong is not an error.** Nothing loops until your count is reached and no search completes because of it, and PDM never reports it below what you have actually declared. Send a corrected number whenever you have one; it may move in either direction.
- **Sending nothing is allowed.** Omit the field and the screen says "found N so far", which is what every 2.2 client does. It is a percentage a person can read, not a requirement.

---

## 3. Register with PDM

A registration is a grant of authority to your code, so it is made by an administrator in PDM's admin panel rather than by you. What it carries:

| | |
| --- | --- |
| **id** | The short name everything keys on: `googledrive`, `dropbox`, yours. |
| **display name, description, icon** | What a person reads when PDM names your manager on a screen. Since #278 these are on the registration, because there is no manifest for PDM to fetch them from. |
| **client credentials** | An app id and a secret, issued once. The secret is shown at issuance and never again. |
| **granted scopes** | What you may call on the core API. Empty until somebody writes them down. |
| **frame origin** | Where your frontend is served from, when an administrator wants PDM's own start page to mount it. Optional, admin-granted, and never given to a manager the deployment did not ship. |
| **kind** | A **service** (a backend, the default) or an **app** (an application on people's devices, with no backend). It decides how you sign in - see below. |

### One secret, and what it is not

The client secret authenticates **you to PDM** on `/core/v1`. PDM stores it as a one-way hash and cannot use it for anything else.

There used to be a second, a signing key PDM proved itself to you with on every outbound call. PDM makes no outbound call. The key survives for exactly one purpose and only where an administrator mounts your frontend inside PDM's own window: PDM signs a short-lived token the **browser** carries to your origin, saying which user is looking at the page. If nobody frames your frontend, you never see it.

### Signing in with a code

Since core API 3.1 nobody has to copy a secret into your manager. Every client signs in the same way:

```text
1  POST /core/v1/device-authorizations          { resourceManagerId, deviceName } -> deviceCode, userCode
2  show userCode                                "Open PDM and enter WDJB-MJHT"
3  POST /core/v1/device-authorizations/redeem   { deviceCode }, every intervalSeconds, until 200
4  keep what came back where secrets are kept
```

What comes back depends on your registration's **kind**, which the administrator chose:

- **A service** - a backend of your own. An administrator types the code, and step 3 answers `kind: service` with your registration's `appId` and `appSecret`. From there you exchange them at `POST /core/v1/tokens/app` with a `userRef`, exactly as section 2 describes. Credentials an administrator issues in the panel still work the same way; the code only saves the copying.
- **An app** - an application on people's phones or tablets, with no backend to keep a secret in. Each device signs in for itself: the person it will act for types the code, and step 3 answers `kind: device` with a `deviceId` and `deviceSecret` of its own. Exchange them at `POST /core/v1/tokens/device` as basic auth, with no `userRef` - the credential names its person. An app's registration has **no** client credentials, and `POST /v1/tokens/app` refuses it.

The person approving sees your registration's name, the name you sent in step 1, the address the request came from and what the token would carry. A device can be signed out on PDM's Devices page, and its token stops on its next call. The answers to step 3 and what to do with each are in `core-api.v1.yaml` and [`core-api.md`](core-api.md) section 21.

---

## 4. Refs: opaque, URL-safe, stable, and yours

`imageRef`, `folderRef` and `accountRef` are opaque tokens you mint. PDM stores them and hands them back verbatim, and PDM never parses one.

They are restricted to `A-Z a-z 0-9 . _ ~ -`, may not be `.` or `..`, and a `folderRef` or an `imageRef` has at most 870 characters since 3.2 ([`core-api.md`](core-api.md) section 5). If your natural identifier is not URL-safe - a Windows path, a Dropbox path, anything with a slash - encode it, for example base64url. Encoded slashes in path segments are a reliable source of proxy and framework bugs, and the restriction also removes any temptation for PDM to read structure into a ref.

**Refs must stay stable for the lifetime of the item**, because PDM stores them in search results that outlive the search. When one does change - a move, on a source that addresses a file by its path - tell PDM the old one is gone (section 7) and declare the new one on the next scan.

`userRef` is the exception: it is **PDM's**, not yours. It is the opaque per (user, registration) reference PDM mints, and it is how you say which of your users a call is about without either side learning the other's identifiers.

---

## 5. The walk

Your walk, your cursor, your batch size. PDM has no concept of a directory and never asks you to recurse: how deep to go is your decision and needs nobody's permission.

Per batch:

1. **Declare** what you found: for each image, its `imageRef`, `sizeBytes`, and whichever of `contentHash` and `etag` you can produce cheaply.
2. **Read the answer.** Each item comes back `cached` (PDM already has an embedding for these exact bytes - send nothing), `needsContent` (send the bytes) or `rejected` (with a reason).
3. **Send only what was asked for**, one `PUT` per image, and never before checking you have a credit.

`contentHash` and `etag` are what make a repeat scan free. Either is enough; a manager that supplies neither is correct, and pays for it by uploading a library it has already uploaded once.

`contentHash` and `etag` have at most 256 Unicode characters, and `mimeType` 128. An item over one of them is `rejected` with `invalid_request`, the search goes on with the others, and its `notices` says `declaration_too_long` (3.5). Send a hash of a longer value rather than cutting it, because two versions of a file may begin the same. The whole body has a limit too, `limits.maxDeclarationBytes` of `GET /core/v1/capabilities` (3.5), and over it the call is `413 payload_too_large` and nothing of it is declared. A batch in compact JSON within `limits.maxItemsPerBatch` and the field lengths never meets it; if you indent your JSON or send fields of your own, compare the size of your body with it.

### Enumerate what PDM can read

`GET /core/v1/capabilities` answers `formats`, with `mediaTypes` and `extensions`. It is what this deployment can turn into an embedding, and it is the only list worth filtering your walk against: your service knows what it can serve you, and what PDM can decode is PDM's to say. Use whichever spelling suits your source - names or types - and match case-insensitively.

**Read it per scan and do not pin a copy.** The list grows in minors, and a manager holding the copy it read in 2.2 is one whose users cannot scan whatever a later minor adds. A deployment older than 2.2 answers no `formats` at all, which means it did not say rather than that it can decode nothing - enumerate as you would have.

An item whose `mimeType` names an image format absent from the list is `rejected` with `unsupported_format`, before any bytes are asked for. An item that names **no** media type, or `application/octet-stream`, is never refused for its format: silence is not a claim, and PDM identifies those from their own leading bytes. So declaring nothing is safe and guessing is not.

### Credits are the backpressure

PDM holds an image in memory from its first byte until the pipeline is done with it, so it tells you how many it will take at once. A credit is **one image**, not a rate and not bytes.

The balance is on the answer to every batch, on `GET /core/v1/searches/{id}`, and pushed as `ingest_credits` on the stream. Read it **before you open an image**, not after: nothing is worse than pulling a 20 MB photograph off somebody's cloud account to find out at the last byte that there was no room for it.

`GET /core/v1/stream` is an optimisation, never a requirement. A driver that reads the balance off the batch answers alone is correct with no stream at all.

### Ending the walk

`POST /core/v1/searches/{searchId}/complete` says the walk is over. It is the only thing that gives PDM a denominator - until then a scan honestly reports "found N so far" rather than a percentage against a number nobody knows.

**Say how many you will not send.** Count the images PDM answered `needsContent` that you could not deliver (the file is gone, your service refuses it for good, your attempts are used up) and send the number as `undeliveredTotal` (3.1). Leave out the ones PDM answered `rejected`. Without it the search waits for them, up to `limits.ingestPartialSeconds` after this call; with it the search goes on as soon as no more than that number is owed.

The result counts what was left out as `totalUncheckedImages`: these, the files over `limits.maxImageBytes`, the photographs whose `imageRef` is over 870 characters or whose `contentHash`, `etag` or `mimeType` is over its length, and the ones PDM could not process. Show it beside the groups, because a result with a number there does not answer for the whole folder.

### Resuming, and what PDM cannot hand back

A search whose run was lost to a crash, a restart or a stop of the server is `interrupted`, and `POST /core/v1/searches/{searchId}/resume` opens it again. A withdrawal of your access stops a running search the same way. A page you hold open learns of it from `search_interrupted` on the stream (3.4), which carries `searchId`, `resourceManagerId` and `at`; when your access is withdrawn, `search_ended` with `cancelled` may come first. **If your backend relays only the kinds it knows to its own page, add this one.** It is not sent for every interruption, so keep reading the searches when your page opens.

**A walk you lost is yours to report (3.4).** If your process is restarted in the middle of a walk, the search stays `running` and PDM cannot tell that nothing feeds it. When your user's page reads its searches, take every one that answers `credits` and that no walk of yours feeds, call `complete` on it with `outcome: "interrupted"`, and read the searches again: it is `interrupted` now and can be resumed. A run that is slow to stop reads `running` without `credits` for a little longer. Never report a search whose start or resume you are still waiting for an answer to, or one you are cancelling: PDM may hold it before your walk exists. If you run more than one instance, or your app runs on several devices of one person, each of them sees the searches of the others: report only a search that you started or resumed yourself and whose walk you know is gone. A `409` is harmless: the walk was closed or the search ended in the meantime. A PDM older than 3.4 answers `400 invalid_request` and changes nothing.

Three things about the answer are worth knowing before you offer a Continue button.

- **It is a new search.** The response carries a new `searchId` with `resumedFromSearchId` naming the old one, so the walk you start is keyed by the new id. There is no cursor to pick up: PDM keeps none, because the walk is yours. Walk your resource again from the top - an unchanged library re-declares its contents and uploads nothing (`cached`), which is what makes that cheap.
- **`folderRef` and `accountRef` come back on it**, and they are the search's own. Take both from the answer rather than from whatever your screens are set to now: a person can have moved on to another account between the interruption and the Continue, and their scan did not.
- **Anything else you walked with is yours to remember.** PDM never hears whether your walk descends, so it cannot hand that back either. If your walk has parameters of its own, store them against the `searchId` somewhere that survives a restart - a restart being exactly what made the search resumable. PDM's own four managers keep a row per search for this; see `manager-scan-driver.md` section 3c.

---

## 6. Showing the user

Everything readable is yours, and you already have all of it.

- **Names, locations, previews.** Your source knows them; PDM never did without asking you.
- **Whether a file still exists.** Same.
- **Recycle, delete, move.** Your file operations, on your resource, with your credentials.

What you read from PDM is what only PDM has: which of your references are in which duplicate group, and how similar they are. `GET /core/v1/results/{resultId}/groups` answers in references you minted, so joining them against your own state is a dictionary lookup.

A tile costs you one preview from your own source and a page costs you one metadata call to your own backend. Neither goes through PDM, which is the whole point: PDM relaying a request to fetch a file from the program that started the request was three hops to do nothing.

### Do not make them wait for the end

A scan of a hundred thousand photographs runs for a long time, and duplicates exist long before a result does. `GET /core/v1/searches/{searchId}/groups` answers with the groups the running search has formed so far, in the same paged shape a finished result's page has, and `search_groups` on the stream says when there is more to read.

Three things to know before you draw it. It is a **snapshot and not an accumulation**: each one replaces its predecessor, so re-reading never double-counts and a dropped message costs nothing. Its `groupId` is **stable across the snapshots of one search and is not the identifier the saved result will carry** - use it to key your rendering and for nothing else. And an **empty page is an ordinary answer**: before the grouping stage, after it, and once the result is written there are no live groups, so when the search ends you switch to `GET /core/v1/results/{resultId}/groups` rather than treating the empty page as a scan that found nothing.

**Page both by `totalPages`, and honour `isPartial`.** The version PDM served, which its `PDM-Core-Version` response header states, decides what a page holds. Served as 3.3, a page holds whole groups, so it can hold more photographs than `pageSize`, and dividing `totalItems` by `pageSize` misses the last groups. Served as 3.0 to 3.2, a page may cut a group and says so with `isPartial`. **Sending 3.3 does not rule the second kind out**: a deployment older than 3.3 answers every client with it. So never choose which photographs of a group to delete while `isPartial` is true, because the rest of the group is on another page. The table is in [`core-api.md`](core-api.md) section 8.

---

## 7. When a file goes away

You deleted it, the user deleted it elsewhere, it moved and your reference changed. Whatever the cause, `POST /core/v1/images/gone` reports the references, and PDM drops them from every stored result that names them, or, when the report names an account, from those of that account and those that name no account - which is the part you cannot do, because you do not know which results those are.

Three rules worth stating:

- **Report a move only when the reference actually changed.** A source that addresses a file by an id keeps that id across a move; reporting it gone would cost the photograph its duplicate groups for nothing. A source that addresses a file by its path has a new reference and must report the old one.
- **Name the account if your references are paths, or may be the same in two accounts of one person (3.4).** Send `accountRef` in the report, the value you started the search with, for the account the files were in. Without it a file you deleted in one account also leaves the results of another that holds the same reference, although that file is still there. A result of another account then keeps the photograph; a result that names no account (its search named none, it was imported, or it was saved before the account was recorded) is always reached. A reference that no such result holds is counted in `unknownRefs`. At most 200 characters, absent or blank reaches every account, and a PDM older than 3.4 ignores the field and does that too.
- **`images:forget` is narrowed by no user permission**, deliberately. The deletion already happened, and gating the report would leave a read-only user's results naming files that do not exist, for ever.

---

## 8. Your own frontend

Optional, and yours whatever you build it in - a web page, a desktop window, a phone app. It talks to your backend, and your backend holds the app token.

If an administrator grants your **frame origin**, PDM's start page can mount your page in a frame. Two documents have to agree for that to work: PDM's `frame-src`, composed from the grant, and your own `frame-ancestors`. When the frame boots, PDM hands it a short-lived token naming the user; you exchange it for a session of your own, on your own origin, and PDM's credentials never leave PDM's origin.

Nothing about that path is required. A manager whose frontend is opened somewhere else works exactly the same way; it simply learns which user it is acting for by its own means.

---

## 9. Errors

`application/problem+json`, with a machine-readable `code` you branch on and a `title` and `detail` you do not. The vocabulary is in `core-api.v1.yaml`; the two pairs worth telling apart:

- `insufficient_scope` against `insufficient_permission`: "an administrator has to grant you this" against "this user may not do it".
- `rate_limited` against `ingest_credit_exhausted`: "wait the stated seconds" against "wait to be told there is room". The second carries no `Retry-After`, because what has to happen is an image finishing being embedded and there is no honest number of seconds for that.

---

## 10. Versioning

Send `PDM-Core-Version` on every request with the version you were built against; PDM answers with what it served. The minor is negotiated down to the older side: an older manager keeps the behaviour of the version it names, and a manager newer than the deployment gets the deployment's own minor, with the behaviour of that minor, so keep handling what an older core answers. **Without the header you get the newest behaviour the deployment has**, and that is not only new fields: on a deployment of 3.3 or later it includes pages of whole groups, where a client that divides `totalItems` by `pageSize` never reads the last groups. A **major** is refused rather than degraded, with both versions named - so a client written against an earlier major gets a diagnosis and not a mystery. This deployment serves 3.5; a client asking for 1.x or 2.x is answered `400 unsupported_core_version` naming both sides.

The rules are [`version-compatibility.md`](version-compatibility.md), and every change is in [`contracts/CHANGELOG.md`](CHANGELOG.md), whose second column is written for an implementer who does nothing.

---

## 11. Before you ship

- Your refs are stable, URL-safe, and something your own code can resolve back to an item.
- Your walk declares `contentHash` or `etag`, so a second scan of an unchanged library uploads nothing.
- Your walk is filtered by `formats` from `GET /core/v1/capabilities`, read per scan rather than compiled in.
- You check the credit balance **before** opening an image, and you never send without one.
- You call `complete` when the walk ends, including when it ends badly, and say how many images you will not send.
- You show `totalUncheckedImages` beside a result.
- If you offer a Continue button, a resumed walk uses the search's own `folderRef` and `accountRef` and whatever else you recorded against it - not the state of your screens today.
- You report a deleted reference with `POST /core/v1/images/gone`.
- Your secret is in a secret store, not in a file you commit.
- Your frontend, if you have one, talks to your backend and nowhere else.

### 11a. And check it against something that answers back

Every line above is a sequence you have to get right, and a sequence is a poor thing to check by reading. `pdm-harness` is a program that **plays the core**: it serves the caller's half of this contract on a loopback port, records what your manager sends, and says which of twenty-three rules it broke and at which call.

```text
pdm-harness --ui
```

It prints a root, an app id, a secret and a `userRef`. Point your manager's core API configuration at those, start a scan the way a person would, and watch the timeline. An app runs it as `pdm-harness --clients app` and signs in with a code, which the harness approves itself. It ends by itself and exits 0, 1 or 2, so the same command fails a build.

It does not merely watch. It answers a smaller deployment than any real one, so a hard-coded batch size is wrong in the first thirty seconds; it answers the first item of every batch `cached`, so a manager that sends the bytes anyway is seen doing it; and once, mid-scan, it cuts the event stream and withholds the credit balance from every answer - because a manager that waits to be told about a credit rather than reading the search waits for ever, and that is a defect nobody finds by reading their own code.

PDM's own four managers are driven against it in CI, which is the only thing that stops the implementations we ship drifting from what this guide tells you to do. [`manager-harness.md`](manager-harness.md) is the whole of it.

## Where to read further

| | |
| --- | --- |
| [`core-api.md`](core-api.md) | The one contract, in prose. Section 9 is the ingest path and the format list; section 18 is what a deployment actually serves. |
| [`manager-scan-driver.md`](manager-scan-driver.md) | How PDM's own four managers drive a scan, including the parts that are only obvious after you have written one. |
| [`resource-manager-frontend.md`](resource-manager-frontend.md) | What a manager's own frontend looks like, and the rules a framed one has to keep. |
| [`manager-harness.md`](manager-harness.md) | `pdm-harness`: a program that plays the core so you can check your manager against a socket rather than against a document. |
| [`resource-manager-api.md`](resource-manager-api.md) | The record of the contract that was withdrawn, if you found a reference to it somewhere. |
