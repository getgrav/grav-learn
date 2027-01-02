---
title: Configuration
page-toc:
  active: true
taxonomy:
    category: docs
twig_first: true
---
# Configuration

All Grav configuration files are written in [YAML syntax](/2/advanced/yaml) with a `.yaml` file extension.  YAML is very intuitive which makes it very easy to both read and write, however, you can check out the [YAML page in the Advanced chapter](/2/advanced/yaml) to get a complete understanding of the syntax available.

> [!NOTE]
> **TIP:** See [Security > Configuration](/2/security/configuration) for a quick guide how to secure and optimize your production site.

## System Configuration

Grav focuses on making things as easy as possible for the user, and the same goes for configuration.  Grav comes with some sensible default options, and these are contained in a file that resides in the `system/config/system.yaml` file.

However, **you should never change this file**, instead any configuration changes you need to make should be stored in a file called `user/config/system.yaml`.  Any setting in this file with the same structure and naming will override the setting provided in the default system configuration file.

> [!TIP]
> Generally speaking you should **NEVER** change anything in the `system/` folder.  All things the user does (creating content, installing plugins, editing configuration, etc.) should be done in the `user/` folder.  This way it allows simpler upgrading and also keeps your changes all in one location for backing up, synchronizing, etc.

Here are the variables found in the default `system/config/system.yaml` file:

### Basic Options

[codesh=yaml line-numbers="true"]
absolute_urls: false
timezone: ''
default_locale:
param_sep: ':'
wrapped_site: false
reverse_proxy_setup: false
force_ssl: false
force_lowercase_urls: true
custom_base_url: ''
username_regex: '^[a-z0-9_-]{3,16}$'
pwd_regex: '(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}'
intl_enabled: true
http_x_forwarded:
  protocol: true
  host: false
  port: true
  ip: true
[/codesh]

These configuration options do not appear within their own child sections. They're general options that affect the way the site operates, its timezone, and base URL.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **absolute_urls:** | Absolute or relative URLs for `base_url` |
| **timezone:** | Valid values can be found [here](https://php.net/manual/en/timezones.php) |
| **default_locale:** | Default locale (defaults to system) |
| **param_sep:** | This is used for Grav parameters in the URL.  Don't change this unless you know what you are doing.  Grav automatically sets this to `;` for users running Apache web server on Windows |
| **wrapped_site:** | For themes/plugins to know if Grav is wrapped by another platform. Can be `true` or `false` |
| **reverse_proxy_setup:** | Running in a reverse proxy scenario with different webserver ports than proxy. Can be `true` or `false` |
| **force_ssl:** | If enabled, Grav forces to be accessed via HTTPS (NOTE: Not an ideal solution). Can be `true` or `false` |
| **force_lowercase_urls:** |If you want to support mixed cased URLs set this to `false` |
| **custom_base_url:** | Manually set the base_url here |
| **username_regex:** | Only lowercase chars, digits, dashes, underscores. 3 - 16 chars |
| **pwd_regex:** | At least one number, one uppercase and lowercase letter, and be at least 8+ chars |
| **intl_enabled:** | Special logic for PHP International Extension (mod_intl) |
| **http_x_forwarded:** | Configuration options for the various HTTP_X_FORWARD headers (**Grav 1.7.0+**) |
[/div]

### Languages

[codesh=yaml line-numbers="true"]
languages:
  supported: []
  default_lang:
  include_default_lang: true
  include_default_lang_file_extension: true
  pages_fallback_only: false
  translations: true
  translations_fallback: true
  session_store_active: false
  http_accept_language: false
  override_locale: false
  content_fallback: {}
[/codesh]

The **Languages** area of the file establishes the site's language settings. This includes which language(s) are supported, designation of the default language in the URLs, and translations. Here is the breakdown for the **Languages** area of the system configuration file:

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **supported:** | List of languages supported. eg: `[en, fr, de]` |
| **default_lang:** | Default is the first supported language. Must be one of the supported languages |
| **include_default_lang:** | Include the default lang prefix in all URLs. Can be `true` or `false` |
| **include_default_lang_file_extension:** | If enabled, saving a page will prepend the default language to the file extension (eg. `.en.md`). Disable it to keep the default language using `.md` file extension. Can be `true` or `false` (**Grav 1.7.0+**) |
| **pages_fallback_only:** | Only fallback to find page content through supported languages. Can be `true` or `false` |
| **translations:** | Enable translations by default. Can be `true` or `false` |
| **translations_fallback:** | Fallback through supported translations if active lang doesn't exist. Can be `true` or `false` |
| **session_store_active:** | Store active language in session. Can be `true` or `false` |
| **http_accept_language:** | Attempt to set the language based on http_accept_language header in the browser. Can be `true` or `false` |
| **override_locale:** | Override the default or system locale with language specific one. Can be `true` or `false` |
| **content_fallback:** | By default if the content isn't translated, Grav will display the content in the default language. Use this setting to override that behavior per language basis. (**Grav 1.7.0+**) |
[/div]

### Home

[codesh=yaml line-numbers="true"]
home:
  alias: '/home'
  hide_in_urls: false
[/codesh]

The **Home** section is where you set the default route to the site's homepage. You can also choose to hide the home route in URLs.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **alias:** | Default path for home, ie: `/home` or `/` |
| **hide_in_urls:** | Hide the home route in URLs. Can be `true` or `false` |
[/div]

### Pages

[codesh=yaml line-numbers="true"]
pages:
  type: regular
  theme: quark
  order:
    by: default
    dir: asc
  sorted_scan: true
  list:
    count: 20
  dateformat:
    default:
    short: 'jS M Y'
    long: 'F jS \a\t g:ia'
  publish_dates: true
  cascade_unpublish: false
  process:
    markdown: true
    twig: false
  twig_first: false
  never_cache_twig: false
  events:
    page: true
    twig: true
  markdown:
    extra: false
    auto_line_breaks: false
    auto_url_links: false
    escape_markup: false
    special_chars:
      '>': 'gt'
      '<': 'lt'
    valid_link_attributes:
      - rel
      - target
      - id
      - class
      - classes
  types: [html,htm,xml,txt,json,rss,atom]
  markdown_output:
    enabled: true
    frontmatter: true
    links: true
    max_links: 100
    absolute_urls: true
    token_header: true
  append_url_extension: ''
  expires: 604800
  cache_control:
  last_modified: false
  etag: false
  vary_accept_encoding: false
  redirect_default_route: false
  redirect_default_code: 302
  redirect_trailing_slash: true
  ignore_files: [.DS_Store]
  ignore_folders: [.git, .idea]
  ignore_hidden: true
  hide_empty_folders: false
  url_taxonomy_filters: true
  frontmatter:
    process_twig: false
    ignore_fields: ['form','forms']
[/codesh]

The **Pages** section of the `system/config/system.yaml` file is where you set a lot of the main theme-related settings. For example, this is where you set the theme used to render the site, page ordering, twig and markdown processing defaults, and more. This is where most of the decisions that affect the way your pages are rendered are made.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **type:** | Experimental setting to enable **Flex Pages** in frontend. Use `flex` to enable, `regular` otherwise. This defaults to `regular` (**Grav 1.7+**) |
| **theme:** | This is where you set the default theme. This defaults to `quark` |
| **order:** | |
| ... **by:** | Order pages by `default`, `alpha` or `date` |
| ... **dir:** | Default ordering direction, `asc` or `desc` |
| **sorted_scan:** | Read page folders by name, so category and tag listings, and pages that claim the same URL, come out the same on every server. Set to `false` to use the order of the server's file system, as Grav did before. Can be set `true` or `false`. Grav 2.2.52+ |
| **list:** | |
| ... **count:** | Default item count per page |
| **dateformat:** | |
| ... **default:** | The default date format Grav expects in the `date: ` field |
| ... **short:** | Short date format. Example: `'jS M Y'` |
| ... **long:** | Long date format. Example: `'F jS \a\t g:ia'` |
| **publish_dates:** | Automatically publish/unpublish based on dates. Can be set `true` or `false` |
| **cascade_unpublish:** | When a page is unpublished, by `published: false` or by its `publish_date` / `unpublish_date`, unpublish every page below it too. The pages below keep their own `published` value and are back as they were once the parent is published again. A page can override this with a `cascade_unpublish: true` or `false` header. Can be set `true` or `false`. Grav 2.2.29+ |
| **process:** | |
| ... **markdown:** | Enable or disable the processing of markdown on the front end. Can be set `true` or `false` |
| ... **twig:** | Enable or disable the processing of twig on the front end. Can be set `true` or `false`. **Grav 2.0:** Twig in page **content** is also gated by a security switch and runs inside a sandbox; this `process.twig` flag alone is no longer enough to render content Twig. See [Twig in Content](/2/content/twig-in-content) |
| **twig_first:** | Process Twig before markdown when processing both on a page. Can be set `true` or `false` |
| **never_cache_twig:** | Enabling this will allow you to add a processing logic that can change dynamically on each page load, rather than caching the results and storing it for each page load. This can be enabled/disabled site-wide in the **system.yaml**, or on a specific page. Can be set `true` or `false` |
| **events:** | |
| ... **page:** | Enable page-level events. Can be set `true` or `false` |
| ... **twig:** | Enable Twig-level events. Can be set `true` or `false` |
| **markdown:** | |
| ... **extra:** | Enable support for Markdown Extra support (GitHub-flavored Markdown (GFM) by default). Can be set `true` or `false` |
| ... **auto_line_breaks:** | Enable automatic line breaks. Can be set `true` or `false` |
| ... **auto_url_links:** | Enable automatic HTML links. Can be set `true` or `false` |
| ... **escape_markup:** | Escape markup tags into entities. Can be set `true` or `false` |
| ... **special_chars:** | List of special characters to automatically convert to entities. Each character consumes a line below this variable. Example: `'>': 'gt'` |
| ... **valid_link_attributes:** | Valid attributes to pass through via markdown links (**Grav 1.7+**) |
| **types:** | List of valid page types. For example: `[txt,xml,html,htm,json,rss,atom]` |
| **markdown_output:** | Serve any page as Markdown for AI agents, at `<route>.md` or on `Accept: text/markdown`. See [Markdown for AI Agents](/2/content/markdown-output) (**Grav 2.1+**) |
| ... **enabled:** | Turn the feature on. Can be set `true` or `false` |
| ... **frontmatter:** | Open each document with a YAML block of title, URL, date, description and taxonomy |
| ... **links:** | Close each document with links to the parent, neighbouring and child pages |
| ... **max_links:** | Most child pages listed in that section. `0` lists them all |
| ... **absolute_urls:** | Turn root-relative links and images into absolute URLs |
| ... **token_header:** | Send an `X-Markdown-Tokens` header with an estimated token count |
| **append_url_extension:** | Append page's extension in Page URLs (e.g. `.html` results in **/path/page.html**) |
| **expires:** | Page expires time in seconds (604800 seconds = 7 days) (`no cache` is also possible) |
| **cache_control:** | Can be blank for no setting, or a [valid](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) `cache-control` text value |
| **last_modified:** | Set the last modified date header based on file modification timestamp. Can be set `true` or `false` |
| **etag:** | Set the etag header tag. Can be set to `true` or `false` |
| **vary_accept_encoding:** | Add `Vary: Accept-Encoding` header. Can be set to `true` or `false` |
| **redirect_default_route:** | Automatically redirect to a page's default route. Can be set to `true` or `false` |
| **redirect_default_code:** | Default code to use for redirects. For example: `302` |
| **redirect_trailing_slash:** | Handle automatically or 302 redirect a trailing / URL |
| **ignore_files:** | Files to ignore in Pages. Example: `[.DS_Store] ` |
| **ignore_folders:** | Folders to ignore in Pages. Example: `[.git, .idea]` |
| **ignore_hidden:** | Ignore all Hidden files and folders. Can be set to `true` or `false` |
| **hide_empty_folders:** | If folder has no .md file, should it be hidden. Can be set to `true` or `false` |
| **url_taxonomy_filters:** | Enable auto-magic URL-based taxonomy filters for page collections. Can be set to `true` or `false` |
| **frontmatter:** | |
| ... **process_twig:** | Should the frontmatter be processed to replace Twig variables? Can be set to `true` or `false`. Frontmatter Twig runs once, when Grav builds its page cache, not on every request, so a value that depends on the visitor or the request (a query parameter, the signed-in user) keeps whatever the first request had until the cache is rebuilt. Use it only for values that are the same for every visitor. |
| ... **ignore_fields:** | Fields that might contain Twig variables and should not be processed. Example: `['form','forms']` |
[/div]

### Cache

[codesh=yaml line-numbers="true"]
cache:
  enabled: true
  check:
    method: file
  driver: auto
  prefix: 'g'
  purge_at: '0 4 * * *'
  clear_at: '0 3 * * *'
  clear_job_type: 'standard'
  clear_images_by_default: false
  cli_compatibility: false
  lifetime: 604800
  gzip: false
  allow_webserver_gzip: false
  redis:
    socket: false
    password:
    database:
[/codesh]

The **Cache** section is where you can configure the site's caching settings. You can enable, disable, choose the method, and more.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **enabled:** | Set to `true` to enable caching. Can be set to `true` or `false` |
| **check:** | |
| ... **method:** | Method to check for updates in pages. Options: `file`, `folder`, `hash` and `none`. [more details](/2/advanced/performance-and-caching#grav-core-caching) |
| **driver:** | Select a cache driver. Options are: `auto`, `file`, `apcu`, `redis`, `memcache`, and `wincache` |
| **prefix:** | Cache prefix string (prevents cache conflicts). Example: `g` |
| **purge_at:** | Scheduler: How often to purge old cache using cron `at` syntax |
| **clear_at:** | Scheduler: How often to clear the cache using cron `at` syntax |
| **clear_job_type:** | Type to clear when processing the scheduled clear job. Options: `standard` \| `all` |
| **clear_images_by_default:** | By default grav does not include processed images when cache clears, this can be enabled by setting this to `true` |
| **cli_compatibility:** | Ensures only non-volatile drivers are used (file, redis, memcache, etc.) |
| **lifetime:** | Lifetime of cached data in seconds (`0` = infinite). `604800` is 7 days |
| **gzip:** | GZip compress the page output. Can be set to `true` or `false` |
| **allow_webserver_gzip:** | This option will change the header to `Content-Encoding: identity` allowing gzip to be more reliably set by the webserver although this usually breaks the out-of-process `onShutDown()` capability.  The event will still run, but it won't be out of process, and may hold up the page until the event is complete |
| **redis:** | |
| **... socket:** | The path to the redis socket file |
| **... password:** | Optional password |
| **... database:** | Optional database ID |
[/div]

### Twig

[codesh=yaml line-numbers="true"]
twig:
  cache: true
  debug: true
  auto_reload: true
  autoescape: false
  undefined_functions: true
  undefined_filters: true
  umask_fix: false
[/codesh]

The **Twig** section gives you a quick set of tools with which to configure Twig on your site for debugging, caching, and optimization.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **cache:** | Set to `true` to enable Twig caching. Can be set to `true` or `false` |
| **debug:** | Enable Twig debug. Can be set to `true` or `false` |
| **auto_reload:** | Refresh cache on changes. Can be set to `true` or `false` |
| **autoescape:** | Autoescape Twig vars. Can be set to `true` or `false` |
| **undefined_functions:** | Allow undefined functions. Can be set to `true` or `false` |
| **undefined_filters:** | Allow undefined filters. Can be set to `true` or `false` |
| **umask_fix:** | By default Twig creates cached files as 755, fix switches this to 775. Can be set to `true` or `false` |
[/div]

### Assets

[codesh=yaml line-numbers="true"]
assets:
  css_pipeline: false
  css_pipeline_include_externals: true
  css_pipeline_before_excludes: true
  css_minify: true
  css_minify_windows: false
  css_rewrite: true
  js_pipeline: false
  js_pipeline_include_externals: true
  js_pipeline_before_excludes: true
  js_module_pipeline: false
  js_module_pipeline_include_externals: true
  js_module_pipeline_before_excludes: true
  js_minify: true
  enable_asset_timestamp: false
  enable_asset_sri: false
  collections:
    jquery: system://assets/jquery/jquery-2.x.min.js
[/codesh]

The **Assets** section enables you to configure options related to the Assets Manager (JS, CSS).

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **css_pipeline:** | The CSS pipeline is the unification of multiple CSS resources into one file. Can be set to `true` or `false` |
| **css_pipeline_include_externals:** | Include external URLs in the pipeline by default. Can be set to `true` or `false` |
| **css_pipeline_before_excludes:** | Render the pipeline before any excluded files. Can be set to `true` or `false` |
| **css_minify:** | Minify the CSS during pipelining. Can be set to `true` or `false` |
| **css_minify_windows:** | Minify Override for Windows platforms. `false` by default due to ThreadStackSize. Can be set to `true` or `false` |
| **css_rewrite:** | Rewrite any CSS relative URLs during pipelining. Can be set to `true` or `false` |
| **js_pipeline:** | The JS pipeline is the unification of multiple JS resources into one file. Can be set to `true` or `false` |
| **js_pipeline_include_externals:** | Include external URLs in the pipeline by default. Can be set to `true` or `false` |
| **js_pipeline_before_excludes:** | Render the pipeline before any excluded files. Can be set to `true` or `false` |
| **js_module_pipeline** | The JS Module pipeline is the unification of multiple JS Module resources into one file. Can be set to `true` or `false` |
| **js_module_pipeline_include_externals** | Include external URLs in the pipeline by default. Can be set to `true` or `false` |
| **js_module_pipeline_before_excludes** | Render the pipeline before any excluded files. Can be set to `true` or `false` |
| **js_minify:** | Minify the JS during pipelining. Can be set to `true` or `false` |
| **enable_asset_timestamp:** | Enable asset timestamps. Can be set to `true` or `false` |
| **enable_asset_sri:** | Enable asset SRI. Can be set to `true` or `false` |
| **collections:** | This contains collections, designated as sub-items. For example: `jquery: system://assets/jquery/jquery-3.x.min.js`. [Read more about this](/2/themes/asset-manager#collections-and-attributes) |
[/div]

### Errors

[codesh=yaml line-numbers="true"]
errors:
  display: 0
  log: true
[/codesh]

The **Errors** section determines how Grav handles error display and logging.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **display:** | Determines how errors are displayed. Enter either `1` for the full backtrace, `0` for Simple Error, or `-1` for System Error |
| **log:** | Log errors to `/logs` folder. Can be set to `true` or `false` |
[/div]

### Log

[codesh=yaml line-numbers="true"]
log:
  handler: file
  syslog:
    facility: local6
[/codesh]

The **Log** section allows you to configure alternate logging capabilities for Grav.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **handler:** | Log handler. Currently supported: `file` \| `syslog` |
| **syslog:** | |
| ... **facility:** | Syslog facilities output |
[/div]

### Debugger

[codesh=yaml line-numbers="true"]
debugger:
  enabled: false
  provider: clockwork
  censored: false
  token: ''
  shutdown:
    close_connection: true
[/codesh]

The **Debugger** section gives you the ability to activate Grav's debugger. A useful tool during development.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **enabled:** | Enable Grav debugger and following settings. Can be set to `true` or `false` |
| **provider:** | Debugger provider: Can be set to `debugbar` or `clockwork` (**Grav 1.7+**) |
| **censored:** | Censor potentially sensitive information (POST parameters, cookies, files, configuration and most array/object data in log messages). Can be set to `true` or `false` (**Grav 1.7+**) |
| **token:** | Shared secret a remote client must send to read `/__clockwork/` profiler data. Empty means the data can only be read from the server itself. See [Debugging](/2/advanced/debugging#reading-profiler-data-from-a-remote-site) (**Grav 2.0.22+**) |
| **shutdown:** | |
| ... **close_connection:** | Close the connection before calling `onShutdown()`. `false` for debugging |
[/div]

### Images

[codesh=yaml line-numbers="true"]
images:
  default_image_quality: 85
  cache_all: false
  cache_perms: '0755'
  debug: false
  auto_fix_orientation: false
  seofriendly: false
  cls:
    auto_sizes: false
    aspect_ratio: false
    retina_scale: 1
  defaults:
    loading: auto
[/codesh]

The **Images** section gives you the ability to set the default image quality images are resampled to, as well as to control image caching and debugging features.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **default_image_quality:** | Default image quality to use when resampling images. For example: `85` = 85% |
| **cache_all:** | Cache all images by default. Can be set to `true` or `false` |
| **cache_perms:** | **Must be in quotes!** Default cache folder perms. Usually `'0755'` or `'0775'` |
| **debug:** | Show an overlay over images indicating the pixel depth of the image when working with retina, for example. Can be set to `true` or `false` |
| **auto_fix_orientation:** | Try to automatically fix images uploaded with non-standard rotation |
| **seofriendly:** | SEO-friendly processed image names |
| **cls:** | Cumulative Layout Shift. [More details](https://web.dev/optimize-cls/) |
| **... auto_sizes:** | Automatically add height/width to image |
| **... aspect_ratio:** | Reserve space with aspect ratio style |
| **... retina_scale:** | Scale to adjust auto-sizes for better handling of HiDPI resolutions |
| **defaults:** | (**Grav 1.7+**) |
| **... loading:** | Let browser pick: `auto`, `lazy` or `eager` (**Grav 1.7+**) |
[/div]


### Media

[codesh=yaml line-numbers="true"]
media:
  enable_media_timestamp: false
  unsupported_inline_types: []
  allowed_fallback_types: []
  auto_metadata_exif: false
[/codesh]

The **Media** section handles the configuration options for settings related to the handling of media files. This includes timestamp display, upload size, and more.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **enable_media_timestamp:** | Enable media timetsamps |
| **unsupported_inline_types:** | Array of supported media types to try to display inline. These file types are placed within `[]` brackets |
| **allowed_fallback_types:** | Array of allowed media types of files found if accessed via Page route. These file types are placed within `[]` brackets |
| **auto_metadata_exif:** | Automatically create metadata files from Exif data where possible |
[/div]

### Session

[codesh=yaml line-numbers="true"]
session:
  enabled: true
  initialize: true
  timeout: 1800
  name: grav-site
  uniqueness: path
  secure: false
  httponly: true
  samesite: Lax
  split: true
  domain:
  path:
[/codesh]

These options determine session properties for your site.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **enabled:** | Enable Session support. Can be set to `true` or `false` |
| **initialize:** | Initialize session from Grav (if `false`, plugin needs to start the session) |
| **timeout:** | Timeout in seconds. For example: `1800` |
| **name:** | Name prefix of the session cookie. Use alphanumeric, dashes or underscores only. Do not use dots in the session name. For example: `grav-site` |
| **uniqueness:** | Should sessions be `path` based or `security.salt` based |
| **secure:** | Set session secure. If `true`, indicates that communication for this cookie must be over an encrypted transmission. Enable this only on sites that run exclusively on HTTPS. Can be set to `true` or `false` |
| **httponly:** | Set session HTTP only. If `true`, indicates that cookies should be used only over HTTP, and JavaScript modification is not allowed. Can be set to `true` or `false` |
| **samesite:** | Set session SameSite. Possible values are Lax, Strict and None. See [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) |
| **domain:** | The session domain to be used in the responses. Use only if you you rewrite the site domain for example in a Docker Container. |
| **path:** | The session path to be used in the responses. Use only if you you rewrite the site subfolder for example in a Docker Container. |
[/div]

### GPM

[codesh=yaml line-numbers="true"]
gpm:
  releases: stable
  proxy_url:
  method: 'auto'
  verify_peer: true
  official_gpm_only: true
[/codesh]

Options in the **GPM** section control Grav's GPM (Grav Package Manager). For example, you can restrict GPM to using official sources and select the method GPM uses to retrieve packages. You can also choose between stable and testing releases, as well as set up a proxy URL.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **releases:** | Set to either `stable` or `testing` to determine if you want to update to the latest stable or testing build |
| **proxy_url:** | Configure a manual proxy URL for GPM. For example: `127.0.0.1:3128` |
| **method:** | Either `'curl'`, `'fopen'` or `'auto'`. `'auto'` will try fopen first and if not available cURL |
| **verify_peer:** | On some systems (Windows mostly) GPM is unable to connect because the SSL certificate cannot be verified. Disabling this setting might help |
| **official_gpm_only:** | By default GPM direct-install will only allow URLs via the official GPM proxy to ensure security, disable this to allow other sources |
[/div]

### Accounts

[codesh=yaml line-numbers="true"]
accounts:
  type: regular
  storage: file
[/codesh]

Accounts settings allows you to try out the new experimental Flex Users.  This basically means that Users are stored as Flex objects allowing more power and performance.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **type:** | Account type: `regular` or `flex` |
| **storage:** | Flex storage type: `file` or `folder` |
[/div]

### Flex

[codesh=yaml line-numbers="true"]
flex:
  cache:
    index:
      enabled: true
      lifetime: 60
    object:
      enabled: true
      lifetime: 600
    render:
      enabled: true
      lifetime: 600
[/codesh]

Flex Objects cache configuration settings are new in **Grav 1.7**. These are default settings for all Flex types, but they can be overridden for each `Flex Directory`.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **cache:** | (**Grav 1.7+**) |
| **... index:** | (**Grav 1.7+**) |
| **... ... enabled:** | Set to true to enable Flex index caching. Is used to cache timestamps in files (**Grav 1.7+**) |
| **... ... lifetime:** | Lifetime of cached index in seconds (0 = infinite) (**Grav 1.7+**) |
| **... object:** | (**Grav 1.7+**) |
| **... ... enabled:** | Set to true to enable Flex object caching. Is used to cache object data (**Grav 1.7+**) |
| **... ... lifetime:** | Lifetime of cached objects in seconds (0 = infinite) (**Grav 1.7+**) |
| **... render:** | (**Grav 1.7+**) |
| **... ... enabled:** | Set to true to enable Flex render caching. Is used to cache rendered output (**Grav 1.7+**) |
| **... ... lifetime:** | Lifetime of cached HTML in seconds (0 = infinite) (**Grav 1.7+**) |
[/div]

### Strict Mode

[codesh=yaml line-numbers="true"]
strict_mode:
  yaml_compat: true
  twig_compat: true
  blueprint_compat: false
[/codesh]

Strict mode allows for a cleaner migration to future versions of Grav by moving to the newer versions of YAML and Twig processors.  These may not be compatible with all 3rd party extensions.

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **yaml_compat:** | Enables YAML backwards compatibility |
| **twig_compat:** | Enables deprecated Twig autoescape setting |
| **blueprint_compat:** | Enables backward compatible strict support for blueprints |
[/div]

> [!CAUTION]
> You do not need to copy the **entire** configuration file to override it, you can override as little or as much as you like.  Just ensure you have the **exact same naming structure** for the particular setting you want to override.

## Site Configuration

As well as the `system.yaml` file, Grav also provides a default `site.yaml` configuration file that is used to set some front-end specific configuration such as author name, author email, as well as some key taxonomy settings.  You can override these in the same way as you would the system.yaml by providing your own configuration file in `user/config/site.yaml`. You can also use this file to put in arbitrary configuration options that you may want to reference from your content or templates.

The default `system/config/site.yaml` file that ships with Grav looks something like this:

[codesh=yaml line-numbers="true"]
title: Grav                                 # Name of the site
default_lang: en                            # Default language for site (potentially used by theme)

author:
  name: John Appleseed                      # Default author name
  email: 'john@example.com'                 # Default author email

taxonomies: [category,tag]                  # Arbitrary list of taxonomy types

metadata:
  description: 'My Grav Site'               # Site description

summary:
  enabled: true                             # enable or disable summary of page
  format: short                             # long = summary delimiter will be ignored; short = use the first occurrence of delimiter or size
  size: 300                                 # Maximum length of summary (characters)
  delimiter: ===                            # The summary delimiter

redirects:
#  '/redirect-test': '/'                    # Redirect test goes to home page
#  '/old/(.*)': '/new/$1'                   # Would redirect /old/my-page to /new/my-page

routes:
#  '/something/else': '/blog/sample-3'      # Alias for /blog/sample-3
#  '/new/(.*)': '/blog/$1'                  # Regex any /new/my-page URL to /blog/my-page Route

blog:
  route: '/blog'                            # Custom value added (accessible via site.blog.route)

#menu:                                      # Menu Example
#    - text: Source
#      icon: github
#      url: https://github.com/getgrav/grav
#    - icon: twitter
#      url: http://twitter.com/getgrav
[/codesh]

Let's break down the elements of this sample file:

[div class="table-keycol"]
| Property | Description |
| -------- | ----------- |
| **title:** | The title is a simple string variable that can be referenced whenever you want to display the name of this site |
| **author:** | |
| ... **name:** | The name of the author of the site, that can be referenced whenever you need it |
| ... **email:** | A default email for use in your site |
| **taxonomies:** | An arbitrary list of high-level types that you can use to organize your content.  You can assign content to specific taxonomy types, for example, categories or tags. Feel free to edit, or add your own |
| **metadata:** | Set default metadata for all your pages, see the [content page headers](/2/content/headers) section for more details |
| **summary:** | |
| ... **size:** | A variable to override the default number of characters that can be used to set the summary size when displaying a portion of content |
| **routes:** | This is a basic map that can provide simple URL alias capabilities in Grav.  If you browse to `/something/else` you will actually be sent to `/blog/sample-3`. Feel free to edit, or add your own as needed. **Regex Replacements** (`(.*) - $1`) are now supported at the end of route aliases.  You should put these at the bottom of the list for optimal performance |
| **(custom options)** | You can create any option you like in this file and a good example is the `blog: route: '/blog'` option that is accessible in your Twig templates with `site.blog.route` |
[/div]

> [!CAUTION]
> For most people, the most important element of this file is the `Taxonomy` list.  The taxonomies in this list **must** be defined here if you wish to use them in your content.

## Security

For increased security there is `system/config/security.yaml` file that sets some sensible defaults and is used by the Admin plugin when **Saving** content, as well in the new **Reports** section of **Tools**.

The default configuration looks like this:

[codesh=yaml line-numbers="true"]
xss_whitelist: [admin.super]
xss_enabled:
    on_events: true
    invalid_protocols: true
    moz_binding: true
    html_inline_styles: true
    dangerous_tags: true
xss_invalid_protocols:
    - javascript
    - livescript
    - vbscript
    - mocha
    - feed
    - data
xss_dangerous_tags:
    - applet
    - meta
    - xml
    - blink
    - link
    - style
    - script
    - embed
    - object
    - iframe
    - frame
    - frameset
    - ilayer
    - layer
    - bgsound
    - title
    - base
uploads_dangerous_extensions:
    - php
    - php2
    - php3
    - php4
    - php5
    - php7
    - php8
    - phar
    - phtml
    - pht
    - phtm
    - phps
    - html
    - htm
    - shtml
    - shtm
    - xhtml
    - xht
    - js
    - exe
    - md
    - yaml
    - yml
    - json
    - twig
    - ini
    - svgz
sanitize_svg: true
[/codesh]

If you wish to make any changes to these settings, you should copy this file to `user/config/security.yaml` and make edits there.

Grav checks every dot-separated part of an uploaded file's name against `uploads_dangerous_extensions`, not just the last one, so `photo.php.jpg` is refused. The PHP extensions (`php`, `php2` to `php8`, `phar`, `phtml`, `pht`, `phtm` and `phps`) are always refused, even if you remove them from your own copy of the list.

## Other Configuration Settings and Files

User configuration is completely optional. You can override as little or as much of the default settings as you need. This applies to both the system, site, and any plugin configurations in your site.

You are also not limited to the `user/config/system.yaml` or the `user/config/site.yaml` files as described above. You can create any arbitrary `.yaml` configuration file in the `user/config` folder you wish and it will get picked up by Grav automatically.

As an example if the new configuration file is named `user/config/data.yaml` and a yaml variable in this file is called count:

```
count: 39
```

The variable would be accessed in your Twig template by using the following syntax:

```
{{ config.data.count }}
```

It would also be accessible via PHP from any plugin with the code:

```
$count_var = Grav::instance()['config']->get('data.count');
```

> [!WARNING]
> You can also provide a custom blueprint to make your custom file editable in the admin. Check out the relevant [recipe in the Admin Cookbook section](/2/cookbook/admin-recipes#add-a-custom-yaml-file).

### Config Variable Namespacing

Paths to the configuration files will be used as a **namespace** for your configuration options.

Alternatively, you can put all the options into one file and use YAML structures to specify the hierarchy for your configuration options. This namespacing is built from a combination of the **path + filename + option name**.

For example: An option such as `author: Frank Smith` in file `plugins/myplugin.yaml` could be accessible via: `plugins.myplugin.author`. However, you could also have a `plugins.yaml` file and in that file have an option name called `myplugin: author: Frank Smith` and it would still be reachable by the same `plugins.myplugin.author` namespace.

Some example configuration files could be structured:

[div class="table-keycol"]
| File | Description |
| -------- | ----------- |
| **user/config/system.yaml**           | Global system configuration file                  |
| **user/config/site.yaml**             | A site-specific configuration file                |
| **user/config/plugins/myplugin.yaml** | Individual configuration file for myplugin plugin |
| **user/config/themes/mytheme.yaml**   | Individual configuration file for mytheme theme   |
[/div]

> [!CAUTION]
> Having a namespaced configuration file will override or mask all options having the same path in the default configuration files

### Plugins Configuration

Most **plugins** will come with their own YAML configuration file. We recommend copying this file to the `user/config/plugins/` directory rather than editing configuration options directly to the file located in the plugin's directory. Doing this will ensure that an update to the plugin will not overwrite your settings, and keep all of your configurable options in one, convenient place.

If you have a plugin called `user/plugins/myplugin` that has a configuration file called `user/plugins/myplugin/myplugin.yaml` then you would copy this file to `user/config/plugins/myplugin.yaml` and edit the file there.

The YAML file that exists within the plugin's primary directory will act as a fallback. Any settings listed there and not in the User folder's copy will be picked up and used by Grav.

### Themes Configuration

The same rules for **themes** apply as they did for plugins.  So if you have a theme called `user/themes/mytheme` that has a configuration file called `user/themes/mytheme/mytheme.yaml` then you would copy this file to `user/config/themes/mytheme.yaml` and edit the file there.

### Environment Variables and `.env` Files

Grav reads environment variables while it starts up and uses them in several ways. They are useful for values you would rather not commit to your configuration files, such as API keys and database passwords, and for settings that differ between your development, staging, and production servers.

Grav 2.0 can load these variables from a `.env` file in your site root automatically. This is built into the core, so the separate DotEnv plugin is no longer required (and is not available for Grav 2.0).

#### The `.env` file

Create a `.env` file in the root of your Grav install, alongside `index.php`. Each line sets one variable:

```
GRAV_ENVIRONMENT=production
MY_API_KEY=super-secret-value
```

Every new install ships with a `.env.example` template in the root. Copy it to `.env` and uncomment the entries you need as a starting point.

> [!CAUTION]
> **WARNING:** A `.env` file usually holds secrets, so it should never be committed to version control or be reachable from the web. Grav's default `.gitignore` already excludes `.env` and the `.env.local` files, and the bundled web server configurations deny requests for `.env` files. If you run your own server configuration, make sure those requests are blocked.

#### Layered `.env` files

For more involved setups you can split your variables across several files. They are loaded in the order below, and each one overrides values set by the files before it:

[div class="table-keycol"]
| File | Purpose |
| ---- | ------- |
| `.env`                     | Base defaults, safe to share |
| `.env.local`               | Machine-specific overrides, not committed |
| `.env.<environment>`       | Per-environment values, for example `.env.production` |
| `.env.<environment>.local` | Per-environment machine overrides |
[/div]

The `<environment>` suffix comes from the `GRAV_ENVIRONMENT` variable. When it is not set, the per-environment files are skipped and Grav falls back to its usual hostname-based environment detection. The `.env.local` file is skipped when `GRAV_ENVIRONMENT` is `test`, so test runs stay predictable.

> [!NOTE]
> **TIP:** Variables that are already set in the real server environment always take precedence over anything in a `.env` file, so a `.env` never clobbers credentials provided by your hosting platform.

#### Keeping `.env` outside the web root

By default Grav reads the `.env` files from the site root. To keep secrets out of the site folder (and out of site backups) altogether, set `GRAV_ENV_PATH` in the real server environment and point it at the folder that holds your `.env` files, or at a specific base file:

```
GRAV_ENV_PATH=/home/me/grav-secrets          # Reads /home/me/grav-secrets/.env, .env.local, ...
GRAV_ENV_PATH=/home/me/grav-secrets/site.env # Reads site.env, site.env.local, ...
```

The layered files above are looked up in the same place. `GRAV_ENV_PATH` decides where the files are, so it has to be set on the server (see [Setting variables on the server](#setting-variables-on-the-server)), not inside a `.env` file.

#### Overriding configuration

Setting the `GRAV_CONFIG` variable to a truthy value lets you override any configuration option through environment variables. Use the `GRAV_CONFIG__` prefix, where a double underscore (`__`) represents a nested level that would be a dot (`.`) in YAML:

```
GRAV_CONFIG=true                            # Turn the override feature on

GRAV_CONFIG__system__cache__enabled=false   # Sets system.cache.enabled
GRAV_CONFIG__plugins__github__auth__token=xxxxxxxx
```

> [!NOTE]
> **TIP:** Environment variables are always text, so Grav converts the words `true` and `false` (in any capitalization) into real yes/no values. Everything else, including numbers, is passed through as text. Before Grav 2.0.23 no conversion happened at all, and an override such as `=false` arrived as the non-empty string `"false"`, which reads as *on* rather than *off*.

To keep long variable names readable, you can define aliases with the `GRAV_CONFIG_ALIAS__` prefix:

```
GRAV_CONFIG_ALIAS__GITHUB=plugins.github    # GITHUB now stands for plugins.github

GRAV_CONFIG__GITHUB__auth__method=api       # Sets plugins.github.auth.method
GRAV_CONFIG__GITHUB__auth__token=xxxxxxxx   # Sets plugins.github.auth.token
```

Aliases are also the way to reach a config path that contains a hyphen. Environment variable names allow only letters, digits, and underscores, so a plugin whose slug contains a hyphen, such as `translation-service`, cannot be named directly. Put the hyphenated path in the alias value, where hyphens are allowed, then reference the alias:

```
GRAV_CONFIG_ALIAS__TRANSLATIONSERVICE=plugins.translation-service

GRAV_CONFIG__TRANSLATIONSERVICE__anthropic__api_key=xxxxxxxx   # Sets plugins.translation-service.anthropic.api_key
```

> [!NOTE]
> **TIP:** The alias name is matched as plain text within the key, so choose a distinctive all-caps name that will not accidentally appear in another part of the path.

#### Grav environment and path variables

A handful of Grav's own variables are read very early during startup, so they can be set in `.env` too:

[div class="table-keycol"]
| Variable | Purpose |
| -------- | ------- |
| `GRAV_ENVIRONMENT`       | Selects the active environment for configuration under `user/env/` |
| `GRAV_ENVIRONMENT_PATH`  | Path to a specific environment folder |
| `GRAV_ENVIRONMENTS_PATH` | Base path that holds all environment folders |
| `GRAV_SETUP_PATH`        | Location of a custom `setup.php` file |
| `GRAV_USER_PATH`         | Location of the `user` folder |
[/div]

#### Setting variables on the server

A `.env` file is one way to provide these variables. You can also set them directly in your server configuration, which takes precedence over the file:

[codesh-group]
[codesh=apache title="Apache 2" line-numbers="true"]
<VirtualHost 127.0.0.1:80>
    ...

    SetEnv GRAV_ENVIRONMENT  production
    SetEnv MY_API_KEY        super-secret-value
</VirtualHost>
[/codesh]
[codesh=nginx title="NGINX php-fpm" line-numbers="true"]
location ~ \.php$ {
    ...

    fastcgi_param GRAV_ENVIRONMENT  production;
    fastcgi_param MY_API_KEY        super-secret-value;
}
[/codesh]
[/codesh-group]

Your own variables (anything that is not a Grav setting) are available to plugins and themes through PHP's `getenv()`:

```php
$key = getenv('MY_API_KEY') ?: null;
```
