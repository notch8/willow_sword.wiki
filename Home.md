# Welcome to the willow_sword wiki!

Welcome to the Notch8 willow_sword fork wiki! For the full legacy documentation, please see [CottageLabs/willow_sword/wiki](https://github.com/CottageLabs/willow_sword/wiki). This fork provides SWORD V2 support for Valkyrized Hyrax/Hyku implementations.

**NOTE:** This fork only supports Valkyrized Hyrax (and Hyku, which is the primary host) implementations.

> **Two API surfaces.** This page documents the **current** SWORDv2 API mounted under `/sword/v2/`. The earlier non-namespaced routes (`/sword/collections/...`) still exist and are documented in [`V2 Legacy`](https://github.com/notch8/willow_sword/wiki/V2-Legacy). New integrations should target `/sword/v2/`. The legacy v1 page is preserved for clients that haven't migrated yet.

# Hyku's SWORD V2 API Documentation (`/sword/v2/`)

## What changed from v1

| | v1 (legacy) | v2 (current) |
| --- | --- | --- |
| Mount path | `/sword/...` | `/sword/v2/...` |
| Resource paths | Deeply nested: `/collections/:c/works/:w/file_sets/:fs` | Flat: `/v2/works/:id`, `/v2/file_sets/:id` |
| Single-resource response | Atom `<feed>` | Atom `<entry>` |
| Service document root | `<feed>` | `<service>` (true SWORDv2 `app:service`) |
| Member links | Nested `<entry>` elements | `<link rel="edit-media">` per file set, `<link rel="related">` per child work |
| Auth failure codes | Mixed | 401 on missing/unknown key, 403 on tenant access denial |

The v2 surface follows the SWORDv2 / AtomPub conventions more strictly. Clients building against v2 can rely on each resource having a stable Edit-IRI returned in the response (`<link rel="edit">`).

## Overview

Hyku ships with WillowSword pre-installed. All tenants can deposit through the SWORDv2 endpoints once a user has an API key. This page describes the v2 endpoints served by the willow_sword engine when mounted in a Hyku tenant.

Examples below use `https://dev-hyku.localhost.direct/` as the base URL — replace with your own tenant host (e.g., `https://yourtenant.hykucommons.org/`).

## Installation

Add to the host application's `Gemfile`:

```ruby
gem 'willow_sword', git: 'https://github.com/notch8/willow_sword.git'
```

Then:

```bash
$ bundle
$ bundle exec rails generate willow_sword:install
$ bundle exec rails db:migrate
```

Mount the engine in `config/routes.rb`:

```ruby
mount WillowSword::Engine => '/sword'
```

## Configuration

Configure in `config/initializers/willow_sword.rb`:

```ruby
WillowSword.setup do |config|
  # Title used by the SWORD server in the service document
  config.title = 'Hyrax Sword V2 server'
  # Default collection used when no collection is supplied
  config.default_collection = { id: 'default', title: ['Default collection'] }
  # Model names used when retrieving collections
  config.collection_models = ['Collection']
  # Work models supported by SWORD
  config.work_models = ['Work']
  # File set model
  config.file_set_models = ['FileSet']
  # Drop attributes that aren't on the model's permitted list
  config.allow_only_permitted_attributes = true
  # XML mappings (DC | MODS | Hyku)
  config.xml_mapping_create = 'DC'
  config.xml_mapping_read = 'DC'
  # Require the Api-key header
  config.authorize_request = true
  # Default work model when none supplied
  config.default_work_model = 'GenericWork'
end
```

## Authentication

Every request must include an API key:

```
Api-key: example-key-12345
```

The v2 endpoints distinguish two failure modes:

| Condition | Status |
| --- | --- |
| Header missing or key unknown | `401 Unauthorized` |
| Key valid but the user has no access to this tenant's repository | `403 Forbidden` |

### API Key Generation

API keys are currently generated through the Rails console:

```ruby
require 'securerandom'
u = User.find_by_email('hyku_user@instance.test')
u.api_key = SecureRandom.uuid
u.save!
```

## Request Headers

These SWORD/HTTP headers are recognized across the v2 endpoints (parsed in `WillowSword::FetchHeaders`):

| Header | Purpose |
| --- | --- |
| `Api-key` | Authentication. Required when `config.authorize_request` is true. |
| `Content-Type` | MIME type of the request body (e.g., `application/xml`, `application/zip`). |
| `Content-Disposition` | Carries the filename: `attachment; filename=metadata.xml`. |
| `Content-MD5` | Optional MD5 of the request body for integrity checks. |
| `Packaging` | Package format IRI (e.g., `http://purl.org/net/sword/package/BagIt`). |
| `In-Progress` | SWORD flag — set to `false` to indicate a final deposit. |
| `On-Behalf-Of` | Email of the user the deposit is being made for (mediated deposit). |
| `Slug` | Suggested identifier for the new resource. |
| `Hyrax-Work-Model` | Selects the Hyrax work class (e.g., `Monograph`, `Etd`). Use either the bare name or the `*Resource` form; the Valkyrie variant is preferred when available. |

## Metadata Namespaces

The v2 responses are emitted by `WillowSword::V2::HykuCrosswalk` and use four namespaces in addition to Atom:

| Prefix | Namespace URI | Purpose |
| --- | --- | --- |
| `dc` | `http://purl.org/dc/elements/1.1/` | Dublin Core elements (broad client compatibility) |
| `dcterms` | `http://purl.org/dc/terms/` | Dublin Core Terms (extended set) |
| `h4cmeta` | `https://hykucommons.org/schema/metadata` | Hyku Commons descriptive metadata |
| `h4csys` | `https://hykucommons.org/schema/system` | Hyku Commons system metadata (internal IDs, timestamps, etc.) |

A handful of canonical Dublin Core terms (`title`, `creator`, `subject`, `description`, `publisher`, `contributor`, `date_created`, `format`, `identifier`, `language`, `source`, `rights_statement`, `resource_type`, `coverage`, `rights_holder`, `rights_notes`, `related_item_id`) are emitted with the `dc:` prefix even though they would otherwise be `dcterms:`. This keeps backwards compatibility with clients that only understand `dc`.

### Example entry

```xml
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:dc="http://purl.org/dc/elements/1.1/"
       xmlns:dcterms="http://purl.org/dc/terms/"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system">
  <id>work-123</id>
  <title>A Test, For Documentation</title>
  <author><name>A Creator</name></author>
  <updated>2025-02-05T22:19:27Z</updated>
  <content src="https://dev-hyku.localhost.direct/concern/monographs/work-123" type="text/html"/>
  <link rel="edit" href="https://dev-hyku.localhost.direct/sword/v2/works/work-123"/>
  <link rel="edit-media" href="https://dev-hyku.localhost.direct/sword/v2/file_sets/file-set-abc"/>
  <link rel="related" href="https://dev-hyku.localhost.direct/sword/v2/works/child-work-789"/>
  <summary>This is a test work</summary>
  <h4csys:internal_resource>Monograph</h4csys:internal_resource>
  <h4csys:created_at>2024-07-10 23:04:45 UTC</h4csys:created_at>
  <h4csys:updated_at>2025-02-05 22:19:27 UTC</h4csys:updated_at>
  <h4cmeta:keyword>Digital Preservation</h4cmeta:keyword>
  <h4cmeta:resource_type>Text</h4cmeta:resource_type>
  <h4cmeta:visibility>open</h4cmeta:visibility>
  <dc:title>A Test, For Documentation</dc:title>
  <dc:creator>A Creator</dc:creator>
  <dc:rights>http://rightsstatements.org/vocab/InC/1.0/</dc:rights>
  <!-- additional metadata fields ... -->
</entry>
```

## Endpoints

The v2 namespace exposes:

| Verb | Path | Purpose |
| --- | --- | --- |
| `GET` | `/sword/v2/service_document` | SWORD service document |
| `GET` | `/sword/v2/collections/:id` | Atom feed of works in a collection or admin set |
| `POST` | `/sword/v2/collections/:collection_id/works` | Create a work in a collection / admin set |
| `GET` | `/sword/v2/works/:id` | Retrieve a work as an Atom entry |
| `PUT` | `/sword/v2/works/:id` | Update a work's metadata |
| `POST` | `/sword/v2/works/:work_id/file_sets` | Add a file set to an existing work |
| `GET` | `/sword/v2/file_sets/:id` | Retrieve a file set as an Atom entry |
| `PUT` | `/sword/v2/file_sets/:id` | Update a file set's metadata |

Each endpoint returns the standard SWORD `<sword:error>` payload on failure (see [Error Responses](#error-responses)).

---

### 1. Get Service Document

Returns the SWORDv2 service document describing this tenant's collections and accepted package formats.

**Request:**

```bash
curl --request GET \
  --url https://dev-hyku.localhost.direct/sword/v2/service_document \
  --header 'Api-key: example-key-12345'
```

**Response (`200 OK`):**

```xml
<service xmlns="http://www.w3.org/2007/app"
         xmlns:atom="http://www.w3.org/2005/Atom"
         xmlns:dcterms="http://purl.org/dc/terms/"
         xmlns:sword="http://purl.org/net/sword/terms/"
         xmlns:h4csys="https://hykucommons.org/schema/system">
  <sword:version>2.0</sword:version>
  <workspace collections="2">
    <atom:title>Hyrax Sword V2 server</atom:title>
    <collection href="https://dev-hyku.localhost.direct/sword/v2/collections/default">
      <atom:title>Default Admin Set</atom:title>
      <h4csys:type>AdminSet</h4csys:type>
      <accept>*/*</accept>
      <accept alternate="multipart-related">*/*</accept>
      <sword:collectionPolicy>TODO: Collection Policy</sword:collectionPolicy>
      <dcterms:abstract></dcterms:abstract>
      <sword:mediation>true</sword:mediation>
      <sword:treatment>TODO: Treatment description</sword:treatment>
      <sword:acceptPackaging>http://purl.org/net/sword/package/SimpleZip</sword:acceptPackaging>
      <sword:acceptPackaging>http://purl.org/net/sword/package/BagIt</sword:acceptPackaging>
      <sword:acceptPackaging>http://purl.org/net/sword/package/Binary</sword:acceptPackaging>
    </collection>
    <collection href="https://dev-hyku.localhost.direct/sword/v2/collections/some-collection-id">
      <atom:title>A User Collection</atom:title>
      <h4csys:type>Collection</h4csys:type>
      <accept>*/*</accept>
      <accept alternate="multipart-related">*/*</accept>
      <sword:collectionPolicy>TODO: Collection Policy</sword:collectionPolicy>
      <dcterms:abstract>An optional collection description.</dcterms:abstract>
      <sword:mediation>true</sword:mediation>
      <sword:treatment>TODO: Treatment description</sword:treatment>
      <sword:acceptPackaging>http://purl.org/net/sword/package/SimpleZip</sword:acceptPackaging>
      <sword:acceptPackaging>http://purl.org/net/sword/package/BagIt</sword:acceptPackaging>
      <sword:acceptPackaging>http://purl.org/net/sword/package/Binary</sword:acceptPackaging>
    </collection>
  </workspace>
</service>
```

The `h4csys:type` element distinguishes Hyrax Admin Sets from end-user Collections:

| Type | Description |
| --- | --- |
| `AdminSet` | Hyrax Admin Set, used for policy and workflow control |
| `Collection` | End-user collection, used to organise works |

---

### 2. Get Collection

Lists the works in a collection or admin set as an Atom feed.

**Request:**

```bash
curl --request GET \
  --url https://dev-hyku.localhost.direct/sword/v2/collections/some-collection-id \
  --header 'Api-key: example-key-12345'
```

**Response (`200 OK`):**

```xml
<feed xmlns="http://www.w3.org/2005/Atom"
      xmlns:h4csys="https://hykucommons.org/schema/system">
  <id>some-collection-id</id>
  <title>A User Collection</title>
  <h4csys:type>Collection</h4csys:type>
  <link rel="edit" href="https://dev-hyku.localhost.direct/sword/v2/collections/some-collection-id"/>
  <entry>
    <id>work-123</id>
    <title>A Test Work</title>
    <author><name>A Creator</name></author>
    <updated>2025-02-05T22:19:27Z</updated>
    <content src="https://dev-hyku.localhost.direct/concern/monographs/work-123" type="text/html"/>
    <link rel="edit" href="https://dev-hyku.localhost.direct/sword/v2/works/work-123"/>
    <link rel="edit-media" href="https://dev-hyku.localhost.direct/sword/v2/file_sets/file-set-abc"/>
    <summary>A test work</summary>
  </entry>
  <!-- one <entry> per work in the collection -->
</feed>
```

Passing an Admin Set ID also works — the same feed shape is returned with `<h4csys:type>AdminSet</h4csys:type>`.

---

### 3. Create a Work

Creates a new work inside the supplied collection or admin set. The path segment `:collection_id` accepts:

- A collection ID
- An admin set ID
- The literal string `default` to use the tenant's default admin set

#### a. Binary metadata (XML body)

**Request:**

```bash
curl --request POST \
  --url https://dev-hyku.localhost.direct/sword/v2/collections/default/works \
  --header 'Content-Disposition: attachment; filename=metadata.xml' \
  --header 'Content-Type: application/xml' \
  --header 'In-Progress: false' \
  --header 'Packaging: application/atom+xml;type=entry' \
  --header 'Hyrax-Work-Model: Monograph' \
  --header 'Api-key: example-key-12345' \
  --data-binary @metadata.xml
```

`Hyrax-Work-Model` is optional — when omitted the server uses `config.default_work_model`. You can also embed `<internal_resource>Monograph</internal_resource>` inside the metadata XML instead of sending the header.

**Response (`201 Created`):**

```xml
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:dc="http://purl.org/dc/elements/1.1/"
       xmlns:dcterms="http://purl.org/dc/terms/"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system">
  <id>ddb7aef4-ef23-4cdb-a777-78d3f35126d9</id>
  <title>DPC's Rapid Assessment Model (version 3)</title>
  <author><name>Digital Preservation Coalition</name></author>
  <updated>2026-05-01T15:30:00Z</updated>
  <content src="https://dev-hyku.localhost.direct/concern/monographs/ddb7aef4-ef23-4cdb-a777-78d3f35126d9" type="text/html"/>
  <link rel="edit" href="https://dev-hyku.localhost.direct/sword/v2/works/ddb7aef4-ef23-4cdb-a777-78d3f35126d9"/>
  <summary>This document includes introductory information ...</summary>
  <h4csys:internal_resource>Monograph</h4csys:internal_resource>
  <h4cmeta:keyword>Digital Preservation</h4cmeta:keyword>
  <h4cmeta:resource_type>Text</h4cmeta:resource_type>
  <h4cmeta:visibility>open</h4cmeta:visibility>
  <dc:title>DPC's Rapid Assessment Model (version 3)</dc:title>
  <dc:creator>Digital Preservation Coalition</dc:creator>
  <dc:rights>http://rightsstatements.org/vocab/InC/1.0/</dc:rights>
  <dc:type>Text</dc:type>
  <!-- additional fields ... -->
</entry>
```

#### b. Form-data metadata

**Request:**

```bash
curl --request POST \
  --url https://dev-hyku.localhost.direct/sword/v2/collections/default/works \
  --header 'In-Progress: false' \
  --header 'Hyrax-Work-Model: Monograph' \
  --header 'Api-key: example-key-12345' \
  -F metadata=@metadata.xml
```

Response shape is identical to the binary form.

#### c. SimpleZip with files

**Request:**

```bash
curl --request POST \
  --url https://dev-hyku.localhost.direct/sword/v2/collections/default/works \
  --header 'Content-Disposition: attachment; filename=testPackage.zip' \
  --header 'Content-Type: application/zip' \
  --header 'In-Progress: false' \
  --header 'Hyrax-Work-Model: Monograph' \
  --header 'Api-key: example-key-12345' \
  --data-binary @testPackage.zip
```

The response is the work's Atom entry, plus one `<link rel="edit-media" href="/sword/v2/file_sets/...">` per file set created from the zip's contents:

```xml
<entry xmlns="http://www.w3.org/2005/Atom" ...>
  <id>ddb7aef4-ef23-4cdb-a777-78d3f35126d9</id>
  <title>DPC's Rapid Assessment Model (version 3)</title>
  <content src="https://dev-hyku.localhost.direct/concern/monographs/ddb7aef4-ef23-4cdb-a777-78d3f35126d9" type="text/html"/>
  <link rel="edit" href="https://dev-hyku.localhost.direct/sword/v2/works/ddb7aef4-ef23-4cdb-a777-78d3f35126d9"/>
  <link rel="edit-media" href="https://dev-hyku.localhost.direct/sword/v2/file_sets/c7426a7f-def1-481d-abf3-dcd54b5c9ef2"/>
  <link rel="edit-media" href="https://dev-hyku.localhost.direct/sword/v2/file_sets/8b2a1e01-1234-4abc-9f01-deadbeef0001"/>
  <!-- ... -->
</entry>
```

#### d. BagIt package

Same as SimpleZip but with the `Packaging` header:

```bash
curl --request POST \
  --url https://dev-hyku.localhost.direct/sword/v2/collections/default/works \
  --header 'Content-Disposition: attachment; filename=testPackageBagIt.zip' \
  --header 'Content-Type: application/zip' \
  --header 'Packaging: http://purl.org/net/sword/package/BagIt' \
  --header 'In-Progress: false' \
  --header 'Hyrax-Work-Model: Monograph' \
  --header 'Api-key: example-key-12345' \
  --data-binary @testPackageBagIt.zip
```

A bag with files outside the manifest returns `422 Unprocessable Entity`.

#### Selecting the destination

Three ways to choose where the work lands, in order of precedence:

1. **Path segment** — preferred. `/sword/v2/collections/{admin_set_id}/works`.
2. **Embedded metadata** — `<admin_set_id>...</admin_set_id>` (or `<member_of_collection_ids>...</member_of_collection_ids>` for collections) inside the metadata XML. If both the path and the metadata point at admin sets, the metadata wins.
3. **Default admin set** — used if neither is supplied or the supplied ID is invalid. Use the literal `default` in the path to opt in explicitly.

#### Visibility, embargo, lease

These are driven entirely by metadata fields. Lease example (`metadata_with_lease.xml`):

```xml
<metadata>
  <title>...</title>
  <visibility>lease</visibility>
  <visibility_during_lease>authenticated</visibility_during_lease>
  <lease_expiration_date>2030-01-01</lease_expiration_date>
  <visibility_after_lease>restricted</visibility_after_lease>
</metadata>
```

The response echoes the values back under the `h4cmeta` namespace:

```xml
<h4cmeta:visibility>lease</h4cmeta:visibility>
<h4cmeta:visibility_during_lease>authenticated</h4cmeta:visibility_during_lease>
<h4cmeta:lease_expiration_date>2030-01-01T00:00:00+00:00</h4cmeta:lease_expiration_date>
<h4cmeta:visibility_after_lease>restricted</h4cmeta:visibility_after_lease>
```

The embargo equivalents are `visibility_during_embargo`, `embargo_release_date`, `visibility_after_embargo`.

---

### 4. Get a Work

**Request:**

```bash
curl --request GET \
  --url https://dev-hyku.localhost.direct/sword/v2/works/work-123 \
  --header 'Api-key: example-key-12345'
```

**Response (`200 OK`):** an Atom `<entry>` matching the create response. File set members are listed as `<link rel="edit-media">`; child works as `<link rel="related">`.

```xml
<entry xmlns="http://www.w3.org/2005/Atom" ...>
  <id>work-123</id>
  <title>Test Work</title>
  <author><name>A Creator</name></author>
  <updated>2026-05-01T12:00:00Z</updated>
  <content src="https://dev-hyku.localhost.direct/concern/monographs/work-123" type="text/html"/>
  <link rel="edit" href="https://dev-hyku.localhost.direct/sword/v2/works/work-123"/>
  <link rel="edit-media" href="https://dev-hyku.localhost.direct/sword/v2/file_sets/file-set-abc"/>
  <link rel="related" href="https://dev-hyku.localhost.direct/sword/v2/works/child-work-123"/>
  <summary>A test work</summary>
  <!-- crosswalk metadata ... -->
</entry>
```

---

### 5. Update a Work

```bash
curl --request PUT \
  --url https://dev-hyku.localhost.direct/sword/v2/works/work-123 \
  --header 'Content-Type: application/xml' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @update.xml
```

Body is the same metadata format used on create. Only fields present in the XML are updated.

**Replacing members** — supply `<member_ids>` elements; they replace the existing list.

```xml
<metadata xmlns="http://www.w3.org/2005/Atom">
  <member_ids>new-child-work-id</member_ids>
</metadata>
```

**Visibility transitions** — changing `<visibility>` from `embargo` (or `lease`) to `open` clears the work's embargo / lease. File set members keep their per-resource visibility unless updated independently.

**Response (`200 OK`):** updated Atom entry.

**Errors:** malformed XML returns `400 Bad Request`.

---

### 6. Add a File Set to a Work

Adds a single file set to an existing work. The file payload may be a single binary or a zip with embedded `metadata/metadata.xml`.

#### Single file (binary)

```bash
curl --request POST \
  --url https://dev-hyku.localhost.direct/sword/v2/works/work-123/file_sets \
  --header 'Content-Disposition: attachment; filename=sample-file.pdf' \
  --header 'Content-Type: application/pdf' \
  --header 'Content-MD5: 0123456789abcdef0123456789abcdef' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @sample-file.pdf
```

#### Zip with embedded metadata

```bash
curl --request POST \
  --url https://dev-hyku.localhost.direct/sword/v2/works/work-123/file_sets \
  --header 'Content-Disposition: attachment; filename=fileSetTestPackage.zip' \
  --header 'Content-Type: application/zip' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @fileSetTestPackage.zip
```

**Response (`201 Created`):**

```xml
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:dc="http://purl.org/dc/elements/1.1/"
       xmlns:dcterms="http://purl.org/dc/terms/"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system">
  <id>c7426a7f-def1-481d-abf3-dcd54b5c9ef2</id>
  <title>sample-file.pdf</title>
  <content src="https://dev-hyku.localhost.direct/downloads/c7426a7f-def1-481d-abf3-dcd54b5c9ef2" type="application/pdf"/>
  <link rel="edit" href="https://dev-hyku.localhost.direct/sword/v2/file_sets/c7426a7f-def1-481d-abf3-dcd54b5c9ef2"/>
  <h4csys:internal_resource>FileSet</h4csys:internal_resource>
  <h4csys:label>sample-file.pdf</h4csys:label>
  <h4cmeta:visibility>open</h4cmeta:visibility>
</entry>
```

A file set inherits its parent work's visibility (including embargo / lease state) at creation time, even if the embedded metadata says otherwise.

---

### 7. Get a File Set

```bash
curl --request GET \
  --url https://dev-hyku.localhost.direct/sword/v2/file_sets/file-set-123 \
  --header 'Api-key: example-key-12345'
```

**Response (`200 OK`):** the Atom entry shown above. The `<content src="...">` URL points at the Hyrax download endpoint and the `type` attribute carries the original file's MIME type.

---

### 8. Update a File Set

```bash
curl --request PUT \
  --url https://dev-hyku.localhost.direct/sword/v2/file_sets/file-set-123 \
  --header 'Content-Type: application/xml' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @file_set_update.xml
```

Update body:

```xml
<metadata>
  <title>Updated FileSet Title</title>
  <creator>someone_else@example.com</creator>
  <visibility>embargo</visibility>
  <visibility_during_embargo>restricted</visibility_during_embargo>
  <visibility_after_embargo>authenticated</visibility_after_embargo>
  <embargo_release_date>2028-05-02T00:00:00+00:00</embargo_release_date>
</metadata>
```

**Response (`200 OK`):** updated Atom entry with the new fields under `h4cmeta:`. Changing `<visibility>` to `open` on an embargoed/leased file set clears the embargo / lease on that file set; the parent work's visibility is unaffected.

---

### 9. Chunked File Set Uploads

For files larger than what a single request can deliver (proxy/CDN limits, flaky networks, very large bags), willow_sword supports a resumable, chunked upload flow on the file-set endpoint. Defaults: 90 MB per chunk, 2 GB per total upload (see [Configuration](#configuration) to tune).

The flow has three stages:

1. **Stage** — `POST /sword/v2/works/:work_id/file_sets` with `In-Progress: true` and metadata only. The server allocates a staging ID and returns `201 Created` with a staging status entry.
2. **Upload** — `PUT /sword/v2/file_sets/:staging_id` once per chunk with a `Content-Range` header. Use `In-Progress: true` for intermediate chunks, `In-Progress: false` on the final chunk.
3. **Finalize** — On receipt of the last chunk with `In-Progress: false`, the server assembles the payload, verifies the optional `Content-MD5`, attaches the file set to the work, and returns `201 Created` with the file set's Atom entry.

Until finalize, `:staging_id` is **not** a Hyrax file set ID — it's only valid against the chunked-upload endpoints. After finalize, the response carries the real file set ID under `<atom:id>`.

#### Step 1 — Stage the upload

```bash
curl --request POST \
  --url https://dev-hyku.localhost.direct/sword/v2/works/work-123/file_sets \
  --header 'Api-key: example-key-12345' \
  --header 'Content-Type: application/xml' \
  --header 'Content-Disposition: attachment; filename=large-bag.zip' \
  --header 'Content-MD5: 9e107d9d372bb6826bd81d3542a419d6' \
  --header 'In-Progress: true' \
  --data '<metadata><title>Large Bag</title></metadata>'
```

`Content-MD5` is optional. When supplied, it's checked against the assembled payload on finalize; a mismatch aborts the deposit with `412 ErrorChecksumMismatch`.

**Response (`201 Created`):**

```xml
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:sword="http://purl.org/net/sword/"
       xmlns:ws="https://github.com/notch8/willow_sword/ns#">
  <id>3c5b2f9d-8e21-4a7c-9b88-f0e1aaaa1111</id>
  <title>large-bag.zip</title>
  <summary>Staged deposit (awaiting_upload)</summary>
  <link rel="edit" href="https://dev-hyku.localhost.direct/sword/v2/file_sets/3c5b2f9d-8e21-4a7c-9b88-f0e1aaaa1111"/>
  <sword:treatment>Deposit awaiting upload</sword:treatment>
  <ws:bytes_received>0</ws:bytes_received>
  <ws:filename>large-bag.zip</ws:filename>
  <ws:status>awaiting_upload</ws:status>
</entry>
```

The `<atom:id>` value is the staging ID. Use it for every subsequent PUT and any GETs during the upload.

#### Step 2 — Upload chunks

Each chunk goes to the staging URL with a `Content-Range` header. The format is `bytes <start>-<end>/<total>`, zero-indexed and inclusive on both ends. Use `*` instead of `<total>` if the total size isn't known up front (streamed source).

Intermediate chunk:

```bash
curl --request PUT \
  --url https://dev-hyku.localhost.direct/sword/v2/file_sets/3c5b2f9d-8e21-4a7c-9b88-f0e1aaaa1111 \
  --header 'Api-key: example-key-12345' \
  --header 'Content-Type: application/octet-stream' \
  --header 'Content-Range: bytes 0-94371839/188743680' \
  --header 'In-Progress: true' \
  --data-binary @chunk-001.bin
```

**Response (`200 OK`):** staging status with `<ws:status>in_progress</ws:status>` and the cumulative `<ws:bytes_received>`. Chunks must arrive **in order** — `range_start` of chunk N+1 must equal `bytes_received` after chunk N. Out-of-order PUTs return `409` (see error table below).

Final chunk:

```bash
curl --request PUT \
  --url https://dev-hyku.localhost.direct/sword/v2/file_sets/3c5b2f9d-8e21-4a7c-9b88-f0e1aaaa1111 \
  --header 'Api-key: example-key-12345' \
  --header 'Content-Type: application/octet-stream' \
  --header 'Content-Range: bytes 94371840-188743679/188743680' \
  --header 'In-Progress: false' \
  --data-binary @chunk-002.bin
```

**Response (`201 Created`):** the assembled file set's Atom entry, identical in shape to a normal [Add a File Set](#6-add-a-file-set-to-a-work) response. The staging directory is removed after a successful finalize. The file set inherits the parent work's visibility (embargo / lease state included).

#### Step 3 — Check upload progress

`GET /sword/v2/file_sets/:staging_id` returns the staging status entry shown in Step 1 with updated `<ws:bytes_received>` and `<ws:status>` (`awaiting_upload`, `in_progress`, `complete`, or `checksum_failed`). After finalize, the same path resolves to the real file set and returns its Atom entry instead.

```bash
curl --request GET \
  --url https://dev-hyku.localhost.direct/sword/v2/file_sets/3c5b2f9d-8e21-4a7c-9b88-f0e1aaaa1111 \
  --header 'Api-key: example-key-12345'
```

#### Resuming an interrupted upload

If a PUT fails mid-stream, re-GET the staging entry and resume from `<ws:bytes_received>` — that value is the next byte the server expects. Re-sending an already-accepted range returns `409` (`chunk_sequence_error`).

#### Streamed uploads (unknown total size)

When the total size isn't known up front, use `*` in place of the total in every `Content-Range`. The final chunk still needs `In-Progress: false`; the server treats the cumulative bytes as the total at that point.

```
Content-Range: bytes 0-94371839/*
Content-Range: bytes 94371840-188743679/*   # final chunk + In-Progress: false
```

If a `Content-MD5` was supplied at staging, the assembled payload is still checked against it.

#### Cancelling a staging entry

There's no dedicated DELETE endpoint. Stop sending chunks and the staging directory will be reaped by `WillowSword::CleanupStaleUploadsJob` once `config.chunked_upload_expiry` (default 24 hours) elapses. Schedule the job from the host app (e.g. via `whenever` or `sidekiq-cron`).

#### Chunked-upload error table

| Condition | HTTP code | SWORD IRI |
| --- | --- | --- |
| Missing/malformed `Content-Range` | `400` | `ErrorBadRequest` |
| Chunk arrives out of order | `409` | `ErrorBadRequest` |
| Body size doesn't match `Content-Range` | `400` | `ErrorBadRequest` |
| Chunk larger than `config.max_chunk_size` | `413` | `MaxUploadSizeExceeded` |
| Total exceeds `config.max_total_upload_size` | `413` | `MaxUploadSizeExceeded` |
| `In-Progress: false` before all bytes received | `409` | `ErrorBadRequest` |
| Staging ID not found (already finalized, reaped, or wrong) | `404` | `ErrorBadRequest` |
| Final-checksum mismatch on `Content-MD5` | `412` | `ErrorChecksumMismatch` |

#### Legacy v1 chunked uploads

The same workflow is supported on the legacy nested routes for clients that haven't migrated:

- Stage: `POST /sword/collections/:collection_id/works/:work_id/file_sets` with `In-Progress: true`
- Upload chunks: `PUT /sword/collections/:collection_id/works/:work_id/file_sets/:staging_id`

Response shape on v1 is an Atom `<feed>` rather than an `<entry>` (see [V2 Legacy](https://github.com/notch8/willow_sword/wiki/V2-Legacy)). New integrations should target `/sword/v2/`.

---

## Package Formats

### SimpleZip

A zip of files plus optional `metadata.xml` at the root:

```
package.zip
├── file1.pdf
├── file2.jpg
└── metadata.xml (optional)
```

### BagIt

Standard BagIt structure:

```
bagit.zip
├── bag-info.txt
├── bagit.txt
├── manifest-md5.txt
├── data/
│   ├── file1.pdf
│   ├── file2.jpg
│   └── metadata/
│       └── metadata.xml
└── tagmanifest-md5.txt
```

Add the header `Packaging: http://purl.org/net/sword/package/BagIt`.

### Binary

Single-file upload — set `Packaging: http://purl.org/net/sword/package/Binary` (or simply omit `Packaging` and supply the file's MIME type as `Content-Type`).

## Error Responses

The v2 endpoints emit the standard SWORD `<sword:error>` payload:

```xml
<sword:error xmlns:sword="http://purl.org/net/sword/"
             xmlns:arxiv="http://arxiv.org/schemas/atom"
             xmlns="http://www.w3.org/2005/Atom"
             href="http://purl.org/net/sword/error/ErrorBadRequest">
  <author><name>Sword v2 server</name></author>
  <title>ERROR</title>
  <updated>2026-05-01T15:30:00Z</updated>
  <generator uri="https://example.org/sword-app/" version="0.1">sword@example.org</generator>
  <summary>Title is required</summary>
  <sword:treatment>processing failed</sword:treatment>
</sword:error>
```

Error type → HTTP status mapping:

| Error type | HTTP code | SWORD IRI |
| --- | --- | --- |
| `ErrorContent` | `415` | `http://purl.org/net/sword/error/ErrorContent` |
| `ErrorChecksumMismatch` | `412` | `http://purl.org/net/sword/error/ErrorChecksumMismatch` |
| `ErrorBadRequest` | `400` | `http://purl.org/net/sword/error/ErrorBadRequest` |
| `TargetOwnerUnknown` (auth missing/unknown) | `401` | `http://purl.org/net/sword/error/TargetOwnerUnknown` |
| `TargetOwnerUnknown` (no tenant access) | `403` | `http://purl.org/net/sword/error/TargetOwnerUnknown` |
| `MediationNotAllowed` | `412` | `http://purl.org/net/sword/error/MediationNotAllowed` |
| `MethodNotAllowed` | `405` | `http://purl.org/net/sword/error/MethodNotAllowed` |
| `MaxUploadSizeExceeded` | `413` | `http://purl.org/net/sword/error/MaxUploadSizeExceeded` |
| `ErrorUnprocessableEntity` | `422` | `http://purl.org/net/sword/error/ErrorUnprocessableEntity` |

## Acknowledgments

This implementation is based on the original WillowSword gem created by Cottage Labs ([CottageLabs/willow_sword](https://github.com/CottageLabs/willow_sword)). The Notch8 fork modernised the gem for compatibility with Hyrax's Valkyrie resources, replacing the previous ActiveFedora implementation, and added the v2 endpoints documented here.
