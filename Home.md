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
<li><a href="https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#package-formats">Package Formats</a></li>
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
<hr>
<h3>Service Discovery</h3>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;GET /sword/v2/service_document&lt;/b&gt; - Retrieve service capabilities and available collections&lt;/summary&gt;
<h4>Request</h4>
<pre><code class="language-bash">curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/service_document \
  --header 'Api-key: example-key-12345'
</code></pre>
<h4>Response</h4>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;service xmlns="http://www.w3.org/2007/app"
         xmlns:atom="http://www.w3.org/2005/Atom"
         xmlns:sword="http://purl.org/net/sword/terms/"
         xmlns:dcterms="http://purl.org/dc/terms/"
         xmlns:h4csys="https://hykucommons.org/schema/system"&gt;
  &lt;sword:version&gt;2.0&lt;/sword:version&gt;
  &lt;sword:maxUploadSize&gt;2147483647&lt;/sword:maxUploadSize&gt;
  &lt;workspace collections="3"&gt;
    &lt;atom:title&gt;Hyrax Sword V2 server&lt;/atom:title&gt;
    
    &lt;!-- Admin Set --&gt;
    &lt;collection href="https://demo.hykucommons.org/sword/v2/collections/admin-set-default"&gt;
      &lt;atom:title&gt;Default Admin Set&lt;/atom:title&gt;
      &lt;h4csys:type&gt;AdminSet&lt;/h4csys:type&gt;
      &lt;accept&gt;*/*&lt;/accept&gt;
      &lt;accept alternate="multipart-related"&gt;*/*&lt;/accept&gt;
      &lt;sword:collectionPolicy&gt;TODO: Collection Policy&lt;/sword:collectionPolicy&gt;
      &lt;dcterms:abstract&gt;System default administrative set&lt;/dcterms:abstract&gt;
      &lt;sword:mediation&gt;true&lt;/sword:mediation&gt;
      &lt;sword:treatment&gt;TODO: Treatment description&lt;/sword:treatment&gt;
      &lt;sword:acceptPackaging&gt;http://purl.org/net/sword/package/SimpleZip&lt;/sword:acceptPackaging&gt;
      &lt;sword:acceptPackaging&gt;http://purl.org/net/sword/package/BagIt&lt;/sword:acceptPackaging&gt;
      &lt;sword:acceptPackaging&gt;http://purl.org/net/sword/package/Binary&lt;/sword:acceptPackaging&gt;
    &lt;/collection&gt;
    
    &lt;!-- User Collection --&gt;
    &lt;collection href="https://demo.hykucommons.org/sword/v2/collections/collection-123"&gt;
      &lt;atom:title&gt;Research Data Collection&lt;/atom:title&gt;
      &lt;h4csys:type&gt;Collection&lt;/h4csys:type&gt;
      &lt;accept&gt;*/*&lt;/accept&gt;
      &lt;accept alternate="multipart-related"&gt;*/*&lt;/accept&gt;
      &lt;sword:collectionPolicy&gt;TODO: Collection Policy&lt;/sword:collectionPolicy&gt;
      &lt;dcterms:abstract&gt;Collection for research datasets&lt;/dcterms:abstract&gt;
      &lt;sword:mediation&gt;true&lt;/sword:mediation&gt;
      &lt;sword:treatment&gt;TODO: Treatment description&lt;/sword:treatment&gt;
      &lt;sword:acceptPackaging&gt;http://purl.org/net/sword/package/SimpleZip&lt;/sword:acceptPackaging&gt;
      &lt;sword:acceptPackaging&gt;http://purl.org/net/sword/package/BagIt&lt;/sword:acceptPackaging&gt;
      &lt;sword:acceptPackaging&gt;http://purl.org/net/sword/package/Binary&lt;/sword:acceptPackaging&gt;
    &lt;/collection&gt;
  &lt;/workspace&gt;
&lt;/service&gt;
</code></pre>
<h4>Response Headers</h4>
<pre><code>HTTP/1.1 200 OK
Content-Type: application/xml; charset=utf-8
</code></pre>
&lt;/details&gt;
<hr>
<h3>Collection Operations</h3>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;GET /sword/v2/collections/{collection_id}&lt;/b&gt; - List works in a collection&lt;/summary&gt;
<h4>Request</h4>
<pre><code class="language-bash">curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/collections/collection-123 \
  --header 'Api-key: example-key-12345'
</code></pre>
<h4>Response</h4>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;feed xmlns="http://www.w3.org/2005/Atom"
      xmlns:h4csys="https://hykucommons.org/schema/system"&gt;
  &lt;id&gt;collection-123&lt;/id&gt;
  &lt;title&gt;Research Data Collection&lt;/title&gt;
  &lt;updated&gt;2025-09-19T14:30:00Z&lt;/updated&gt;
  &lt;h4csys:type&gt;Collection&lt;/h4csys:type&gt;
  
  &lt;!-- Collection edit link --&gt;
  &lt;link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/collections/collection-123"/&gt;
  
  &lt;!-- Work entry 1 --&gt;
  &lt;entry&gt;
    &lt;id&gt;work-456&lt;/id&gt;
    &lt;title&gt;Dataset: Climate Analysis 2024&lt;/title&gt;
    &lt;updated&gt;2025-09-18T10:00:00Z&lt;/updated&gt;
    &lt;author&gt;
      &lt;name&gt;Johnson, Sarah&lt;/name&gt;
    &lt;/author&gt;
    &lt;summary&gt;Annual climate data analysis for North America&lt;/summary&gt;
    &lt;content type="text/html" 
             src="https://demo.hykucommons.org/concern/monographs/work-456"/&gt;
    &lt;link rel="edit" 
          href="https://demo.hykucommons.org/sword/v2/works/work-456"/&gt;
    &lt;link rel="edit-media" 
          href="https://demo.hykucommons.org/sword/v2/file_sets/fs-789"/&gt;
  &lt;/entry&gt;
  
  &lt;!-- Work entry 2 --&gt;
  &lt;entry&gt;
    &lt;id&gt;work-457&lt;/id&gt;
    &lt;title&gt;Research Paper: Digital Libraries&lt;/title&gt;
    &lt;updated&gt;2025-09-17T15:30:00Z&lt;/updated&gt;
    &lt;author&gt;
      &lt;name&gt;Smith, Michael&lt;/name&gt;
    &lt;/author&gt;
    &lt;summary&gt;Study on modern digital library implementations&lt;/summary&gt;
    &lt;content type="text/html" 
             src="https://demo.hykucommons.org/concern/monographs/work-457"/&gt;
    &lt;link rel="edit" 
          href="https://demo.hykucommons.org/sword/v2/works/work-457"/&gt;
    &lt;link rel="edit-media" 
          href="https://demo.hykucommons.org/sword/v2/file_sets/fs-790"/&gt;
  &lt;/entry&gt;
&lt;/feed&gt;
</code></pre>
&lt;/details&gt;
<hr>
<h3>Work Operations</h3>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;POST /sword/v2/collections/{admin_set_id}/works&lt;/b&gt; - Create new work (metadata only)&lt;/summary&gt;
<h4>Request - Binary Method</h4>
<pre><code class="language-bash">curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=metadata.xml' \
  --header 'Content-Type: application/xml' \
  --header 'Packaging: application/atom+xml;type=entry' \
  --header 'Hyrax-Work-Model: Etd' \
  --header 'On-Behalf-Of: faculty@university.edu' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @metadata.xml
</code></pre>
<h4>Request Body (metadata.xml)</h4>
<pre><code class="language-xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;metadata&gt;
  &lt;title&gt;Quantum Computing Applications in Cryptography&lt;/title&gt;
  &lt;creator&gt;Anderson, Patricia&lt;/creator&gt;
  &lt;creator&gt;Chen, Wei&lt;/creator&gt;
  &lt;subject&gt;Quantum Computing&lt;/subject&gt;
  &lt;subject&gt;Cryptography&lt;/subject&gt;
  &lt;description&gt;This dissertation explores the implications of quantum computing on modern cryptographic systems&lt;/description&gt;
  &lt;publisher&gt;University Graduate School&lt;/publisher&gt;
  &lt;contributor&gt;Dr. Thompson, Advisory Committee&lt;/contributor&gt;
  &lt;created&gt;2025-09-15&lt;/created&gt;
  &lt;language&gt;English&lt;/language&gt;
  &lt;rights_statement&gt;http://rightsstatements.org/vocab/InC/1.0/&lt;/rights_statement&gt;
  &lt;resource_type&gt;Dissertation&lt;/resource_type&gt;
  &lt;keyword&gt;Post-quantum cryptography&lt;/keyword&gt;
  &lt;keyword&gt;Shor's algorithm&lt;/keyword&gt;
  &lt;visibility&gt;open&lt;/visibility&gt;
  &lt;admin_set_id&gt;admin-set-123&lt;/admin_set_id&gt;
&lt;/metadata&gt;
</code></pre>
<h4>Response</h4>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:dc="http://purl.org/dc/elements/1.1/"
       xmlns:dcterms="http://purl.org/dc/terms/"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system"&gt;
  &lt;id&gt;ddb7aef4-ef23-4cdb-a777-78d3f35126d9&lt;/id&gt;
  &lt;title&gt;Quantum Computing Applications in Cryptography&lt;/title&gt;
  &lt;updated&gt;2025-09-19T10:30:45Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name&gt;Anderson, Patricia&lt;/name&gt;
  &lt;/author&gt;
  &lt;author&gt;
    &lt;name&gt;Chen, Wei&lt;/name&gt;
  &lt;/author&gt;
  &lt;summary&gt;This dissertation explores the implications of quantum computing on modern cryptographic systems&lt;/summary&gt;
  &lt;content type="text/html" 
           src="https://demo.hykucommons.org/concern/etds/ddb7aef4-ef23-4cdb-a777-78d3f35126d9"/&gt;
  &lt;link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/works/ddb7aef4-ef23-4cdb-a777-78d3f35126d9"/&gt;
  
  &lt;!-- System metadata --&gt;
  &lt;h4csys:id&gt;ddb7aef4-ef23-4cdb-a777-78d3f35126d9&lt;/h4csys:id&gt;
  &lt;h4csys:internal_resource&gt;Etd&lt;/h4csys:internal_resource&gt;
  &lt;h4csys:created_at&gt;2025-09-19 10:30:45 UTC&lt;/h4csys:created_at&gt;
  &lt;h4csys:depositor&gt;faculty@university.edu&lt;/h4csys:depositor&gt;
  &lt;h4csys:state&gt;http://fedora.info/definitions/1/0/access/ObjState#active&lt;/h4csys:state&gt;
  
  &lt;!-- Descriptive metadata --&gt;
  &lt;h4cmeta:admin_set_id&gt;admin-set-123&lt;/h4cmeta:admin_set_id&gt;
  &lt;h4cmeta:resource_type&gt;Dissertation&lt;/h4cmeta:resource_type&gt;
  &lt;h4cmeta:visibility&gt;open&lt;/h4cmeta:visibility&gt;
  &lt;dc:title&gt;Quantum Computing Applications in Cryptography&lt;/dc:title&gt;
  &lt;dc:creator&gt;Anderson, Patricia&lt;/dc:creator&gt;
  &lt;dc:creator&gt;Chen, Wei&lt;/dc:creator&gt;
  &lt;dc:subject&gt;Quantum Computing&lt;/dc:subject&gt;
  &lt;dc:subject&gt;Cryptography&lt;/dc:subject&gt;
  &lt;dcterms:abstract&gt;This dissertation explores the implications of quantum computing on modern cryptographic systems&lt;/dcterms:abstract&gt;
  &lt;dc:rights&gt;http://rightsstatements.org/vocab/InC/1.0/&lt;/dc:rights&gt;
&lt;/entry&gt;
</code></pre>
<h4>Response Headers</h4>
<pre><code>HTTP/1.1 201 Created
Location: https://demo.hykucommons.org/sword/v2/works/ddb7aef4-ef23-4cdb-a777-78d3f35126d9
Content-Type: application/xml; charset=utf-8
</code></pre>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;POST /sword/v2/collections/{admin_set_id}/works&lt;/b&gt; - Create work with files (ZIP package)&lt;/summary&gt;
<h4>Request</h4>
<pre><code class="language-bash">curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=package.zip' \
  --header 'Content-Type: application/zip' \
  --header 'Content-MD5: q2+7G2rSFwg8hHwvSNmG8Q==' \
  --header 'Packaging: http://purl.org/net/sword/package/SimpleZip' \
  --header 'Hyrax-Work-Model: GenericWork' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @package.zip
</code></pre>
<h4>Package Structure (package.zip)</h4>
<pre><code>package.zip
├── chapter1.pdf
├── chapter2.pdf
├── dataset.csv
└── metadata.xml
</code></pre>
<h4>Response</h4>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system"&gt;
  &lt;id&gt;work-abc-123&lt;/id&gt;
  &lt;title&gt;Research Dataset with Supporting Documents&lt;/title&gt;
  &lt;updated&gt;2025-09-19T11:45:00Z&lt;/updated&gt;
  &lt;content type="text/html" 
           src="https://demo.hykucommons.org/concern/generic_works/work-abc-123"/&gt;
  &lt;link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/works/work-abc-123"/&gt;
  
  &lt;!-- File Set links --&gt;
  &lt;link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-001"
        title="chapter1.pdf"/&gt;
  &lt;link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-002"
        title="chapter2.pdf"/&gt;
  &lt;link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-003"
        title="dataset.csv"/&gt;
  
  &lt;h4csys:internal_resource&gt;GenericWork&lt;/h4csys:internal_resource&gt;
  &lt;h4cmeta:member_ids&gt;fs-001&lt;/h4cmeta:member_ids&gt;
  &lt;h4cmeta:member_ids&gt;fs-002&lt;/h4cmeta:member_ids&gt;
  &lt;h4cmeta:member_ids&gt;fs-003&lt;/h4cmeta:member_ids&gt;
&lt;/entry&gt;
</code></pre>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;GET /sword/v2/works/{work_id}&lt;/b&gt; - Retrieve work metadata&lt;/summary&gt;
<h4>Request</h4>
<pre><code class="language-bash">curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/works/work-123 \
  --header 'Api-key: example-key-12345'
</code></pre>
<h4>Response</h4>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:dc="http://purl.org/dc/elements/1.1/"
       xmlns:dcterms="http://purl.org/dc/terms/"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system"&gt;
  &lt;id&gt;work-123&lt;/id&gt;
  &lt;title&gt;Digital Preservation Strategies&lt;/title&gt;
  &lt;updated&gt;2025-09-18T16:20:00Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name&gt;Williams, Robert&lt;/name&gt;
  &lt;/author&gt;
  &lt;summary&gt;Comprehensive analysis of modern digital preservation approaches&lt;/summary&gt;
  &lt;content type="text/html" 
           src="https://demo.hykucommons.org/concern/monographs/work-123"/&gt;
  
  &lt;!-- Edit links --&gt;
  &lt;link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/works/work-123"/&gt;
  &lt;link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-456"
        title="preservation_strategies.pdf"/&gt;
  &lt;link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-457"
        title="supplementary_data.xlsx"/&gt;
  
  &lt;!-- Related works (child works) --&gt;
  &lt;link rel="related" 
        href="https://demo.hykucommons.org/sword/v2/works/child-work-789"
        title="Appendix A: Case Studies"/&gt;
  
  &lt;!-- System metadata --&gt;
  &lt;h4csys:id&gt;work-123&lt;/h4csys:id&gt;
  &lt;h4csys:internal_resource&gt;Monograph&lt;/h4csys:internal_resource&gt;
  &lt;h4csys:created_at&gt;2025-09-15 09:00:00 UTC&lt;/h4csys:created_at&gt;
  &lt;h4csys:updated_at&gt;2025-09-18 16:20:00 UTC&lt;/h4csys:updated_at&gt;
  &lt;h4csys:depositor&gt;librarian@example.edu&lt;/h4csys:depositor&gt;
  &lt;h4csys:state&gt;http://fedora.info/definitions/1/0/access/ObjState#active&lt;/h4csys:state&gt;
  
  &lt;!-- Work metadata --&gt;
  &lt;h4cmeta:admin_set_id&gt;admin-set-research&lt;/h4cmeta:admin_set_id&gt;
  &lt;h4cmeta:collection_id&gt;collection-preservation&lt;/h4cmeta:collection_id&gt;
  &lt;h4cmeta:member_ids&gt;fs-456&lt;/h4cmeta:member_ids&gt;
  &lt;h4cmeta:member_ids&gt;fs-457&lt;/h4cmeta:member_ids&gt;
  &lt;h4cmeta:member_ids&gt;child-work-789&lt;/h4cmeta:member_ids&gt;
  &lt;h4cmeta:resource_type&gt;Book&lt;/h4cmeta:resource_type&gt;
  &lt;h4cmeta:license&gt;https://creativecommons.org/licenses/by-nc/4.0/&lt;/h4cmeta:license&gt;
  &lt;h4cmeta:rights_statement&gt;http://rightsstatements.org/vocab/InC/1.0/&lt;/h4cmeta:rights_statement&gt;
  &lt;h4cmeta:visibility&gt;open&lt;/h4cmeta:visibility&gt;
  
  &lt;!-- Dublin Core metadata --&gt;
  &lt;dc:title&gt;Digital Preservation Strategies&lt;/dc:title&gt;
  &lt;dc:creator&gt;Williams, Robert&lt;/dc:creator&gt;
  &lt;dc:subject&gt;Digital Libraries&lt;/dc:subject&gt;
  &lt;dc:subject&gt;Preservation&lt;/dc:subject&gt;
  &lt;dcterms:abstract&gt;Comprehensive analysis of modern digital preservation approaches&lt;/dcterms:abstract&gt;
  &lt;dc:date&gt;2025-09-15&lt;/dc:date&gt;
  &lt;dc:type&gt;Book&lt;/dc:type&gt;
  &lt;dcterms:license&gt;https://creativecommons.org/licenses/by-nc/4.0/&lt;/dcterms:license&gt;
&lt;/entry&gt;
</code></pre>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;PUT /sword/v2/works/{work_id}&lt;/b&gt; - Update work metadata&lt;/summary&gt;
<h4>Request</h4>
<pre><code class="language-bash">curl --request PUT \
  --url https://demo.hykucommons.org/sword/v2/works/work-123 \
  --header 'Content-Type: application/xml' \
  --header 'Packaging: application/atom+xml;type=entry' \
  --header 'Api-key: example-key-12345' \
  --data-binary @updated_metadata.xml
</code></pre>
<h4>Request Body (updated_metadata.xml)</h4>
<pre><code class="language-xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;metadata&gt;
  &lt;title&gt;Digital Preservation Strategies (Revised Edition)&lt;/title&gt;
  &lt;creator&gt;Williams, Robert&lt;/creator&gt;
  &lt;creator&gt;Johnson, Emily&lt;/creator&gt;
  &lt;description&gt;Comprehensive analysis of modern digital preservation approaches - Updated with 2025 standards&lt;/description&gt;
  &lt;keyword&gt;Digital Curation&lt;/keyword&gt;
  &lt;keyword&gt;OAIS Model&lt;/keyword&gt;
  &lt;keyword&gt;Preservation Metadata&lt;/keyword&gt;
&lt;/metadata&gt;
</code></pre>
<h4>Response</h4>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;entry xmlns="http://www.w3.org/2005/Atom"&gt;
  &lt;id&gt;work-123&lt;/id&gt;
  &lt;title&gt;Digital Preservation Strategies (Revised Edition)&lt;/title&gt;
  &lt;updated&gt;2025-09-19T12:00:00Z&lt;/updated&gt;
  &lt;summary&gt;Updated successfully&lt;/summary&gt;
&lt;/entry&gt;
</code></pre>
&lt;/details&gt;
<hr>
<h3>FileSet Operations</h3>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;POST /sword/v2/works/{work_id}/file_sets&lt;/b&gt; - Add file to existing work&lt;/summary&gt;
<h4>Request</h4>
<pre><code class="language-bash">curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/works/work-123/file_sets \
  --header 'Content-Disposition: attachment; filename=appendix.pdf' \
  --header 'Content-Type: application/pdf' \
  --header 'Content-MD5: rL0Y20zC+Fzt72VPzMSk2A==' \
  --header 'Packaging: http://purl.org/net/sword/package/Binary' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @appendix.pdf
</code></pre>
<h4>Response</h4>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:h4csys="https://hykucommons.org/schema/system"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"&gt;
  &lt;id&gt;fs-999&lt;/id&gt;
  &lt;title&gt;appendix.pdf&lt;/title&gt;
  &lt;updated&gt;2025-09-19T13:15:00Z&lt;/updated&gt;
  &lt;content type="application/pdf" 
           src="https://demo.hykucommons.org/downloads/fs-999"/&gt;
  &lt;link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-999"/&gt;
  
  &lt;!-- FileSet metadata --&gt;
  &lt;h4csys:id&gt;fs-999&lt;/h4csys:id&gt;
  &lt;h4csys:internal_resource&gt;FileSet&lt;/h4csys:internal_resource&gt;
  &lt;h4csys:label&gt;appendix.pdf&lt;/h4csys:label&gt;
  &lt;h4csys:file_size&gt;2048576&lt;/h4csys:file_size&gt;
  &lt;h4csys:mime_type&gt;application/pdf&lt;/h4csys:mime_type&gt;
  &lt;h4csys:created_at&gt;2025-09-19 13:15:00 UTC&lt;/h4csys:created_at&gt;
  &lt;h4cmeta:visibility&gt;open&lt;/h4cmeta:visibility&gt;
&lt;/entry&gt;
</code></pre>
<h4>Response Headers</h4>
<pre><code>HTTP/1.1 201 Created
Location: https://demo.hykucommons.org/sword/v2/file_sets/fs-999
Content-Type: application/xml; charset=utf-8
</code></pre>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;GET /sword/v2/file_sets/{file_set_id}&lt;/b&gt; - Retrieve file metadata&lt;/summary&gt;
<h4>Request</h4>
<pre><code class="language-bash">curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/file_sets/fs-456 \
  --header 'Api-key: example-key-12345'
</code></pre>
<h4>Response</h4>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:h4csys="https://hykucommons.org/schema/system"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"&gt;
  &lt;id&gt;fs-456&lt;/id&gt;
  &lt;title&gt;Research Data Spreadsheet&lt;/title&gt;
  &lt;updated&gt;2025-09-15T10:00:00Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name&gt;admin@example.com&lt;/name&gt;
  &lt;/author&gt;
  &lt;content type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" 
           src="https://demo.hykucommons.org/downloads/fs-456"/&gt;
  &lt;link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-456"/&gt;
  
  &lt;!-- FileSet system metadata --&gt;
  &lt;h4csys:id&gt;fs-456&lt;/h4csys:id&gt;
  &lt;h4csys:internal_resource&gt;FileSet&lt;/h4csys:internal_resource&gt;
  &lt;h4csys:label&gt;data_2025.xlsx&lt;/h4csys:label&gt;
  &lt;h4csys:file_size&gt;524288&lt;/h4csys:file_size&gt;
  &lt;h4csys:mime_type&gt;application/vnd.openxmlformats-officedocument.spreadsheetml.sheet&lt;/h4csys:mime_type&gt;
  &lt;h4csys:original_checksum&gt;d41d8cd98f00b204e9800998ecf8427e&lt;/h4csys:original_checksum&gt;
  &lt;h4csys:created_at&gt;2025-09-15 10:00:00 UTC&lt;/h4csys:created_at&gt;
  &lt;h4csys:updated_at&gt;2025-09-15 10:00:00 UTC&lt;/h4csys:updated_at&gt;
  
  &lt;!-- FileSet descriptive metadata --&gt;
  &lt;h4cmeta:title&gt;Research Data Spreadsheet&lt;/h4cmeta:title&gt;
  &lt;h4cmeta:creator&gt;admin@example.com&lt;/h4cmeta:creator&gt;
  &lt;h4cmeta:visibility&gt;open&lt;/h4cmeta:visibility&gt;
&lt;/entry&gt;
</code></pre>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;PUT /sword/v2/file_sets/{file_set_id}&lt;/b&gt; - Update file metadata&lt;/summary&gt;
<h4>Request</h4>
<pre><code class="language-bash">curl --request PUT \
  --url https://demo.hykucommons.org/sword/v2/file_sets/fs-456 \
  --header 'Content-Type: application/xml' \
  --header 'Api-key: example-key-12345' \
  --data-binary @file_metadata.xml
</code></pre>
<h4>Request Body (file_metadata.xml)</h4>
<pre><code class="language-xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;metadata&gt;
  &lt;title&gt;Research Data Spreadsheet - Version 2&lt;/title&gt;
  &lt;creator&gt;researcher@example.com&lt;/creator&gt;
  &lt;description&gt;Updated dataset with Q3 2025 results&lt;/description&gt;
  &lt;visibility&gt;embargo&lt;/visibility&gt;
  &lt;visibility_during_embargo&gt;restricted&lt;/visibility_during_embargo&gt;
  &lt;visibility_after_embargo&gt;open&lt;/visibility_after_embargo&gt;
  &lt;embargo_release_date&gt;2026-01-01T00:00:00+00:00&lt;/embargo_release_date&gt;
&lt;/metadata&gt;
</code></pre>
<h4>Response</h4>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"&gt;
  &lt;id&gt;fs-456&lt;/id&gt;
  &lt;title&gt;Research Data Spreadsheet - Version 2&lt;/title&gt;
  &lt;updated&gt;2025-09-19T14:00:00Z&lt;/updated&gt;
  &lt;h4cmeta:visibility&gt;embargo&lt;/h4cmeta:visibility&gt;
  &lt;h4cmeta:embargo_release_date&gt;2026-01-01T00:00:00+00:00&lt;/h4cmeta:embargo_release_date&gt;
&lt;/entry&gt;
</code></pre>
&lt;/details&gt;
<hr>
<h2>Metadata Format</h2>
<h3>Namespaces</h3>

Prefix | URI | Description
-- | -- | --
dc | http://purl.org/dc/elements/1.1/ | Dublin Core elements
dcterms | http://purl.org/dc/terms/ | Dublin Core Terms
h4cmeta | https://hykucommons.org/schema/metadata | Hyku-specific metadata
h4csys | https://hykucommons.org/schema/system | System metadata


&lt;/details&gt;
<h3>Common Error Scenarios</h3>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Authentication Errors&lt;/b&gt;&lt;/summary&gt;
<p><strong>Invalid API Key:</strong></p>
<pre><code>HTTP/1.1 403 Forbidden
Content-Type: text/plain

Invalid API key
</code></pre>
<p><strong>Missing API Key:</strong></p>
<pre><code>HTTP/1.1 403 Forbidden
Content-Type: text/plain

API key required
</code></pre>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Validation Errors&lt;/b&gt;&lt;/summary&gt;
<p><strong>Missing Required Field:</strong></p>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;error xmlns="http://purl.org/net/sword/error/"&gt;
  &lt;title&gt;Bad Request&lt;/title&gt;
  &lt;summary&gt;Validation failed: Title can't be blank&lt;/summary&gt;
&lt;/error&gt;
</code></pre>
<p><strong>Invalid Work Type:</strong></p>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;error xmlns="http://purl.org/net/sword/error/"&gt;
  &lt;title&gt;Bad Request&lt;/title&gt;
  &lt;summary&gt;Unknown work model: InvalidWorkType. Available types: GenericWork, Etd, Monograph, Image&lt;/summary&gt;
&lt;/error&gt;
</code></pre>
<p><strong>Invalid Admin Set:</strong></p>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;error xmlns="http://purl.org/net/sword/error/"&gt;
  &lt;title&gt;Bad Request&lt;/title&gt;
  &lt;summary&gt;Admin set not found: invalid-admin-set-id&lt;/summary&gt;
&lt;/error&gt;
</code></pre>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Package Errors&lt;/b&gt;&lt;/summary&gt;
<p><strong>Invalid BagIt Structure:</strong></p>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;error xmlns="http://purl.org/net/sword/error/"&gt;
  &lt;title&gt;Bad Request&lt;/title&gt;
  &lt;summary&gt;BagIt validation failed: Missing required file bagit.txt&lt;/summary&gt;
&lt;/error&gt;
</code></pre>
<p><strong>Corrupt ZIP File:</strong></p>
<pre><code class="language-xml">&lt;?xml version="1.0"?&gt;
&lt;error xmlns="http://purl.org/net/sword/error/"&gt;
  &lt;title&gt;ErrorContent&lt;/title&gt;
  &lt;summary&gt;Unable to extract package: ZIP file is corrupted&lt;/summary&gt;
&lt;/error&gt;
</code></pre>
&lt;/details&gt;
<h2>Testing</h2>
<h3>Test Suite</h3>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Running Tests&lt;/b&gt;&lt;/summary&gt;
<p><strong>Unit Tests:</strong></p>
<pre><code class="language-bash"># Run all tests
bundle exec rspec

# Run specific test file
bundle exec rspec spec/lib/willow_sword/error_spec.rb

# Run with coverage
COVERAGE=true bundle exec rspec
</code></pre>
<p><strong>Request Specs with Docker:</strong></p>
<pre><code class="language-bash"># Start test environment
docker compose up -d

# Wait for services to be ready
docker compose logs -f web

# Run request specs
bundle exec rspec spec/request/v2/

# Stop environment
docker compose down
</code></pre>
<p><strong>Docker Compose Configuration:</strong></p>
<pre><code class="language-yaml">version: '3.8'
services:
  web:
    platform: linux/amd64  # For M1 Macs
    image: hyrax-test:latest
    ports:
      - "3000:3000"
    environment:
      - RAILS_ENV=test
      - DATABASE_URL=postgresql://user:pass@db:5432/hyrax_test
  db:
    image: postgres:13
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=hyrax_test
  solr:
    image: solr:8
    ports:
      - "8983:8983"
  redis:
    image: redis:6
    ports:
      - "6379:6379"
</code></pre>
&lt;/details&gt;
<h3>Test Files and Examples</h3>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Sample Test Files&lt;/b&gt;&lt;/summary&gt;
<p>Download complete test package:
<a href="https://github.com/scientist-softserv/palni-palci/files/15228815/swordv2_test_files.zip">swordv2_test_files.zip</a></p>
<p><strong>Contents:</strong></p>
<ul>
<li><code>metadata.xml</code> - Sample metadata files</li>
<li><code>testPackage.zip</code> - SimpleZip package</li>
<li><code>testPackageBagIt.zip</code> - BagIt package</li>
<li><code>sample-file.pdf</code> - Test PDF</li>
<li>Various metadata configurations for different scenarios</li>
</ul>
&lt;/details&gt;
<h3>Manual Testing Examples</h3>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Quick Test Commands&lt;/b&gt;&lt;/summary&gt;
<p><strong>1. Test Authentication:</strong></p>
<pre><code class="language-bash"># Should return 403
curl -i https://localhost:3000/sword/v2/service_document

# Should return 200
curl -i --header 'Api-key: test-key' \
     https://localhost:3000/sword/v2/service_document
</code></pre>
<p><strong>2. Create Test Work:</strong></p>
<pre><code class="language-bash"># Create metadata file
cat &gt; test_metadata.xml &lt;&lt;EOF
&lt;?xml version="1.0"?&gt;
&lt;metadata&gt;
  &lt;title&gt;Test Work&lt;/title&gt;
  &lt;creator&gt;Test User&lt;/creator&gt;
  &lt;description&gt;Testing SWORD deposit&lt;/description&gt;
  &lt;visibility&gt;open&lt;/visibility&gt;
&lt;/metadata&gt;
EOF

# Deposit
curl -i --request POST \
     --header 'Api-key: test-key' \
     --header 'Content-Type: application/xml' \
     -F metadata=@test_metadata.xml \
     https://localhost:3000/sword/v2/collections/default/works
</code></pre>
<p><strong>3. Add File to Work:</strong></p>
<pre><code class="language-bash"># Create test file
echo "Test content" &gt; test.txt

# Add to work (use work ID from previous response)
curl -i --request POST \
     --header 'Api-key: test-key' \
     --header 'Content-Disposition: attachment; filename=test.txt' \
     --header 'Content-Type: text/plain' \
     --data-binary @test.txt \
     https://localhost:3000/sword/v2/works/{work-id}/file_sets
</code></pre>
&lt;/details&gt;
<h2>Troubleshooting</h2>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Common Issues and Solutions&lt;/b&gt;&lt;/summary&gt;
<h3>Platform Errors with Docker</h3>
<p><strong>Issue:</strong> Platform compatibility errors on Apple Silicon</p>
<pre><code class="language-yaml"># Add to docker-compose.yml
services:
  web:
    platform: linux/amd64
</code></pre>
<h3>Debugging Failed Deposits</h3>
<p><strong>Enable verbose curl output:</strong></p>
<pre><code class="language-bash">curl -v --header 'Api-key: test-key' ...
</code></pre>
<p><strong>Check Rails logs:</strong></p>
<pre><code class="language-bash">tail -f log/development.log
</code></pre>
<p><strong>Rails console debugging:</strong></p>
<pre><code class="language-ruby"># Find recent works
works = Hyrax.query_service.find_all_of_model(model: Hyrax::Work)
works.last

# Check admin sets
admin_sets = Hyrax.query_service.find_all_of_model(model: Hyrax::AdministrativeSet)
admin_sets.map { |as| [as.id, as.title] }

# Debug specific work
work = Hyrax.query_service.find_by(id: 'work-123')
work.errors.full_messages
</code></pre>
<h3>API Key Issues</h3>
<p><strong>Generate new key:</strong></p>
<pre><code class="language-ruby">user = User.find_by_email('user@example.com')
user.api_key = SecureRandom.uuid
user.save!
puts "New API key: #{user.api_key}"
</code></pre>
<p><strong>Verify key exists:</strong></p>
<pre><code class="language-ruby">User.where.not(api_key: nil).pluck(:email, :api_key)
</code></pre>
<h3>File Upload Problems</h3>
<p><strong>Check file size limits:</strong></p>
<pre><code class="language-ruby"># In Rails console
WillowSword.config.max_upload_size
</code></pre>
<p><strong>Verify MIME type support:</strong></p>
<pre><code class="language-ruby"># Check allowed types
work = Hyrax.query_service.find_by(id: 'work-id')
work.class.valid_child_concerns
</code></pre>
&lt;/details&gt;
<h2>Migration from ActiveFedora</h2>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Valkyrie Migration Notes&lt;/b&gt;&lt;/summary&gt;
<p>This fork requires Valkyrie resources. Key changes:</p>
<h3>Resource Classes</h3>
<pre><code class="language-ruby"># Old (ActiveFedora)
work = Monograph.find('work-123')

# New (Valkyrie)
work = Hyrax.query_service.find_by(id: 'work-123')
</code></pre>
<h3>Persistence</h3>
<pre><code class="language-ruby"># Old
work.save

# New
Hyrax.persister.save(resource: work)
Hyrax.index_adapter.save(resource: work)
</code></pre>
<h3>Queries</h3>
<pre><code class="language-ruby"># Old
Collection.where(depositor: 'user@example.com')

# New
Hyrax.query_service.find_all_of_model(model: Hyrax::Collection)
  .select { |c| c.depositor == 'user@example.com' }
</code></pre>
<h3>Work Types</h3>
<p>Always use Valkyrie resource names:</p>
<ul>
<li>Use <code>MonographResource</code> not <code>Monograph</code></li>
<li>Use <code>EtdResource</code> not <code>Etd</code></li>
<li>Use <code>GenericWorkResource</code> not <code>GenericWork</code></li>
</ul>
&lt;/details&gt;
<h2>Support</h2>
<ul>
<li><strong>GitHub Issues</strong>: https://github.com/notch8/willow_sword/issues</li>
<li><strong>Original Documentation</strong>: https://github.com/CottageLabs/willow_sword/wiki</li>
<li><strong>SWORD V2 Specification</strong>: http://swordapp.org/sword-v2/</li>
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
- [[Package Formats](https://claude.ai/chat/1a40cf0d-f76a-4d6b-bf00-b838d103aeb7#package-formats)](#package-formats)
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

---

### Service Discovery

<details>
<summary><b>GET /sword/v2/service_document</b> - Retrieve service capabilities and available collections</summary>

#### Request
```bash
curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/service_document \
  --header 'Api-key: example-key-12345'
```

#### Response
```xml
<?xml version="1.0"?>
<service xmlns="http://www.w3.org/2007/app"
         xmlns:atom="http://www.w3.org/2005/Atom"
         xmlns:sword="http://purl.org/net/sword/terms/"
         xmlns:dcterms="http://purl.org/dc/terms/"
         xmlns:h4csys="https://hykucommons.org/schema/system">
  <sword:version>2.0</sword:version>
  <sword:maxUploadSize>2147483647</sword:maxUploadSize>
  <workspace collections="3">
    <atom:title>Hyrax Sword V2 server</atom:title>
    
    <!-- Admin Set -->
    <collection href="https://demo.hykucommons.org/sword/v2/collections/admin-set-default">
      <atom:title>Default Admin Set</atom:title>
      <h4csys:type>AdminSet</h4csys:type>
      <accept>*/*</accept>
      <accept alternate="multipart-related">*/*</accept>
      <sword:collectionPolicy>TODO: Collection Policy</sword:collectionPolicy>
      <dcterms:abstract>System default administrative set</dcterms:abstract>
      <sword:mediation>true</sword:mediation>
      <sword:treatment>TODO: Treatment description</sword:treatment>
      <sword:acceptPackaging>http://purl.org/net/sword/package/SimpleZip</sword:acceptPackaging>
      <sword:acceptPackaging>http://purl.org/net/sword/package/BagIt</sword:acceptPackaging>
      <sword:acceptPackaging>http://purl.org/net/sword/package/Binary</sword:acceptPackaging>
    </collection>
    
    <!-- User Collection -->
    <collection href="https://demo.hykucommons.org/sword/v2/collections/collection-123">
      <atom:title>Research Data Collection</atom:title>
      <h4csys:type>Collection</h4csys:type>
      <accept>*/*</accept>
      <accept alternate="multipart-related">*/*</accept>
      <sword:collectionPolicy>TODO: Collection Policy</sword:collectionPolicy>
      <dcterms:abstract>Collection for research datasets</dcterms:abstract>
      <sword:mediation>true</sword:mediation>
      <sword:treatment>TODO: Treatment description</sword:treatment>
      <sword:acceptPackaging>http://purl.org/net/sword/package/SimpleZip</sword:acceptPackaging>
      <sword:acceptPackaging>http://purl.org/net/sword/package/BagIt</sword:acceptPackaging>
      <sword:acceptPackaging>http://purl.org/net/sword/package/Binary</sword:acceptPackaging>
    </collection>
  </workspace>
</service>
```

#### Response Headers
```
HTTP/1.1 200 OK
Content-Type: application/xml; charset=utf-8
```

</details>

---

### Collection Operations

<details>
<summary><b>GET /sword/v2/collections/{collection_id}</b> - List works in a collection</summary>

#### Request
```bash
curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/collections/collection-123 \
  --header 'Api-key: example-key-12345'
```

#### Response
```xml
<?xml version="1.0"?>
<feed xmlns="http://www.w3.org/2005/Atom"
      xmlns:h4csys="https://hykucommons.org/schema/system">
  <id>collection-123</id>
  <title>Research Data Collection</title>
  <updated>2025-09-19T14:30:00Z</updated>
  <h4csys:type>Collection</h4csys:type>
  
  <!-- Collection edit link -->
  <link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/collections/collection-123"/>
  
  <!-- Work entry 1 -->
  <entry>
    <id>work-456</id>
    <title>Dataset: Climate Analysis 2024</title>
    <updated>2025-09-18T10:00:00Z</updated>
    <author>
      <name>Johnson, Sarah</name>
    </author>
    <summary>Annual climate data analysis for North America</summary>
    <content type="text/html" 
             src="https://demo.hykucommons.org/concern/monographs/work-456"/>
    <link rel="edit" 
          href="https://demo.hykucommons.org/sword/v2/works/work-456"/>
    <link rel="edit-media" 
          href="https://demo.hykucommons.org/sword/v2/file_sets/fs-789"/>
  </entry>
  
  <!-- Work entry 2 -->
  <entry>
    <id>work-457</id>
    <title>Research Paper: Digital Libraries</title>
    <updated>2025-09-17T15:30:00Z</updated>
    <author>
      <name>Smith, Michael</name>
    </author>
    <summary>Study on modern digital library implementations</summary>
    <content type="text/html" 
             src="https://demo.hykucommons.org/concern/monographs/work-457"/>
    <link rel="edit" 
          href="https://demo.hykucommons.org/sword/v2/works/work-457"/>
    <link rel="edit-media" 
          href="https://demo.hykucommons.org/sword/v2/file_sets/fs-790"/>
  </entry>
</feed>
```

</details>

---

### Work Operations

<details>
<summary><b>POST /sword/v2/collections/{admin_set_id}/works</b> - Create new work (metadata only)</summary>

#### Request - Binary Method
```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=metadata.xml' \
  --header 'Content-Type: application/xml' \
  --header 'Packaging: application/atom+xml;type=entry' \
  --header 'Hyrax-Work-Model: Etd' \
  --header 'On-Behalf-Of: faculty@university.edu' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @metadata.xml
```

#### Request Body (metadata.xml)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <title>Quantum Computing Applications in Cryptography</title>
  <creator>Anderson, Patricia</creator>
  <creator>Chen, Wei</creator>
  <subject>Quantum Computing</subject>
  <subject>Cryptography</subject>
  <description>This dissertation explores the implications of quantum computing on modern cryptographic systems</description>
  <publisher>University Graduate School</publisher>
  <contributor>Dr. Thompson, Advisory Committee</contributor>
  <created>2025-09-15</created>
  <language>English</language>
  <rights_statement>http://rightsstatements.org/vocab/InC/1.0/</rights_statement>
  <resource_type>Dissertation</resource_type>
  <keyword>Post-quantum cryptography</keyword>
  <keyword>Shor's algorithm</keyword>
  <visibility>open</visibility>
  <admin_set_id>admin-set-123</admin_set_id>
</metadata>
```

#### Response
```xml
<?xml version="1.0"?>
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:dc="http://purl.org/dc/elements/1.1/"
       xmlns:dcterms="http://purl.org/dc/terms/"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system">
  <id>ddb7aef4-ef23-4cdb-a777-78d3f35126d9</id>
  <title>Quantum Computing Applications in Cryptography</title>
  <updated>2025-09-19T10:30:45Z</updated>
  <author>
    <name>Anderson, Patricia</name>
  </author>
  <author>
    <name>Chen, Wei</name>
  </author>
  <summary>This dissertation explores the implications of quantum computing on modern cryptographic systems</summary>
  <content type="text/html" 
           src="https://demo.hykucommons.org/concern/etds/ddb7aef4-ef23-4cdb-a777-78d3f35126d9"/>
  <link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/works/ddb7aef4-ef23-4cdb-a777-78d3f35126d9"/>
  
  <!-- System metadata -->
  <h4csys:id>ddb7aef4-ef23-4cdb-a777-78d3f35126d9</h4csys:id>
  <h4csys:internal_resource>Etd</h4csys:internal_resource>
  <h4csys:created_at>2025-09-19 10:30:45 UTC</h4csys:created_at>
  <h4csys:depositor>faculty@university.edu</h4csys:depositor>
  <h4csys:state>http://fedora.info/definitions/1/0/access/ObjState#active</h4csys:state>
  
  <!-- Descriptive metadata -->
  <h4cmeta:admin_set_id>admin-set-123</h4cmeta:admin_set_id>
  <h4cmeta:resource_type>Dissertation</h4cmeta:resource_type>
  <h4cmeta:visibility>open</h4cmeta:visibility>
  <dc:title>Quantum Computing Applications in Cryptography</dc:title>
  <dc:creator>Anderson, Patricia</dc:creator>
  <dc:creator>Chen, Wei</dc:creator>
  <dc:subject>Quantum Computing</dc:subject>
  <dc:subject>Cryptography</dc:subject>
  <dcterms:abstract>This dissertation explores the implications of quantum computing on modern cryptographic systems</dcterms:abstract>
  <dc:rights>http://rightsstatements.org/vocab/InC/1.0/</dc:rights>
</entry>
```

#### Response Headers
```
HTTP/1.1 201 Created
Location: https://demo.hykucommons.org/sword/v2/works/ddb7aef4-ef23-4cdb-a777-78d3f35126d9
Content-Type: application/xml; charset=utf-8
```

</details>

<details>
<summary><b>POST /sword/v2/collections/{admin_set_id}/works</b> - Create work with files (ZIP package)</summary>

#### Request
```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works \
  --header 'Content-Disposition: attachment; filename=package.zip' \
  --header 'Content-Type: application/zip' \
  --header 'Content-MD5: q2+7G2rSFwg8hHwvSNmG8Q==' \
  --header 'Packaging: http://purl.org/net/sword/package/SimpleZip' \
  --header 'Hyrax-Work-Model: GenericWork' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @package.zip
```

#### Package Structure (package.zip)
```
package.zip
├── chapter1.pdf
├── chapter2.pdf
├── dataset.csv
└── metadata.xml
```

#### Response
```xml
<?xml version="1.0"?>
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system">
  <id>work-abc-123</id>
  <title>Research Dataset with Supporting Documents</title>
  <updated>2025-09-19T11:45:00Z</updated>
  <content type="text/html" 
           src="https://demo.hykucommons.org/concern/generic_works/work-abc-123"/>
  <link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/works/work-abc-123"/>
  
  <!-- File Set links -->
  <link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-001"
        title="chapter1.pdf"/>
  <link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-002"
        title="chapter2.pdf"/>
  <link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-003"
        title="dataset.csv"/>
  
  <h4csys:internal_resource>GenericWork</h4csys:internal_resource>
  <h4cmeta:member_ids>fs-001</h4cmeta:member_ids>
  <h4cmeta:member_ids>fs-002</h4cmeta:member_ids>
  <h4cmeta:member_ids>fs-003</h4cmeta:member_ids>
</entry>
```

</details>

<details>
<summary><b>GET /sword/v2/works/{work_id}</b> - Retrieve work metadata</summary>

#### Request
```bash
curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/works/work-123 \
  --header 'Api-key: example-key-12345'
```

#### Response
```xml
<?xml version="1.0"?>
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:dc="http://purl.org/dc/elements/1.1/"
       xmlns:dcterms="http://purl.org/dc/terms/"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata"
       xmlns:h4csys="https://hykucommons.org/schema/system">
  <id>work-123</id>
  <title>Digital Preservation Strategies</title>
  <updated>2025-09-18T16:20:00Z</updated>
  <author>
    <name>Williams, Robert</name>
  </author>
  <summary>Comprehensive analysis of modern digital preservation approaches</summary>
  <content type="text/html" 
           src="https://demo.hykucommons.org/concern/monographs/work-123"/>
  
  <!-- Edit links -->
  <link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/works/work-123"/>
  <link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-456"
        title="preservation_strategies.pdf"/>
  <link rel="edit-media" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-457"
        title="supplementary_data.xlsx"/>
  
  <!-- Related works (child works) -->
  <link rel="related" 
        href="https://demo.hykucommons.org/sword/v2/works/child-work-789"
        title="Appendix A: Case Studies"/>
  
  <!-- System metadata -->
  <h4csys:id>work-123</h4csys:id>
  <h4csys:internal_resource>Monograph</h4csys:internal_resource>
  <h4csys:created_at>2025-09-15 09:00:00 UTC</h4csys:created_at>
  <h4csys:updated_at>2025-09-18 16:20:00 UTC</h4csys:updated_at>
  <h4csys:depositor>librarian@example.edu</h4csys:depositor>
  <h4csys:state>http://fedora.info/definitions/1/0/access/ObjState#active</h4csys:state>
  
  <!-- Work metadata -->
  <h4cmeta:admin_set_id>admin-set-research</h4cmeta:admin_set_id>
  <h4cmeta:collection_id>collection-preservation</h4cmeta:collection_id>
  <h4cmeta:member_ids>fs-456</h4cmeta:member_ids>
  <h4cmeta:member_ids>fs-457</h4cmeta:member_ids>
  <h4cmeta:member_ids>child-work-789</h4cmeta:member_ids>
  <h4cmeta:resource_type>Book</h4cmeta:resource_type>
  <h4cmeta:license>https://creativecommons.org/licenses/by-nc/4.0/</h4cmeta:license>
  <h4cmeta:rights_statement>http://rightsstatements.org/vocab/InC/1.0/</h4cmeta:rights_statement>
  <h4cmeta:visibility>open</h4cmeta:visibility>
  
  <!-- Dublin Core metadata -->
  <dc:title>Digital Preservation Strategies</dc:title>
  <dc:creator>Williams, Robert</dc:creator>
  <dc:subject>Digital Libraries</dc:subject>
  <dc:subject>Preservation</dc:subject>
  <dcterms:abstract>Comprehensive analysis of modern digital preservation approaches</dcterms:abstract>
  <dc:date>2025-09-15</dc:date>
  <dc:type>Book</dc:type>
  <dcterms:license>https://creativecommons.org/licenses/by-nc/4.0/</dcterms:license>
</entry>
```

</details>

<details>
<summary><b>PUT /sword/v2/works/{work_id}</b> - Update work metadata</summary>

#### Request
```bash
curl --request PUT \
  --url https://demo.hykucommons.org/sword/v2/works/work-123 \
  --header 'Content-Type: application/xml' \
  --header 'Packaging: application/atom+xml;type=entry' \
  --header 'Api-key: example-key-12345' \
  --data-binary @updated_metadata.xml
```

#### Request Body (updated_metadata.xml)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <title>Digital Preservation Strategies (Revised Edition)</title>
  <creator>Williams, Robert</creator>
  <creator>Johnson, Emily</creator>
  <description>Comprehensive analysis of modern digital preservation approaches - Updated with 2025 standards</description>
  <keyword>Digital Curation</keyword>
  <keyword>OAIS Model</keyword>
  <keyword>Preservation Metadata</keyword>
</metadata>
```

#### Response
```xml
<?xml version="1.0"?>
<entry xmlns="http://www.w3.org/2005/Atom">
  <id>work-123</id>
  <title>Digital Preservation Strategies (Revised Edition)</title>
  <updated>2025-09-19T12:00:00Z</updated>
  <summary>Updated successfully</summary>
</entry>
```

</details>

---

### FileSet Operations

<details>
<summary><b>POST /sword/v2/works/{work_id}/file_sets</b> - Add file to existing work</summary>

#### Request
```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/works/work-123/file_sets \
  --header 'Content-Disposition: attachment; filename=appendix.pdf' \
  --header 'Content-Type: application/pdf' \
  --header 'Content-MD5: rL0Y20zC+Fzt72VPzMSk2A==' \
  --header 'Packaging: http://purl.org/net/sword/package/Binary' \
  --header 'In-Progress: false' \
  --header 'Api-key: example-key-12345' \
  --data-binary @appendix.pdf
```

#### Response
```xml
<?xml version="1.0"?>
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:h4csys="https://hykucommons.org/schema/system"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata">
  <id>fs-999</id>
  <title>appendix.pdf</title>
  <updated>2025-09-19T13:15:00Z</updated>
  <content type="application/pdf" 
           src="https://demo.hykucommons.org/downloads/fs-999"/>
  <link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-999"/>
  
  <!-- FileSet metadata -->
  <h4csys:id>fs-999</h4csys:id>
  <h4csys:internal_resource>FileSet</h4csys:internal_resource>
  <h4csys:label>appendix.pdf</h4csys:label>
  <h4csys:file_size>2048576</h4csys:file_size>
  <h4csys:mime_type>application/pdf</h4csys:mime_type>
  <h4csys:created_at>2025-09-19 13:15:00 UTC</h4csys:created_at>
  <h4cmeta:visibility>open</h4cmeta:visibility>
</entry>
```

#### Response Headers
```
HTTP/1.1 201 Created
Location: https://demo.hykucommons.org/sword/v2/file_sets/fs-999
Content-Type: application/xml; charset=utf-8
```

</details>

<details>
<summary><b>GET /sword/v2/file_sets/{file_set_id}</b> - Retrieve file metadata</summary>

#### Request
```bash
curl --request GET \
  --url https://demo.hykucommons.org/sword/v2/file_sets/fs-456 \
  --header 'Api-key: example-key-12345'
```

#### Response
```xml
<?xml version="1.0"?>
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:h4csys="https://hykucommons.org/schema/system"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata">
  <id>fs-456</id>
  <title>Research Data Spreadsheet</title>
  <updated>2025-09-15T10:00:00Z</updated>
  <author>
    <name>admin@example.com</name>
  </author>
  <content type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" 
           src="https://demo.hykucommons.org/downloads/fs-456"/>
  <link rel="edit" 
        href="https://demo.hykucommons.org/sword/v2/file_sets/fs-456"/>
  
  <!-- FileSet system metadata -->
  <h4csys:id>fs-456</h4csys:id>
  <h4csys:internal_resource>FileSet</h4csys:internal_resource>
  <h4csys:label>data_2025.xlsx</h4csys:label>
  <h4csys:file_size>524288</h4csys:file_size>
  <h4csys:mime_type>application/vnd.openxmlformats-officedocument.spreadsheetml.sheet</h4csys:mime_type>
  <h4csys:original_checksum>d41d8cd98f00b204e9800998ecf8427e</h4csys:original_checksum>
  <h4csys:created_at>2025-09-15 10:00:00 UTC</h4csys:created_at>
  <h4csys:updated_at>2025-09-15 10:00:00 UTC</h4csys:updated_at>
  
  <!-- FileSet descriptive metadata -->
  <h4cmeta:title>Research Data Spreadsheet</h4cmeta:title>
  <h4cmeta:creator>admin@example.com</h4cmeta:creator>
  <h4cmeta:visibility>open</h4cmeta:visibility>
</entry>
```

</details>

<details>
<summary><b>PUT /sword/v2/file_sets/{file_set_id}</b> - Update file metadata</summary>

#### Request
```bash
curl --request PUT \
  --url https://demo.hykucommons.org/sword/v2/file_sets/fs-456 \
  --header 'Content-Type: application/xml' \
  --header 'Api-key: example-key-12345' \
  --data-binary @file_metadata.xml
```

#### Request Body (file_metadata.xml)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <title>Research Data Spreadsheet - Version 2</title>
  <creator>researcher@example.com</creator>
  <description>Updated dataset with Q3 2025 results</description>
  <visibility>embargo</visibility>
  <visibility_during_embargo>restricted</visibility_during_embargo>
  <visibility_after_embargo>open</visibility_after_embargo>
  <embargo_release_date>2026-01-01T00:00:00+00:00</embargo_release_date>
</metadata>
```

#### Response
```xml
<?xml version="1.0"?>
<entry xmlns="http://www.w3.org/2005/Atom"
       xmlns:h4cmeta="https://hykucommons.org/schema/metadata">
  <id>fs-456</id>
  <title>Research Data Spreadsheet - Version 2</title>
  <updated>2025-09-19T14:00:00Z</updated>
  <h4cmeta:visibility>embargo</h4cmeta:visibility>
  <h4cmeta:embargo_release_date>2026-01-01T00:00:00+00:00</h4cmeta:embargo_release_date>
</entry>
```

</details>

---

## Metadata Format

### Namespaces

| Prefix | URI | Description |
|--------|-----|-------------|
| dc | http://purl.org/dc/elements/1.1/ | Dublin Core elements |
| dcterms | http://purl.org/dc/terms/ | Dublin Core Terms |
| h4cmeta | https://hykucommons.org/schema/metadata | Hyku-specific metadata |
| h4csys | https://hykucommons.org/schema/system | System metadata |

### Metadata Fields Reference

<details>
<summary><b>Basic Descriptive Metadata</b></summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <!-- Required fields -->
  <title>Primary Title</title>
  <creator>Last, First</creator>
  
  <!-- Recommended fields -->
  <description>Abstract or description of the work</description>
  <subject>Keyword or subject heading</subject>
  <publisher>Publishing organization</publisher>
  <contributor>Additional contributors</contributor>
  <created>2025-09-15</created>
  <language>English</language>
  <source>https://source.url/</source>
  
  <!-- Multiple values -->
  <title>Main Title</title>
  <title>Subtitle or Alternative Title</title>
  <creator>First Author</creator>
  <creator>Second Author</creator>
  <keyword>Keyword 1</keyword>
  <keyword>Keyword 2</keyword>
</metadata>
```

</details>

<details>
<summary><b>Rights and Licensing</b></summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <!-- Rights statements (use controlled vocabulary) -->
  <rights_statement>http://rightsstatements.org/vocab/InC/1.0/</rights_statement>
  
  <!-- Common rights statement URIs:
       InC: http://rightsstatements.org/vocab/InC/1.0/
       NoC-US: http://rightsstatements.org/vocab/NoC-US/1.0/
       NoC-CR: http://rightsstatements.org/vocab/NoC-CR/1.0/
       InC-EDU: http://rightsstatements.org/vocab/InC-EDU/1.0/
  -->
  
  <!-- License URIs -->
  <license>https://creativecommons.org/licenses/by/4.0/</license>
  
  <!-- Common license URIs:
       CC BY: https://creativecommons.org/licenses/by/4.0/
       CC BY-SA: https://creativecommons.org/licenses/by-sa/4.0/
       CC BY-NC: https://creativecommons.org/licenses/by-nc/4.0/
       CC BY-ND: https://creativecommons.org/licenses/by-nd/4.0/
       CC BY-NC-SA: https://creativecommons.org/licenses/by-nc-sa/4.0/
       CC BY-NC-ND: https://creativecommons.org/licenses/by-nc-nd/4.0/
       CC0: https://creativecommons.org/publicdomain/zero/1.0/
  -->
</metadata>
```

</details>

<details>
<summary><b>Access Control - Embargo</b></summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <!-- Embargo configuration -->
  <visibility>embargo</visibility>
  <visibility_during_embargo>restricted</visibility_during_embargo>
  <embargo_release_date>2026-12-31T00:00:00+00:00</embargo_release_date>
  <visibility_after_embargo>open</visibility_after_embargo>
  
  <!-- Visibility options:
       - open: Publicly accessible
       - authenticated: Requires login
       - restricted: Private/admin only
  -->
</metadata>
```

</details>

<details>
<summary><b>Access Control - Lease</b></summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <!-- Lease configuration (temporary open access) -->
  <visibility>lease</visibility>
  <visibility_during_lease>open</visibility_during_lease>
  <lease_expiration_date>2026-06-30T00:00:00+00:00</lease_expiration_date>
  <visibility_after_lease>authenticated</visibility_after_lease>
</metadata>
```

</details>

<details>
<summary><b>Administrative Metadata</b></summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <!-- Admin Set (for workflow/policy) -->
  <admin_set_id>admin-set-123</admin_set_id>
  <!-- Or use 'default' for default admin set -->
  <admin_set_id>default</admin_set_id>
  
  <!-- Collection (for organization) -->
  <collection_id>collection-456</collection_id>
  
  <!-- Work type (alternative to header) -->
  <internal_resource>Monograph</internal_resource>
  
  <!-- Resource types (controlled vocabulary) -->
  <resource_type>Article</resource_type>
  <!-- Common types:
       Article, Audio, Book, Capstone Project, Conference Proceeding,
       Dataset, Dissertation, Image, Journal, Map or Cartographic Material,
       Masters Thesis, Part of Book, Poster, Presentation, Project,
       Report, Research Paper, Software or Program Code, Text, Video
  -->
</metadata>
```

</details>

### Work Types

<details>
<summary><b>Specifying Work Types</b></summary>

Work types can be specified via header or metadata:

**Method 1: Via Header**
```bash
--header 'Hyrax-Work-Model: Etd'
```

**Method 2: Via Metadata**
```xml
<internal_resource>EtdResource</internal_resource>
```

**Common Work Types:**
- `GenericWork` / `GenericWorkResource` (default)
- `Etd` / `EtdResource` (Electronic Thesis/Dissertation)
- `Monograph` / `MonographResource`
- `Image` / `ImageResource`
- `Article` / `ArticleResource`
- `Dataset` / `DatasetResource`

The system prioritizes Valkyrie resources (ending in "Resource") when available.

</details>

### Admin Sets vs Collections

<details>
<summary><b>Understanding Admin Sets and Collections</b></summary>

| Type | Purpose | How to Specify | Example |
|------|---------|----------------|---------|
| **AdminSet** | Controls workflow, permissions, and policies | URL path or `<admin_set_id>` | Thesis Admin Set, Open Access Set |
| **Collection** | User-created organizational groupings | `<collection_id>` in metadata | Physics Department, 2025 Conference |

**Using Default Admin Set:**
```bash
# Use 'default' keyword
--url https://demo.hykucommons.org/sword/v2/collections/default/works
```

**Using Specific Admin Set:**
```bash
# Use actual admin set ID
--url https://demo.hykucommons.org/sword/v2/collections/admin-set-123/works
```

**Adding to Collection:**
```xml
<!-- In metadata.xml -->
<collection_id>collection-789</collection_id>
```

**Note:** A work must belong to exactly one Admin Set but can belong to multiple Collections.

</details>

## Package Formats

<details>
<summary><b>SimpleZip Format</b></summary>

Basic ZIP containing files with optional metadata.

**Structure:**
```
package.zip
├── document.pdf
├── data.csv
├── image.jpg
└── metadata.xml (optional)
```

**Usage:**
```bash
--header 'Packaging: http://purl.org/net/sword/package/SimpleZip'
```

**Creating package:**
```bash
zip -r package.zip document.pdf data.csv image.jpg metadata.xml
```

</details>

<details>
<summary><b>BagIt Format</b></summary>

Standardized format for reliable digital content transfer.

**Structure:**
```
bagit.zip
├── bag-info.txt
├── bagit.txt
├── manifest-md5.txt
├── data/
│   ├── document.pdf
│   ├── dataset.csv
│   └── metadata/
│       └── metadata.xml
└── tagmanifest-md5.txt
```

**bag-info.txt example:**
```
Bag-Software-Agent: BagIt Python v1.8.1
Bagging-Date: 2025-09-19
Payload-Oxum: 4096.2
```

**bagit.txt:**
```
BagIt-Version: 1.0
Tag-File-Character-Encoding: UTF-8
```

**Usage:**
```bash
--header 'Packaging: http://purl.org/net/sword/package/BagIt'
```

**Creating BagIt package:**
```bash
# Using bagit-python
bagit create mydata/
zip -r bagit.zip mydata/
```

</details>

<details>
<summary><b>Binary Format</b></summary>

Single file upload without packaging.

**Usage:**
```bash
curl --request POST \
  --url https://demo.hykucommons.org/sword/v2/works/work-123/file_sets \
  --header 'Content-Disposition: attachment; filename=document.pdf' \
  --header 'Content-Type: application/pdf' \
  --header 'Packaging: http://purl.org/net/sword/package/Binary' \
  --header 'Api-key: example-key-12345' \
  --data-binary @document.pdf
```

**Supported file types:**
- Documents: PDF, Word, Text
- Images: JPEG, PNG, TIFF
- Data: CSV, Excel, JSON
- Media: MP4, MP3, WAV
- Any other binary format

</details>

## Error Handling

### Error Response Format

<details>
<summary><b>Standard Error Structure</b></summary>

```xml
<?xml version="1.0"?>
<error xmlns="http://purl.org/net/sword/error/">
  <title>Error Type</title>
  <summary>Detailed error message explaining what went wrong</summary>
  <sword:treatment>processing failed</sword:treatment>
  <generator uri="https://demo.hykucommons.org/" version="2.0"/>
</error>
```

</details>

### Error Types Reference

<details>
<summary><b>Complete Error Codes</b></summary>

| Error | IRI | HTTP Code | Description | Common Causes |
|-------|-----|-----------|-------------|---------------|
| **ErrorContent** | http://purl.org/net/sword/error/ErrorContent | 415 | Unsupported media type | Wrong Content-Type header, invalid file format |
| **ErrorChecksumMismatch** | http://purl.org/net/sword/error/ErrorChecksumMismatch | 412 | MD5 checksum mismatch | File corruption, incorrect MD5 calculation |
| **ErrorBadRequest** | http://purl.org/net/sword/error/ErrorBadRequest | 400 | Malformed request | Invalid XML, missing required fields |
| **TargetOwnerUnknown** | http://purl.org/net/sword/error/TargetOwnerUnknown | 403 | Unknown On-Behalf-Of user | User doesn't exist, typo in email |
| **MediationNotAllowed** | http://purl.org/net/sword/error/MediationNotAllowed | 412 | Mediation not permitted | Depositing for another user not allowed |
| **MethodNotAllowed** | http://purl.org/net/sword/error/MethodNotAllowed | 405 | HTTP method not supported | Using GET instead of POST |
| **MaxUploadSizeExceeded** | http://purl.org/net/sword/error/MaxUploadSizeExceeded | 413 | File too large | Exceeds configured upload limit |
| **ErrorUnprocessableEntity** | http://purl.org/net/sword/error/ErrorUnprocessableEntity | 422 | Cannot process entity | Invalid metadata values, constraint violations |

</details>

### Common Error Scenarios

<details>
<summary><b>Authentication Errors</b></summary>

**Invalid API Key:**
```
HTTP/1.1 403 Forbidden
Content-Type: text/plain

Invalid API key
```

**Missing API Key:**
```
HTTP/1.1 403 Forbidden
Content-Type: text/plain

API key required
```

</details>

<details>
<summary><b>Validation Errors</b></summary>

**Missing Required Field:**
```xml
<?xml version="1.0"?>
<error xmlns="http://purl.org/net/sword/error/">
  <title>Bad Request</title>
  <summary>Validation failed: Title can't be blank</summary>
</error>
```

**Invalid Work Type:**
```xml
<?xml version="1.0"?>
<error xmlns="http://purl.org/net/sword/error/">
  <title>Bad Request</title>
  <summary>Unknown work model: InvalidWorkType. Available types: GenericWork, Etd, Monograph, Image</summary>
</error>
```

**Invalid Admin Set:**
```xml
<?xml version="1.0"?>
<error xmlns="http://purl.org/net/sword/error/">
  <title>Bad Request</title>
  <summary>Admin set not found: invalid-admin-set-id</summary>
</error>
```

</details>

<details>
<summary><b>Package Errors</b></summary>

**Invalid BagIt Structure:**
```xml
<?xml version="1.0"?>
<error xmlns="http://purl.org/net/sword/error/">
  <title>Bad Request</title>
  <summary>BagIt validation failed: Missing required file bagit.txt</summary>
</error>
```

**Corrupt ZIP File:**
```xml
<?xml version="1.0"?>
<error xmlns="http://purl.org/net/sword/error/">
  <title>ErrorContent</title>
  <summary>Unable to extract package: ZIP file is corrupted</summary>
</error>
```

</details>

## Testing

### Test Suite

<details>
<summary><b>Running Tests</b></summary>

**Unit Tests:**
```bash
# Run all tests
bundle exec rspec

# Run specific test file
bundle exec rspec spec/lib/willow_sword/error_spec.rb

# Run with coverage
COVERAGE=true bundle exec rspec
```

**Request Specs with Docker:**
```bash
# Start test environment
docker compose up -d

# Wait for services to be ready
docker compose logs -f web

# Run request specs
bundle exec rspec spec/request/v2/

# Stop environment
docker compose down
```

**Docker Compose Configuration:**
```yaml
version: '3.8'
services:
  web:
    platform: linux/amd64  # For M1 Macs
    image: hyrax-test:latest
    ports:
      - "3000:3000"
    environment:
      - RAILS_ENV=test
      - DATABASE_URL=postgresql://user:pass@db:5432/hyrax_test
  db:
    image: postgres:13
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=hyrax_test
  solr:
    image: solr:8
    ports:
      - "8983:8983"
  redis:
    image: redis:6
    ports:
      - "6379:6379"
```

</details>

### Test Files and Examples

<details>
<summary><b>Sample Test Files</b></summary>

Download complete test package:
[[swordv2_test_files.zip](https://github.com/scientist-softserv/palni-palci/files/15228815/swordv2_test_files.zip)](https://github.com/scientist-softserv/palni-palci/files/15228815/swordv2_test_files.zip)

**Contents:**
- `metadata.xml` - Sample metadata files
- `testPackage.zip` - SimpleZip package
- `testPackageBagIt.zip` - BagIt package
- `sample-file.pdf` - Test PDF
- Various metadata configurations for different scenarios

</details>

### Manual Testing Examples

<details>
<summary><b>Quick Test Commands</b></summary>

**1. Test Authentication:**
```bash
# Should return 403
curl -i https://localhost:3000/sword/v2/service_document

# Should return 200
curl -i --header 'Api-key: test-key' \
     https://localhost:3000/sword/v2/service_document
```

**2. Create Test Work:**
```bash
# Create metadata file
cat > test_metadata.xml <<EOF
<?xml version="1.0"?>
<metadata>
  <title>Test Work</title>
  <creator>Test User</creator>
  <description>Testing SWORD deposit</description>
  <visibility>open</visibility>
</metadata>
EOF

# Deposit
curl -i --request POST \
     --header 'Api-key: test-key' \
     --header 'Content-Type: application/xml' \
     -F metadata=@test_metadata.xml \
     https://localhost:3000/sword/v2/collections/default/works
```

**3. Add File to Work:**
```bash
# Create test file
echo "Test content" > test.txt

# Add to work (use work ID from previous response)
curl -i --request POST \
     --header 'Api-key: test-key' \
     --header 'Content-Disposition: attachment; filename=test.txt' \
     --header 'Content-Type: text/plain' \
     --data-binary @test.txt \
     https://localhost:3000/sword/v2/works/{work-id}/file_sets
```

</details>

## Troubleshooting

<details>
<summary><b>Common Issues and Solutions</b></summary>

### Platform Errors with Docker

**Issue:** Platform compatibility errors on Apple Silicon
```yaml
# Add to docker-compose.yml
services:
  web:
    platform: linux/amd64
```

### Debugging Failed Deposits

**Enable verbose curl output:**
```bash
curl -v --header 'Api-key: test-key' ...
```

**Check Rails logs:**
```bash
tail -f log/development.log
```

**Rails console debugging:**
```ruby
# Find recent works
works = Hyrax.query_service.find_all_of_model(model: Hyrax::Work)
works.last

# Check admin sets
admin_sets = Hyrax.query_service.find_all_of_model(model: Hyrax::AdministrativeSet)
admin_sets.map { |as| [as.id, as.title] }

# Debug specific work
work = Hyrax.query_service.find_by(id: 'work-123')
work.errors.full_messages
```

### API Key Issues

**Generate new key:**
```ruby
user = User.find_by_email('user@example.com')
user.api_key = SecureRandom.uuid
user.save!
puts "New API key: #{user.api_key}"
```

**Verify key exists:**
```ruby
User.where.not(api_key: nil).pluck(:email, :api_key)
```

### File Upload Problems

**Check file size limits:**
```ruby
# In Rails console
WillowSword.config.max_upload_size
```

**Verify MIME type support:**
```ruby
# Check allowed types
work = Hyrax.query_service.find_by(id: 'work-id')
work.class.valid_child_concerns
```

</details>

## Migration from ActiveFedora

<details>
<summary><b>Valkyrie Migration Notes</b></summary>

This fork requires Valkyrie resources. Key changes:

### Resource Classes
```ruby
# Old (ActiveFedora)
work = Monograph.find('work-123')

# New (Valkyrie)
work = Hyrax.query_service.find_by(id: 'work-123')
```

### Persistence
```ruby
# Old
work.save

# New
Hyrax.persister.save(resource: work)
Hyrax.index_adapter.save(resource: work)
```

### Queries
```ruby
# Old
Collection.where(depositor: 'user@example.com')

# New
Hyrax.query_service.find_all_of_model(model: Hyrax::Collection)
  .select { |c| c.depositor == 'user@example.com' }
```

### Work Types
Always use Valkyrie resource names:
- Use `MonographResource` not `Monograph`
- Use `EtdResource` not `Etd`
- Use `GenericWorkResource` not `GenericWork`

</details>

## Support

- **GitHub Issues**: https://github.com/notch8/willow_sword/issues
- **Original Documentation**: https://github.com/CottageLabs/willow_sword/wiki
- **SWORD V2 Specification**: http://swordapp.org/sword-v2/

## License

This gem is available as open source under the terms of the [[MIT License](http://opensource.org/licenses/MIT)](http://opensource.org/licenses/MIT).

## Acknowledgments

Based on the original WillowSword gem by Cottage Labs. This fork modernizes the gem for Valkyrie-based Hyrax implementations.