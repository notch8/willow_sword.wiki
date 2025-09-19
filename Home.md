<html><head></head><body><h1>WillowSword - Comprehensive SWORD V2 API Documentation</h1>
<p>Welcome to the Notch8 willow_sword fork wiki. This fork provides a modern SWORD V2 implementation for Hyrax/Hyku applications using Valkyrie resources.</p>
<blockquote>
<p><strong>Note</strong>: This fork only supports Valkyrized Hyrax implementations and has moved away from ActiveFedora support.</p>
</blockquote>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#installation">Installation</a></li>
<li><a href="https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#configuration">Configuration</a></li>
<li><a href="https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#authentication">Authentication</a></li>
<li><a href="https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#api-endpoints">API Endpoints</a></li>
<li><a href="https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#metadata-format">Metadata Format</a></li>
<li><a href="https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#error-handling">Error Handling</a></li>
<li><a href="https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#testing">Testing</a></li>
</ul>
<h2>Overview</h2>
<p>WillowSword is a Ruby on Rails engine that implements the SWORD V2 protocol for Hyrax/Hyku applications. It enables programmatic deposit and management of digital repository content through a standardized API.</p>
<h3>Key Features</h3>
<ul>
<li>Full SWORD V2 protocol support</li>
<li>Multiple packaging formats (SimpleZip, BagIt, Binary)</li>
<li>Work type configuration via headers</li>
<li>Admin Set and Collection management</li>
<li>Comprehensive metadata support</li>
<li>API key authentication</li>
</ul>
<h2>Installation</h2>
<h3>Add to Gemfile</h3>
<pre><code class="language-ruby">gem 'willow_sword', git: 'https://github.com/notch8/willow_sword.git'
</code></pre>
<h3>Bundle and Install</h3>
<pre><code class="language-bash">$ bundle install
$ bundle exec rails generate willow_sword:install
</code></pre>
<p>This will:</p>
<ul>
<li>Mount the engine routes at <code>/sword</code> and <code>/sword/v2</code></li>
<li>Add API key migration for users</li>
<li>Create configuration initializer</li>
</ul>
<h3>Database Migration</h3>
<p>Run the generated migration to add API key support:</p>
<pre><code class="language-bash">$ bundle exec rails db:migrate
</code></pre>
<h2>Configuration</h2>
<p>Configure WillowSword in <code>config/initializers/willow_sword.rb</code>:</p>
<pre><code class="language-ruby">WillowSword.setup do |config|
  # Service document title
  config.title = 'Hyrax Sword V2 server'
  
  # Default collection for deposits
  config.default_collection = {
    id: 'default', 
    title: ['Default collection']
  }
  
  # Supported model types
  config.collection_models = ['Collection']
  config.work_models = ['Work']
  config.file_set_models = ['FileSet']
  
  # Security settings
  config.allow_only_permitted_attributes = true
  config.authorize_request = true
  
  # XML crosswalk mappings
  config.xml_mapping_create = 'DC'
  config.xml_mapping_read = 'DC'
  
  # Default work type when none specified
  config.default_work_model = 'GenericWork'
end
</code></pre>
<h2>Authentication</h2>
<h3>API Key Generation</h3>
<p>Generate API keys via Rails console:</p>
<pre><code class="language-ruby">require 'securerandom'
user = User.find_by_email('user@example.com')
user.api_key = SecureRandom.uuid
user.save!
puts "API Key: #{user.api_key}"
</code></pre>
<h3>Using Authentication</h3>
<p>Include the API key in request headers:</p>
<pre><code class="language-bash">curl --header 'Api-key: your-api-key-here' \
     https://your-instance.edu/sword/v2/service_document
</code></pre>
<h2>API Endpoints</h2>
<h3>Base URLs</h3>
<ul>
<li>Legacy: <code>https://your-instance.edu/sword/</code></li>
<li>V2: <code>https://your-instance.edu/sword/v2/</code></li>
</ul>
<h3>Service Discovery</h3>
<h4>Get Service Document</h4>
<p><strong>Endpoint</strong>: <code>GET /sword/v2/service_document</code></p>
<p>Returns available collections and accepted package formats.</p>
<pre><code class="language-bash">curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/service_document \
  --header 'Api-key: example-key-12345'
</code></pre>
<p><strong>Response</strong>: XML document listing collections with their capabilities</p>
<h3>Collection Operations</h3>
<h4>List Collection Contents</h4>
<p><strong>Endpoint</strong>: <code>GET /sword/v2/collections/{collection_id}</code></p>
<pre><code class="language-bash">curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/collections/collection-123 \
  --header 'Api-key: example-key-12345'
</code></pre>
<h3>Work Operations</h3>
<h4>Create Work (Metadata Only)</h4>
<p><strong>Endpoint</strong>: <code>POST /sword/v2/collections/{admin_set_id}/works</code></p>
<p><strong>Headers</strong>:</p>
<ul>
<li><code>Hyrax-Work-Model</code>: Specify work type (e.g., <code>Etd</code>, <code>GenericWork</code>)</li>
<li><code>On-Behalf-Of</code>: Deposit on behalf of another user</li>
<li><code>In-Progress</code>: <code>true</code>/<code>false</code> - whether work is complete</li>
</ul>
<p><strong>Binary Method</strong>:</p>
<pre><code class="language-bash">curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=metadata.xml' \
  --header 'Content-Type: application/xml' \
  --header 'Packaging: application/atom+xml;type=entry' \
  --header 'Hyrax-Work-Model: Etd' \
  --header 'Api-key: example-key-12345' \
  --data-binary @metadata.xml
</code></pre>
<p><strong>Form Data Method</strong>:</p>
<pre><code class="language-bash">curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Hyrax-Work-Model: Etd' \
  --header 'Api-key: example-key-12345' \
  -F metadata=@metadata.xml
</code></pre>
<h4>Create Work with Files</h4>
<p><strong>SimpleZip Package</strong>:</p>
<pre><code class="language-bash">curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=package.zip' \
  --header 'Content-Type: application/zip' \
  --header 'Packaging: http://purl.org/net/sword/package/SimpleZip' \
  --header 'Api-key: example-key-12345' \
  --data-binary @package.zip
</code></pre>
<p><strong>BagIt Package</strong>:</p>
<pre><code class="language-bash">curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=bagit.zip' \
  --header 'Content-Type: application/zip' \
  --header 'Packaging: http://purl.org/net/sword/package/BagIt' \
  --header 'Content-MD5: calculated-md5-hash' \
  --header 'Api-key: example-key-12345' \
  --data-binary @bagit.zip
</code></pre>
<p><strong>Separate Metadata and Payload</strong>:</p>
<pre><code class="language-bash">curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Api-key: example-key-12345' \
  -F metadata=@metadata.xml \
  -F payload=@files.zip
</code></pre>
<h4>Retrieve Work</h4>
<p><strong>Endpoint</strong>: <code>GET /sword/v2/works/{work_id}</code></p>
<pre><code class="language-bash">curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/works/work-123 \
  --header 'Api-key: example-key-12345'
</code></pre>
<h4>Update Work Metadata</h4>
<p><strong>Endpoint</strong>: <code>PUT /sword/v2/works/{work_id}</code></p>
<pre><code class="language-bash">curl --request PUT \
  --url https://demo.hykucommons.org/sword/v2/works/work-123 \
  --header 'Content-Type: application/xml' \
  --header 'Packaging: application/atom+xml;type=entry' \
  --header 'Api-key: example-key-12345' \
  --data-binary @updated_metadata.xml
</code></pre>
<h3>FileSet Operations</h3>
<h4>Add File to Work</h4>
<p><strong>Endpoint</strong>: <code>POST /sword/v2/works/{work_id}/file_sets</code></p>
<pre><code class="language-bash">curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/works/work-123/file_sets \
  --header 'Content-Disposition: attachment; filename=document.pdf' \
  --header 'Content-Type: application/pdf' \
  --header 'Content-MD5: calculated-md5-hash' \
  --header 'Packaging: http://purl.org/net/sword/package/Binary' \
  --header 'Api-key: example-key-12345' \
  --data-binary @document.pdf
</code></pre>
<h4>Retrieve FileSet</h4>
<p><strong>Endpoint</strong>: <code>GET /sword/v2/file_sets/{file_set_id}</code></p>
<pre><code class="language-bash">curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/file_sets/file-set-123 \
  --header 'Api-key: example-key-12345'
</code></pre>
<h4>Update FileSet Metadata</h4>
<p><strong>Endpoint</strong>: <code>PUT /sword/v2/file_sets/{file_set_id}</code></p>
<pre><code class="language-bash">curl --request PUT \
  --url https://demo.hykucommons.org/sword/v2/file_sets/file-set-123 \
  --header 'Content-Type: application/xml' \
  --header 'Api-key: example-key-12345' \
  --data-binary @file_metadata.xml
</code></pre>
<h2>Metadata Format</h2>
<h3>Namespaces</h3>

Prefix | URI | Description
-- | -- | --
dc | http://purl.org/dc/elements/1.1/ | Dublin Core elements
dcterms | http://purl.org/dc/terms/ | Dublin Core Terms
h4cmeta | https://hykucommons.org/schema/metadata | Hyku-specific metadata
h4csys | https://hykucommons.org/schema/system | System metadata


<h3>Common Error Scenarios</h3>
<p><strong>Invalid API Key</strong>:</p>
<pre><code>HTTP/1.1 403 Forbidden
</code></pre>
<p><strong>Missing Required Metadata</strong>:</p>
<pre><code class="language-xml">&lt;error&gt;
  &lt;title&gt;Bad Request&lt;/title&gt;
  &lt;summary&gt;Title is required&lt;/summary&gt;
&lt;/error&gt;
</code></pre>
<p><strong>Invalid Work Type</strong>:</p>
<pre><code class="language-xml">&lt;error&gt;
  &lt;title&gt;Bad Request&lt;/title&gt;
  &lt;summary&gt;Unknown work model: InvalidType&lt;/summary&gt;
&lt;/error&gt;
</code></pre>
<h2>Testing</h2>
<h3>Test Suite</h3>
<p>Run the test suite:</p>
<pre><code class="language-bash"># Unit tests
bundle exec rspec

# Request specs with Docker
docker compose up -d
bundle exec rspec spec/request/
</code></pre>
<h3>Test Files</h3>
<p>Download test files for implementation validation:
<a href="https://github.com/scientist-softserv/palni-palci/files/15228815/swordv2_test_files.zip">swordv2_test_files.zip</a></p>
<h3>Manual Testing</h3>
<p><strong>Test Service Document</strong>:</p>
<pre><code class="language-bash">curl -i --header 'Api-key: test-key' \
     https://localhost:3000/sword/v2/service_document
</code></pre>
<p><strong>Test Simple Deposit</strong>:</p>
<pre><code class="language-bash">curl -i --request POST \
     --header 'Api-key: test-key' \
     --header 'Content-Type: application/xml' \
     -F metadata=@test_metadata.xml \
     https://localhost:3000/sword/v2/collections/default/works
</code></pre>
<h2>Troubleshooting</h2>
<h3>Platform Errors</h3>
<p>If encountering platform errors with Docker:</p>
<pre><code class="language-yaml">services:
  web:
    platform: linux/amd64
</code></pre>
<h3>Debugging API Calls</h3>
<p>Enable verbose output:</p>
<pre><code class="language-bash">curl -v --header 'Api-key: test-key' ...
</code></pre>
<h3>Rails Console Access</h3>
<p>Inspect works and collections:</p>
<pre><code class="language-ruby"># Find work
work = Hyrax.query_service.find_by(id: 'work-123')

# Check admin set
admin_set = Hyrax.query_service.find_by(id: work.admin_set_id)

# List file sets
file_sets = work.member_ids.map { |id| Hyrax.query_service.find_by(id: id) }
</code></pre>
<h2>Migration from ActiveFedora</h2>
<p>This fork requires Valkyrie resources. Key changes:</p>
<ol>
<li><strong>Resource Classes</strong>: Use <code>MonographResource</code> instead of <code>Monograph</code></li>
<li><strong>Queries</strong>: Use <code>Hyrax.query_service</code> instead of ActiveFedora queries</li>
<li><strong>Persistence</strong>: Use <code>Hyrax.persister</code> for saving</li>
<li><strong>Indexing</strong>: Use <code>Hyrax.index_adapter</code> for Solr updates</li>
</ol>
<h2>Support</h2>
<ul>
<li><strong>GitHub Issues</strong>: https://github.com/notch8/willow_sword/issues</li>
<li><strong>Original Documentation</strong>: https://github.com/CottageLabs/willow_sword/wiki</li>
</ul>
<h2>License</h2>
<p>This gem is available as open source under the terms of the <a href="http://opensource.org/licenses/MIT">MIT License</a>.</p>
<h2>Acknowledgments</h2>
<p>Based on the original WillowSword gem by Cottage Labs. This fork modernizes the gem for Valkyrie-based Hyrax implementations.</p></body></html># WillowSword - Comprehensive SWORD V2 API Documentation

Welcome to the Notch8 willow_sword fork wiki. This fork provides a modern SWORD V2 implementation for Hyrax/Hyku applications using Valkyrie resources.

> **Note**: This fork only supports Valkyrized Hyrax implementations and has moved away from ActiveFedora support.

## Table of Contents
- [[Overview](https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#overview)](#overview)
- [[Installation](https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#installation)](#installation)
- [[Configuration](https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#configuration)](#configuration)
- [[Authentication](https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#authentication)](#authentication)
- [[API Endpoints](https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#api-endpoints)](#api-endpoints)
- [[Metadata Format](https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#metadata-format)](#metadata-format)
- [[Error Handling](https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#error-handling)](#error-handling)
- [[Testing](https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#testing)](#testing)

## Overview

WillowSword is a Ruby on Rails engine that implements the SWORD V2 protocol for Hyrax/Hyku applications. It enables programmatic deposit and management of digital repository content through a standardized API.

### Key Features
- Full SWORD V2 protocol support
- Multiple packaging formats (SimpleZip, BagIt, Binary)
- Work type configuration via headers
- Admin Set and Collection management
- Comprehensive metadata support
- API key authentication

## Installation

### Add to Gemfile

```ruby
gem 'willow_sword', git: 'https://github.com/notch8/willow_sword.git'
```

### Bundle and Install

```bash
$ bundle install
$ bundle exec rails generate willow_sword:install
```

This will:
- Mount the engine routes at `/sword` and `/sword/v2`
- Add API key migration for users
- Create configuration initializer

### Database Migration

Run the generated migration to add API key support:

```bash
$ bundle exec rails db:migrate
```

## Configuration

Configure WillowSword in `config/initializers/willow_sword.rb`:

```ruby
WillowSword.setup do |config|
  # Service document title
  config.title = 'Hyrax Sword V2 server'
  
  # Default collection for deposits
  config.default_collection = {
    id: 'default', 
    title: ['Default collection']
  }
  
  # Supported model types
  config.collection_models = ['Collection']
  config.work_models = ['Work']
  config.file_set_models = ['FileSet']
  
  # Security settings
  config.allow_only_permitted_attributes = true
  config.authorize_request = true
  
  # XML crosswalk mappings
  config.xml_mapping_create = 'DC'
  config.xml_mapping_read = 'DC'
  
  # Default work type when none specified
  config.default_work_model = 'GenericWork'
end
```

## Authentication

### API Key Generation

Generate API keys via Rails console:

```ruby
require 'securerandom'
user = User.find_by_email('user@example.com')
user.api_key = SecureRandom.uuid
user.save!
puts "API Key: #{user.api_key}"
```

### Using Authentication

Include the API key in request headers:

```bash
curl --header 'Api-key: your-api-key-here' \
     https://your-instance.edu/sword/v2/service_document
```

## API Endpoints

### Base URLs

- Legacy: `https://your-instance.edu/sword/`
- V2: `https://your-instance.edu/sword/v2/`

### Service Discovery

#### Get Service Document
**Endpoint**: `GET /sword/v2/service_document`

Returns available collections and accepted package formats.

```bash
curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/service_document \
  --header 'Api-key: example-key-12345'
```

**Response**: XML document listing collections with their capabilities

### Collection Operations

#### List Collection Contents
**Endpoint**: `GET /sword/v2/collections/{collection_id}`

```bash
curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/collections/collection-123 \
  --header 'Api-key: example-key-12345'
```

### Work Operations

#### Create Work (Metadata Only)

**Endpoint**: `POST /sword/v2/collections/{admin_set_id}/works`

**Headers**:
- `Hyrax-Work-Model`: Specify work type (e.g., `Etd`, `GenericWork`)
- `On-Behalf-Of`: Deposit on behalf of another user
- `In-Progress`: `true`/`false` - whether work is complete

**Binary Method**:
```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=metadata.xml' \
  --header 'Content-Type: application/xml' \
  --header 'Packaging: application/atom+xml;type=entry' \
  --header 'Hyrax-Work-Model: Etd' \
  --header 'Api-key: example-key-12345' \
  --data-binary @metadata.xml
```

**Form Data Method**:
```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Hyrax-Work-Model: Etd' \
  --header 'Api-key: example-key-12345' \
  -F metadata=@metadata.xml
```

#### Create Work with Files

**SimpleZip Package**:
```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=package.zip' \
  --header 'Content-Type: application/zip' \
  --header 'Packaging: http://purl.org/net/sword/package/SimpleZip' \
  --header 'Api-key: example-key-12345' \
  --data-binary @package.zip
```

**BagIt Package**:
```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=bagit.zip' \
  --header 'Content-Type: application/zip' \
  --header 'Packaging: http://purl.org/net/sword/package/BagIt' \
  --header 'Content-MD5: calculated-md5-hash' \
  --header 'Api-key: example-key-12345' \
  --data-binary @bagit.zip
```

**Separate Metadata and Payload**:
```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Api-key: example-key-12345' \
  -F metadata=@metadata.xml \
  -F payload=@files.zip
```

#### Retrieve Work
**Endpoint**: `GET /sword/v2/works/{work_id}`

```bash
curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/works/work-123 \
  --header 'Api-key: example-key-12345'
```

#### Update Work Metadata
**Endpoint**: `PUT /sword/v2/works/{work_id}`

```bash
curl --request PUT \
  --url https://demo.hykucommons.org/sword/v2/works/work-123 \
  --header 'Content-Type: application/xml' \
  --header 'Packaging: application/atom+xml;type=entry' \
  --header 'Api-key: example-key-12345' \
  --data-binary @updated_metadata.xml
```

### FileSet Operations

#### Add File to Work
**Endpoint**: `POST /sword/v2/works/{work_id}/file_sets`

```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/works/work-123/file_sets \
  --header 'Content-Disposition: attachment; filename=document.pdf' \
  --header 'Content-Type: application/pdf' \
  --header 'Content-MD5: calculated-md5-hash' \
  --header 'Packaging: http://purl.org/net/sword/package/Binary' \
  --header 'Api-key: example-key-12345' \
  --data-binary @document.pdf
```

#### Retrieve FileSet
**Endpoint**: `GET /sword/v2/file_sets/{file_set_id}`

```bash
curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/file_sets/file-set-123 \
  --header 'Api-key: example-key-12345'
```

#### Update FileSet Metadata
**Endpoint**: `PUT /sword/v2/file_sets/{file_set_id}`

```bash
curl --request PUT \
  --url https://demo.hykucommons.org/sword/v2/file_sets/file-set-123 \
  --header 'Content-Type: application/xml' \
  --header 'Api-key: example-key-12345' \
  --data-binary @file_metadata.xml
```

## Metadata Format

### Namespaces

| Prefix | URI | Description |
|--------|-----|-------------|
| dc | http://purl.org/dc/elements/1.1/ | Dublin Core elements |
| dcterms | http://purl.org/dc/terms/ | Dublin Core Terms |
| h4cmeta | https://hykucommons.org/schema/metadata | Hyku-specific metadata |
| h4csys | https://hykucommons.org/schema/system | System metadata |

### Example Metadata XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <!-- Basic descriptive metadata -->
  <title>Research Data Repository Implementation</title>
  <creator>Smith, Jane</creator>
  <creator>Doe, John</creator>
  <subject>Digital Preservation</subject>
  <subject>Repository Systems</subject>
  <description>A comprehensive study on implementing institutional repositories</description>
  <publisher>University Library</publisher>
  <contributor>Research Team</contributor>
  <created>2025-09-15</created>
  <source>https://repository.example.edu/</source>
  <language>English</language>
  
  <!-- Rights and licensing -->
  <rights_statement>http://rightsstatements.org/vocab/InC/1.0/</rights_statement>
  <license>https://creativecommons.org/licenses/by-nc/4.0/</license>
  
  <!-- Classification -->
  <resource_type>Article</resource_type>
  <keyword>Digital Libraries</keyword>
  <keyword>Metadata Standards</keyword>
  
  <!-- Access control - Embargo -->
  <visibility>embargo</visibility>
  <visibility_during_embargo>restricted</visibility_during_embargo>
  <embargo_release_date>2026-12-31T00:00:00+00:00</embargo_release_date>
  <visibility_after_embargo>open</visibility_after_embargo>
  
  <!-- Access control - Lease -->
  <visibility>lease</visibility>
  <visibility_during_lease>open</visibility_during_lease>
  <lease_expiration_date>2026-06-30T00:00:00+00:00</lease_expiration_date>
  <visibility_after_lease>authenticated</visibility_after_lease>
  
  <!-- Administrative metadata -->
  <admin_set_id>admin-set-123</admin_set_id>
  <collection_id>collection-456</collection_id>
  
  <!-- Work type (alternative to header) -->
  <internal_resource>Monograph</internal_resource>
</metadata>
```

### Work Types

Specify work types either via header or metadata:

**Via Header**:
```bash
--header 'Hyrax-Work-Model: Etd'
```

**Via Metadata**:
```xml
<internal_resource>EtdResource</internal_resource>
```

Common work types:
- `GenericWork` / `GenericWorkResource` (default)
- `Etd` / `EtdResource`
- `Monograph` / `MonographResource`
- `Image` / `ImageResource`

### Admin Sets vs Collections

| Type | Purpose | How to Specify |
|------|---------|----------------|
| AdminSet | Policy and workflow control | Use in URL path or `<admin_set_id>` |
| Collection | User organization of works | Use `<collection_id>` in metadata |

**Using Default Admin Set**:
```bash
--url https://demo.hykucommons.org/sword/v2/collections/default/works
```

**Using Specific Admin Set**:
```bash
--url https://demo.hykucommons.org/sword/v2/collections/e01455cb-9877-4c28-aa1c/012caa000642/works
```

## Package Formats

### SimpleZip
Basic ZIP file containing files and optional metadata.xml

**Structure**:
```
package.zip
├── file1.pdf
├── file2.jpg
└── metadata.xml (optional)
```

### BagIt
Standardized format for digital preservation.

**Structure**:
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

### Binary
Single file upload without packaging.

```bash
--header 'Packaging: http://purl.org/net/sword/package/Binary'
```

## Response Format

### Successful Work Creation

```xml
<?xml version="1.0"?>
<entry xmlns="http://www.w3.org/2005/Atom" 
       xmlns:dc="http://purl.org/dc/elements/1.1/"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system">
  <id>ddb7aef4-ef23-4cdb-a777-78d3f35126d9</id>
  <title>Research Data Repository Implementation</title>
  <updated>2025-09-19T10:30:45Z</updated>
  <author>
    <name>Smith, Jane</name>
  </author>
  <summary>A comprehensive study on implementing institutional repositories</summary>
  <content type="text/html" 
           src="https://demo.hykucommons.org/concern/monographs/ddb7aef4-ef23-4cdb-a777-78d3f35126d9"/>
  <link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/works/ddb7aef4-ef23-4cdb-a777-78d3f35126d9"/>
  <link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/c7426a7f-def1-481d-abf3-dcd54b5c9ef2"/>
  
  <!-- System metadata -->
  <h4csys:internal_resource>Monograph</h4csys:internal_resource>
  <h4csys:created_at>2025-09-19 10:30:45 UTC</h4csys:created_at>
  <h4csys:depositor>admin@example.com</h4csys:depositor>
  
  <!-- Work metadata -->
  <dc:creator>Smith, Jane</dc:creator>
  <dc:subject>Digital Preservation</dc:subject>
  <dcterms:abstract>A comprehensive study on implementing institutional repositories</dcterms:abstract>
  <h4cmeta:admin_set_id>e01455cb-9877-4c28-aa1c-012caa000642</h4cmeta:admin_set_id>
</entry>
```

## Error Handling

### Error Response Format

```xml
<?xml version="1.0"?>
<error xmlns="http://purl.org/net/sword/error/">
  <title>Bad Request</title>
  <summary>Invalid metadata format</summary>
  <sword:treatment>processing failed</sword:treatment>
  <generator uri="https://demo.hykucommons.org/" version="2.0"/>
</error>
```

### Error Types

| Error | IRI | HTTP Code | Description |
|-------|-----|-----------|-------------|
| ErrorContent | http://purl.org/net/sword/error/ErrorContent | 415 | Unsupported media type |
| ErrorChecksumMismatch | http://purl.org/net/sword/error/ErrorChecksumMismatch | 412 | MD5 checksum mismatch |
| ErrorBadRequest | http://purl.org/net/sword/error/ErrorBadRequest | 400 | Malformed request |
| TargetOwnerUnknown | http://purl.org/net/sword/error/TargetOwnerUnknown | 403 | Unknown On-Behalf-Of user |
| MediationNotAllowed | http://purl.org/net/sword/error/MediationNotAllowed | 412 | Mediation not permitted |
| MethodNotAllowed | http://purl.org/net/sword/error/MethodNotAllowed | 405 | HTTP method not supported |
| MaxUploadSizeExceeded | http://purl.org/net/sword/error/MaxUploadSizeExceeded | 413 | File too large |
| ErrorUnprocessableEntity | http://purl.org/net/sword/error/ErrorUnprocessableEntity | 422 | Cannot process entity |

### Common Error Scenarios

**Invalid API Key**:
```
HTTP/1.1 403 Forbidden
```

**Missing Required Metadata**:
```xml
<error>
  <title>Bad Request</title>
  <summary>Title is required</summary>
</error>
```

**Invalid Work Type**:
```xml
<error>
  <title>Bad Request</title>
  <summary>Unknown work model: InvalidType</summary>
</error>
```

## Testing

### Test Suite

Run the test suite:

```bash
# Unit tests
bundle exec rspec

# Request specs with Docker
docker compose up -d
bundle exec rspec spec/request/
```

### Test Files

Download test files for implementation validation:
[[swordv2_test_files.zip](https://github.com/scientist-softserv/palni-palci/files/15228815/swordv2_test_files.zip)](https://github.com/scientist-softserv/palni-palci/files/15228815/swordv2_test_files.zip)

### Manual Testing

**Test Service Document**:
```bash
curl -i --header 'Api-key: test-key' \
     https://localhost:3000/sword/v2/service_document
```

**Test Simple Deposit**:
```bash
curl -i --request POST \
     --header 'Api-key: test-key' \
     --header 'Content-Type: application/xml' \
     -F metadata=@test_metadata.xml \
     https://localhost:3000/sword/v2/collections/default/works
```

## Troubleshooting

### Platform Errors
If encountering platform errors with Docker:

```yaml
services:
  web:
    platform: linux/amd64
```

### Debugging API Calls
Enable verbose output:

```bash
curl -v --header 'Api-key: test-key' ...
```

### Rails Console Access
Inspect works and collections:

```ruby
# Find work
work = Hyrax.query_service.find_by(id: 'work-123')

# Check admin set
admin_set = Hyrax.query_service.find_by(id: work.admin_set_id)

# List file sets
file_sets = work.member_ids.map { |id| Hyrax.query_service.find_by(id: id) }
```

## Migration from ActiveFedora

This fork requires Valkyrie resources. Key changes:

1. **Resource Classes**: Use `MonographResource` instead of `Monograph`
2. **Queries**: Use `Hyrax.query_service` instead of ActiveFedora queries
3. **Persistence**: Use `Hyrax.persister` for saving
4. **Indexing**: Use `Hyrax.index_adapter` for Solr updates

## Support

- **GitHub Issues**: https://github.com/notch8/willow_sword/issues
- **Original Documentation**: https://github.com/CottageLabs/willow_sword/wiki

## License

This gem is available as open source under the terms of the [[MIT License](http://opensource.org/licenses/MIT)](http://opensource.org/licenses/MIT).

## Acknowledgments

Based on the original WillowSword gem by Cottage Labs. This fork modernizes the gem for Valkyrie-based Hyrax implementations.