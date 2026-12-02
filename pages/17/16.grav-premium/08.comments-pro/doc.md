---
title: Comments Pro
description: Learn how to implement and manage Comments Pro
taxonomy:
    category: docs
---

# Comments Pro

Comments Pro adds threaded comments to your Grav pages. Visitors can reply, vote and write in Markdown, and you can moderate everything from Admin2. It has spam protection, rate limits, automatic blocking of repeat spammers, and privacy tools for sites that fall under the GDPR.

> [!IMPORTANT]
> Premium products require the free [License Manager](../license-manager) plugin. Install it and add your product license before installing this product.

## Installation

Comments Pro needs Grav 1.7.49 or newer (or Grav 2.x) and PHP 8.0 or newer. It depends on two other plugins, and GPM installs them for you:

- **Login** 3.8.0 or newer, for the inline login form and permissions.
- **Sync** 1.1.0 or newer, for live updates. Comments still work if you disable Sync. Live updates then fall back to polling.

```
$ bin/gpm install comments-pro
```

You can also install it from the **Plugins** section in Admin2. Two more things are optional: the **Email** plugin, if you want moderators emailed about new comments, and an Ably account, if you want Ably for live updates.

> [!NOTE]
> There is no database. Comments are saved as YAML files in `user/data/comments-pro/comments/`, one per page, so `user/data` must be writable by the web server. See [Where comments are stored](#where-comments-are-stored).

### Upgrading from 3.x

- **Behind Cloudflare or a reverse proxy?** Since 4.0, Comments Pro takes the visitor's address from Grav core, which only trusts `CF-Connecting-IP` or `X-Forwarded-For` when the matching option under `system.http_x_forwarded` is on. Turn it on before you upgrade, or every visitor arriving through the same proxy shares one address, one rate limit and one vote.
- If your theme overrides Comments Pro templates in `templates/partials/`, compare them with the new versions. Old overrides keep working, but they won't show the new voting, consent and email settings.
- **Comments move out of your page folders.** 3.x kept them in `comments.yaml` inside each page's folder. 4.0 keeps them in `user/data/comments-pro/comments/`, because every write inside `user/pages` makes Grav rebuild its page index, which is slow on big sites. Each page moves on its next comment, vote or status change, or you can move them all at once with **Move comments now** on the Comments page in Admin2 or `bin/plugin comments-pro migrate-storage`. To keep the 3.x layout, set `storage.mode: page`.
- After importing comments, run `bin/plugin comments-pro migrate-storage` (if your import wrote `comments.yaml` files into page folders) and then `bin/plugin comments-pro rebuild-index`, so returning-commenter auto-approval counts them.

---

## Adding Comments to Your Site

### In your theme

Add this to the template where comments should appear:

```twig
{{ comments_section() }}
```

It returns nothing for pages that have comments turned off, so you can put it in a shared template.

### Per page

Comments show on every page that renders the section, unless the page says otherwise. To turn them off for one page, put this in its frontmatter:

```yaml
---
title: My Blog Post
comments: false
---
```

`comments: true` and `comments: false` always win over the global **Auto Show** setting (`display.auto_show`, on by default). In the page editor this is the **Enable Comments** toggle on the Content tab.

### Without editing your theme

Turn on **Auto-inject Comments** and pick the page templates it applies to in **Auto-inject Templates**. Comments Pro then adds the comments section after the page content, so nothing in the theme changes and it survives theme updates. For Typhoon blog posts the template is `post`:

```yaml
display:
  auto_inject: true
  auto_inject_templates:
    - post
```

Auto-inject runs on every request, so it does not depend on the page cache. A page can still opt out with `comments: false`. If a template already calls `comments_section()`, auto-inject leaves that page alone, so the section never shows twice.

### Options for one section

```twig
{{ comments_section({
    'form_position': 'top',
    'view_mode': 'flat',
    'max_depth': 3,
    'per_page': 15,
    'show_form': true,
    'allow_voting': false
}) }}
```

| Option | Values | What it does |
|---|---|---|
| `form_position` | `top`, `bottom` | Where the form goes. |
| `view_mode` | `tree`, `list`, `flat` | The view. `nested` still works as another name for `list`. |
| `show_form` | `true`, `false` | Hide the form to show a read-only section. |
| `allow_voting` | `true`, `false` | `false` turns voting off for this section. It cannot turn voting on if you turned it off in the settings. |
| `max_depth` | 1 to 10 | How deep replies nest. |
| `per_page` | 1 to 100 | Top-level comments per batch (`pagination` still works). |

Anything you leave out comes from the plugin settings.

### Comment counts

```twig
This post has {{ comment_count() }} comments.
{{ comment_count('pending') }} are waiting for review.
```

`comment_count()` counts published comments. Pass `'pending'`, `'spam'`, `'unpublished'` or `'deleted'` for one status, `'all'` for every comment except deleted ones, or `null` for everything.

---

## Settings

Open **Plugins > Comments Pro** in Admin2, or copy `user/plugins/comments-pro/comments-pro.yaml` to `user/config/plugins/comments-pro.yaml`. The defaults below are the ones in `comments-pro.yaml`.

### General

| Key | Default | Description |
|---|---|---|
| `enabled` | `true` | Turns the plugin on or off. |
| `built_in_css` | `true` | Loads the plugin's stylesheet and applies your accent color. |
| `built_in_js` | `true` | Loads HTMX and the plugin's helper scripts. |
| `api_route` | `/_comments` | URL prefix the comment endpoint lives under. |
| `cache_lifetime` | `300` | Seconds to cache parsed comments. `0` turns caching off. |
| `storage.mode` | `data` | Where comments are kept: `data` (`user/data/comments-pro/comments/`) or `page` (`comments.yaml` in each page folder, as in 3.x). See [Where comments are stored](#where-comments-are-stored). |

### Moderation

| Key | Default | Description |
|---|---|---|
| `moderation.enabled` | `false` | Hold new comments for review instead of publishing them straight away. |
| `moderation.default_status` | `published` | Status a new comment gets when moderation is on. Choose `pending` to review comments before they show. |
| `moderation.auto_approve_registered` | `false` | Publish comments from logged-in users without review. |
| `moderation.auto_approve_previous` | `false` | Publish comments from people who already have published comments. |
| `moderation.trust_threshold` | `1` | How many published comments a person needs for `auto_approve_previous`. |
| `moderation.notify_moderators` | `false` | Email moderators when a comment lands in the queue. |
| `moderation.notify_emails` | none | Who to email. Leave empty to email the moderator accounts. |
| `moderation.moderators_can_edit` | `true` | Moderators can edit other people's comments. |
| `moderation.moderators_can_delete` | `true` | Moderators can delete other people's comments. |

### Authentication

| Key | Default | Description |
|---|---|---|
| `authentication.allow_guests` | `true` | Let visitors who are not logged in comment. |
| `authentication.require_login` | `false` | Only logged-in users can comment. |
| `authentication.require_email` | `false` | Guests must enter an email address. |
| `authentication.grav_login_integration` | `true` | Show an inline login form, a switch between logging in and commenting as a guest, and a logout button. |

The server enforces **Allow Guests** and **Require Login**, not only the form, so a direct request from a guest is refused when guests are not allowed.

### Display

| Key | Default | Description |
|---|---|---|
| `display.view_mode` | `tree` | `tree` (collapsible), `nested` (indented list) or `flat` (chronological). |
| `display.nested_max_depth` | `5` | How deep replies nest, 1 to 10. |
| `display.comment_form_position` | `top` | `top` or `bottom`. |
| `display.pagination_type` | `infinite` | `none` loads everything at once, `manual` shows a Load more button, `infinite` loads more as you scroll. |
| `display.pagination_items` | `10` | Top-level comments per batch. |
| `display.default_sort_order` | `newest` | `newest`, `oldest`, `activity` (most recent reply) or `popular` (highest score). The flat view only sorts by `newest` and `oldest`. |
| `display.max_characters` | `5000` | Longest allowed comment. |
| `display.allow_links` | `true` | Allow links in comments. They get `rel="nofollow"`. |
| `display.accent_color` | `#7c3aed` | Primary color for buttons and highlights. |
| `display.show_avatars` | `true` | Show avatars. |
| `display.avatar_size` | `40` | Avatar size in pixels. |
| `display.avatar_service` | `multiavatar` | `multiavatar` or `gravatar`. See [Avatars](#avatars). |
| `display.allow_voting` | `true` | Allow up and down votes. |
| `display.allow_guest_voting` | `true` | Let visitors who are not logged in vote. |
| `display.show_vote_counts` | `true` | Show each comment's score. |
| `display.post_toasts` | `true` | Show a toast after someone posts. |
| `display.auto_show` | `true` | Show comments on every page unless the page says `comments: false`. |
| `display.auto_inject` and `display.auto_inject_templates` | off, none | See [Without editing your theme](#without-editing-your-theme). |

### Markdown editor

| Key | Default | Description |
|---|---|---|
| `markdown_editor.enabled` | `true` | Use the Markdown editor with a toolbar instead of a plain textarea. |
| `markdown_editor.toolbar_buttons` | `bold, italic, link, unordered_list, ordered_list, blockquote` | Buttons to show. `code` and `heading` are also available. Set it in your `comments-pro.yaml`; the settings form doesn't show it. |
| `markdown_editor.auto_resize` | `true` | Grow the textarea as people type. |
| `markdown_editor.min_height`, `markdown_editor.max_height` | `100`, `400` | Textarea height limits in pixels. |

---

## How Comments Work

### Statuses

| Status | Meaning |
|---|---|
| `published` | Visible to everyone. |
| `pending` | Waiting for review. Visible to moderators and to the person who wrote it. |
| `unpublished` | Hidden by a moderator. Can be published again. |
| `spam` | Scored as spam or marked by a moderator. Visible to moderators only. |
| `deleted` | Soft deleted. The record stays until [retention](#retention) or you remove it. |

A reply is hidden when its parent is hidden.

### Auto-approval

Moderation can be a burden on a busy blog. Two settings let trusted people skip the queue. They only apply when **Moderation** is on and the comment would otherwise wait.

- **Auto-approve registered** (`moderation.auto_approve_registered`) publishes every comment from a logged-in user.
- **Auto-approve previous commenters** (`moderation.auto_approve_previous`) publishes a comment when its author already has at least `moderation.trust_threshold` published comments anywhere on the site.

The spam filter still wins. A comment that scores as spam goes to spam, however trusted its author. Comments published this way are marked `auto_approved: registered` or `auto_approved: previous` in the page's comments file.

A returning commenter is recognised by their account name if they are logged in, or otherwise by their email address. A guest who gives no email address is never trusted.

> [!WARNING]
> The email address is not verified. Anyone who types the address of a trusted commenter is treated as that commenter. If you use **Auto-approve previous commenters**, also turn on **Require email** (`authentication.require_email`), and consider whether the risk suits your site.

The counts live in `user/data/comments-pro/commenters.json`. It is built the first time it is needed and updated whenever comments change. After you import comments or edit a comments file by hand, rebuild it:

```
$ bin/plugin comments-pro rebuild-index
```

### Moderators and the moderator permission

A moderator is a logged-in user who has `admin.super`, `api.super`, `admin.login` or the **Moderate comments** permission (`comments-pro.moderator`). Give someone just the last one to let them moderate comments without any other admin access. It appears under **Comments Pro** when you edit a user or group's permissions.

> [!NOTE]
> `admin.login` also makes someone a moderator on the front end, so everyone who can log into the admin can moderate comments there.

Moderators see every comment on a page, with its status and spam score. A moderator panel on each comment lets them approve, unpublish, mark as spam, delete or undelete the comment, and block the commenter's IP address.

### Who can edit and delete

- **Authors** can always edit and delete their own comments.
- **Super admins** can always edit and delete any comment.
- **Other moderators** can edit other people's comments when **Moderators can edit** is on, and delete them when **Moderators can delete** is on.
- **Guests** cannot edit or delete.

Approving, unpublishing and marking as spam are moderation, which any moderator can do. Deleting follows the delete rule above. The same rules apply on the page, in Admin2 and in the classic admin.

### Email to moderators

Turn on **Notify moderators** (`moderation.notify_moderators`) and the Email plugin sends a plain-text message whenever a comment lands as `pending`. It has the page title and link, the author's name, the first 500 characters of the comment and a link to the moderation page. It goes to the addresses in `moderation.notify_emails`. If you leave that empty, it goes to every account with `admin.super`, `api.super` or the moderator permission, and if there are none, to the site author's email from your site settings. Spam does not send an email.

If the Email plugin is missing or disabled, Comments Pro skips the message and writes a line to the Grav log. A mail problem never stops a comment from being posted.

### Voting

Visitors can vote a comment up or down once. Voting the other way changes their vote.

- Turn off **Allow voting** and the buttons and scores go away. The server also refuses votes.
- Turn off **Allow guest voting** and only logged-in users can vote. Guests still see the score.
- Turn off **Show vote counts** and the buttons stay, but the score is hidden.

### Edits

When a comment is edited, its new text is scored for spam again. A comment that now scores as spam is marked spam, and a spam comment whose edit scores clean goes back to `pending`.

---

## Spam Protection and Security

### The checks on a new comment

A new comment passes these in order, and stops at the first failure:

1. A valid nonce from the form.
2. The login rules (**Require Login**, **Allow Guests**).
3. The rate limit.
4. The daily cap.
5. The IP blocklist and automatic blocks.
6. Form timing and the honeypot field.
7. Validation: a name and text, an email address when required and valid, a minimum length, the maximum length and consent when required.
8. The spam score.

### Spam scoring

Each comment gets a score. Points are added for links above the limit, blacklist words, suspicious patterns (repeated punctuation or letters, all capitals), an email address in the text and a form submitted too fast. A score at or above `spam.spam_threshold` marks the comment as spam. A score at or above `spam.delete_threshold` discards it, and the visitor sees "Failed to add comment". Lower numbers are stricter.

| Key | Default | Description |
|---|---|---|
| `spam.enabled` | `true` | Turn scoring on. The honeypot and form timing checks still run when it is off. |
| `spam.spam_threshold` | `50` | Score that marks a comment as spam. |
| `spam.delete_threshold` | `75` | Score that discards a comment. |
| `spam.honeypot_field` | `website_url` | Name of the hidden trap input. A request that fills it is rejected. |
| `spam.min_time_seconds` | `3` | A comment submitted faster than this adds `time_too_fast` points. |
| `spam.link_limit` | `2` | Links allowed before each extra link adds points. |
| `spam.scores.honeypot_filled` | `100` | Points for a filled honeypot. |
| `spam.scores.time_too_fast` | `20` | Points for a fast submission. |
| `spam.scores.per_extra_link` | `10` | Points per link above the limit. |
| `spam.scores.keyword_match` | `15` | Points per blacklist word found. |
| `spam.scores.suspicious_patterns` | `10` | Points per run of repeated punctuation or letters, and once for mostly capitals. |
| `spam.scores.email_in_text` | `20` | Points for an email address in the name or text. |
| `spam.blacklist` | casino, poker, viagra and similar | Words and phrases to look for, case-insensitive. |

With the default settings, the honeypot and form timing checks reject a bad request before it is scored. The `time_too_fast` score only comes into play when `spam.min_time_seconds` is higher than `security.form_timing.min_time`.

### Rate limits

| Key | Default | Description |
|---|---|---|
| `security.rate_limit.enabled` | `true` | Turn rate limiting on. |
| `security.rate_limit.max_requests` | `10` | Posting attempts allowed per time window. |
| `security.rate_limit.time_window` | `300` | Window length in seconds. |
| `security.rate_limit.timeout_duration` | `600` | Seconds someone is locked out after going over. |
| `security.rate_limit.member_max_requests` | `0` | Limit for logged-in users, who are counted per account. `0` uses `max_requests`. |
| `security.rate_limit.max_per_day` | `0` | Comments allowed per visitor or account in 24 hours. `0` turns it off. |

Guests are counted by IP address and members by account, so a member on a shared network is not penalised for someone else's comments.

### Automatic blocking

Turn on **Auto-block** (`security.auto_block.enabled`) to stop addresses that keep posting spam. Each spam comment from an address is a strike. A comment counts when it is stored as spam on posting, or when a moderator marks it as spam. When the strikes inside the window reach the limit, the address cannot post for a while.

| Key | Default | Description |
|---|---|---|
| `security.auto_block.enabled` | `false` | Turn automatic blocking on. |
| `security.auto_block.spam_count` | `3` | Spam comments that trigger a block. |
| `security.auto_block.window_hours` | `24` | The window those comments are counted in. |
| `security.auto_block.block_hours` | `24` | How long a block lasts. `0` blocks until you remove it. |

See and remove blocks in Admin2 under **Comments > Blocked addresses**. Blocks are stored in `user/data/comments-pro/blocked.json`.

Comments discarded for scoring over the delete threshold are not stored and do not count. Strikes and blocks are keyed by a salted hash of the address, so they work whether **Track IP addresses** is on or off.

### IP blocklist

`security.ip_blocklist` lists addresses that can never post. Each entry can be an exact address, a wildcard or a CIDR range, for IPv4 or IPv6:

```yaml
security:
  ip_blocklist:
    - 203.0.113.7
    - 192.168.1.*
    - 10.0.0.0/8
    - 2001:db8::/32
```

The **Block IP** button on a comment adds its address here.

> [!NOTE]
> The address Comments Pro sees comes from Grav core. Forwarding headers such as `CF-Connecting-IP` and `X-Forwarded-For` only count when your site trusts them under `system.http_x_forwarded`. If you run behind Cloudflare or a reverse proxy, turn on the matching option there, or every visitor shares one address and rate limits hit them together.

### Validation

| Key | Default | Description |
|---|---|---|
| `security.validation.min_comment_length` | `0` | Minimum length of the comment after removing markup. `0` turns it off. |
| `security.validation.require_valid_email` | `true` | Reject an email address that isn't valid. Only checked when an address is given. |
| `security.form_timing.enabled` | `true` | Reject submissions that are too fast or too slow. |
| `security.form_timing.min_time` | `3` | Fastest allowed submission, in seconds. |
| `security.form_timing.max_time` | `3600` | Slowest allowed submission. After this the form needs a reload. |

---

## Privacy and GDPR

### Hashed email addresses

Turn on **Hash email addresses** (`privacy.hash_email_addresses`) and new comments store only a keyed hash of the commenter's email address, not the address itself. The hash is built with your site's `security.salt`, so do not change that salt once you rely on hashes.

What this changes:

- Moderators no longer see commenters' email addresses, in Admin2 or in exports.
- Returning-commenter trust, the privacy tools and avatars still work, because they work from the hash.
- With the Gravatar avatar service, Comments Pro also stores a hash of the address in the format Gravatar uses, so avatars keep working. With Multiavatar, nothing extra is stored, and the avatar is drawn from the hash.
- Comments from logged-in users carry the account name, but not the account's email address.
- Comments that already exist keep what they stored. The setting changes new comments only.

### Consent

Turn on **Consent required** (`privacy.consent_required`) to add a checkbox the commenter must tick. Set the text in `privacy.consent_text`. Simple markdown links work in it:

```yaml
privacy:
  consent_required: true
  consent_text: 'I agree to the [privacy policy](/privacy) and to my comment being published.'
```

If you leave the text empty, a default sentence is used. The server refuses a comment without consent and stores the time it was given as `consent_at`.

### Storing IP addresses

**Track IP addresses** (`security.track_ip_addresses`, on by default) stores each commenter's IP address with their comment. Turn it off and only a salted hash of the address is stored (`ip_hash`), which automatic blocking uses. Rate limits, the daily cap and guest votes also use salted hashes. The browser string (`user_agent`) is still stored, and the retention window below can remove it along with the hash.

### Retention

Three windows, in days, each off at `0`:

| Key | What it does |
|---|---|
| `privacy.retention.purge_deleted_after_days` | Permanently remove comments that were deleted this long ago. |
| `privacy.retention.purge_spam_after_days` | Permanently remove comments that were marked as spam this long ago. |
| `privacy.retention.anonymize_ip_after_days` | Remove the IP address, its hash and the browser string from comments older than this. Votes stay valid. |

When a comment is removed, its replies move up to its parent, so threads stay intact.

The retention job runs every day at 03:23 from the Grav scheduler. It is only registered when at least one window is above 0, and it needs Grav's scheduler cron entry:

```
* * * * * cd /path/to/grav && php bin/grav scheduler 1>> /dev/null 2>&1
```

To run it by hand, or to see what it would do first:

```
$ bin/plugin comments-pro retention --dry-run
$ bin/plugin comments-pro retention
```

### Export and erase a commenter's data

When someone asks what you hold about them, or asks you to remove it, find their comments by email address. It works even when addresses are stored hashed.

**In Admin2**, open **Comments > Privacy requests**, enter the address and press the lookup button. You see every matching comment with its page. **Export** downloads a JSON file. **Anonymize** and **Delete** ask you to confirm first. They follow the same rules as editing and deleting single comments, so a moderator who isn't allowed to delete other people's comments can't use **Delete** here either.

**From the command line:**

```
$ bin/plugin comments-pro export jane@example.com --output=jane.json
$ bin/plugin comments-pro erase jane@example.com
$ bin/plugin comments-pro erase jane@example.com --delete --yes
```

- **Anonymize** changes the author to `Anonymous` and removes the email address and hash, avatar hash, IP address and its hash, browser string and account link. The text and votes stay.
- **Delete** does the same, then empties the text and marks the comment deleted. [Retention](#retention) or a moderator removes the record for good later.
- `erase` asks for confirmation unless you pass `--yes`.

### Avatars

With the default **Multiavatar** service, avatars are drawn on your own server from the commenter's email address or name, and nothing goes to a third party. A logged-in user's Grav account avatar is used first when they have one.

> [!WARNING]
> With **Gravatar**, the visitor's browser loads each avatar from gravatar.com, which tells Gravatar a hash of the commenter's email address and the visitor's IP address. Think about that for a site with strict privacy requirements.

---

## Live Updates

New comments, votes and typing indicators reach visitors while a page is open.

- **Ably**: set `realtime.transport` to `ably` and give `realtime.ably.api_key` your Ably key. The key stays on the server, and browsers only get short-lived tokens.
- **Sync plugin**: used when there is no Ably key. It routes events to whichever transport you installed, such as Sync Hub (the `sync-hub` plugin, a small native server-sent events hub you run next to the site) or sync-mercure.
- **Polling**: the fallback when neither is available. The page checks for changes every `realtime.check_interval` seconds.

| Key | Default | Description |
|---|---|---|
| `realtime.enabled` | `true` | Turn live updates on. |
| `realtime.transport` | `ably` | `ably` or `sync`. Ably is only used when a key is set. |
| `realtime.check_interval` | `10` | Polling interval in seconds. A Sync transport may set its own. |
| `realtime.notifications` | `true` | Tell visitors about new comments. |
| `realtime.notification_position` | `top-right` | `top-right`, `top-left`, `bottom-right` or `bottom-left`. |
| `realtime.auto_update` | `true` | Add new comments to the list automatically. |
| `realtime.show_update_button` | `true` | With auto update off, show a "Load N new comments" button. |
| `realtime.typing_enabled` | `true` | Show who is typing. |
| `realtime.heartbeat_seconds` | `5` | How often a typing visitor announces themselves again. |
| `realtime.ably.api_key` | none | Your Ably API key. |
| `realtime.ably.namespace` | `comments` | Prefix for Ably channel names. |

Live events carry only a comment's id, parent id and status. They never include email addresses or IP addresses.

Only what changed reaches the page. Posting a comment returns just that comment, which the page places where a full render would put it (a reply among its parent's replies by date, a top-level comment by the current sort order), plus the updated count. Approving, unpublishing or deleting returns the one comment as the viewer now sees it. A live update fetches only the comments the event names, so on a post with 1,000 comments a new reply costs every open reader a few kilobytes instead of the whole thread. The page reloads the full list only as a last resort, such as when the transport reports missed events.

---

## Moderating Comments

### In Admin2

**Comments** in the Admin2 sidebar has three tabs.

- **Comments**: a table of every comment with search, filters for status and page, sortable columns and counts for each status. Row buttons approve, mark pending, unpublish, mark as spam, delete, edit the text and block the IP address. Tick several rows for bulk actions. **Export** downloads every comment as a YAML file.
- **Privacy requests**: look up, export, anonymize or delete a commenter's data by email address.
- **Blocked addresses**: addresses blocked automatically for spam, each with an **Unblock** button. Addresses you add by hand stay in the IP blocklist setting.

Viewing needs the `api.system.read` permission and changing things needs `api.system.write`.

### In the classic admin

If you use the classic Admin plugin, **Comments Moderation** appears in its menu. It needs `admin.super`, and offers filters, statistics, bulk actions, an edit window, IP blocking and an export.

### On the page

Moderators can moderate straight from the comments section with the panel on each comment.

---

## Command Line

Run these from your site root.

| Command | What it does |
|---|---|
| `bin/plugin comments-pro retention [--dry-run]` | Apply the retention windows. `--dry-run` shows what would change and writes nothing. |
| `bin/plugin comments-pro rebuild-index` | Recount published comments per commenter. Run it after importing comments or editing comments files by hand. It also updates the stored route of pages moved outside the admin, and lists comments whose page no longer exists. |
| `bin/plugin comments-pro migrate-storage [--to=data\|page] [--dry-run]` | Move every page's comments to where `--to` keeps them (default: `storage.mode`). Run it after importing `comments.yaml` files into page folders. |
| `bin/plugin comments-pro export <email> [--output=<file>]` | Print every comment from that address as JSON, or write it to a file. |
| `bin/plugin comments-pro erase <email> [--delete] [--yes]` | Anonymize every comment from that address. `--delete` also empties the text and marks the comments deleted. |

---

## Common Scenarios

### A blog that publishes returning commenters straight away

New commenters wait for review. Anyone logged in, and anyone with a published comment already, skips the queue. Moderators get an email, and repeat spammers are blocked for two days.

```yaml
moderation:
  enabled: true
  default_status: pending
  auto_approve_registered: true
  auto_approve_previous: true
  trust_threshold: 1
  notify_moderators: true
  notify_emails:
    - editor@example.com
authentication:
  require_email: true
security:
  auto_block:
    enabled: true
    spam_count: 3
    window_hours: 24
    block_hours: 48
display:
  pagination_type: manual
  pagination_items: 20
```

### An EU news site

No readable email addresses or IP addresses, a consent checkbox, and daily cleanup of spam, deleted comments and old addresses.

```yaml
moderation:
  enabled: true
  default_status: pending
authentication:
  require_email: true
security:
  track_ip_addresses: false
privacy:
  hash_email_addresses: true
  consent_required: true
  consent_text: 'I agree to the [privacy policy](/privacy) and to my comment being published.'
  retention:
    purge_deleted_after_days: 30
    purge_spam_after_days: 14
    anonymize_ip_after_days: 90
```

Remember to set up Grav's scheduler cron entry so the retention job runs.

### Members only

```yaml
authentication:
  allow_guests: false
  require_login: true
security:
  rate_limit:
    member_max_requests: 20
    max_per_day: 50
display:
  allow_guest_voting: false
```

Comments also follow the page's own access rules. With the Login plugin, a visitor who may not read a page (for example one with `access: site.login: true` in its header, or one that inherits its parent's rules with `parent_acl`) can't read, post or vote on its comments, and can't follow them live.

### A busy site

```yaml
cache_lifetime: 900
display:
  view_mode: flat
  pagination_type: manual
  pagination_items: 10
realtime:
  check_interval: 30
```

### A strict site

```yaml
moderation:
  enabled: true
  default_status: pending
  moderators_can_edit: false
  moderators_can_delete: false
spam:
  spam_threshold: 30
  delete_threshold: 50
  min_time_seconds: 8
security:
  validation:
    min_comment_length: 20
  rate_limit:
    max_requests: 3
    max_per_day: 10
  auto_block:
    enabled: true
```

---

## Theming

### Overriding templates

The comments templates live in the plugin's `templates/partials/` folder. To change one, copy it into your theme with the same filename. Comments Pro adds its folder to the end of Twig's search path, so your theme's copy is found first:

```
user/themes/your-theme/templates/partials/
├── comments-section.html.twig
├── _comment.html.twig
└── _comment-form.html.twig
```

The partials are:

| File | Purpose |
|---|---|
| `comments-section.html.twig` | The main entry point. |
| `_comments-base.html.twig` | Variables and the JavaScript configuration. |
| `_comments-header.html.twig` | Title and count. |
| `_comments-sort-controls.html.twig` | The sort menu and the new comments button. |
| `_comments-list.html.twig`, `_comments-tree.html.twig`, `_comments-flat.html.twig` | The three views. |
| `_comment.html.twig` | One comment. |
| `_comment-form.html.twig` | The comment form. |
| `_login-form.html.twig` | The inline login form. |
| `_vote-count.html.twig` | The score element a vote returns. |

> [!WARNING]
> Start from a copy of the original. `_comment.html.twig` holds the vote, edit and moderator controls, so a replacement that leaves them out removes those features. The scripts also look for certain IDs and classes. Keep `#comments-pro-section`, `#comments-list`, `#comments-count`, `#comment-<id>`, `.comment-container`, `#vote-count-<id>`, `.comment-form`, `.btn-reply`, `.btn-edit`, `.btn-vote` and the moderator panel's `.moderator-actions-panel`. New and changed comments are placed by the `datetime` attribute of each comment's `time.comment-date`, so keep that too, or a late reply is added at the end. The README lists the container attributes the live updates use.

### Variables and functions in templates

Inside the comments templates you can use:

| Name | What it is |
|---|---|
| `view_mode` | `tree`, `list` or `flat`. |
| `max_depth` | The nesting depth for this section. |
| `allow_voting` | Voting is on for this section and the current user may vote. |
| `show_vote_counts` | Scores are shown. |
| `is_moderator` | The current user is a moderator. |
| `render_query` | The query string that carries this section's non-default options. |
| `comment` | The stored comment, in `_comment.html.twig`. |
| `comments_can_edit(comment)`, `comments_can_delete(comment)` | Whether the current user may edit or delete a comment. |
| `comments_can_vote()`, `comments_is_moderator()` | Whether the current user may vote, or is a moderator. |
| `comment\|comment_avatar` | The avatar URL for a comment, or empty when avatars are off. The older `email\|avatar_url` filter still works. |
| `comment.text\|comment_text_render` | The comment's text as safe HTML. |

A comment has these fields: `id`, `parent_id`, `author`, `email` (empty when hashed), `text`, `date`, `status`, `upvotes`, `downvotes`, `user_id`, `edited`, `spam_score` and `replies`.

### CSS

Set `built_in_css: false` to drop the plugin's stylesheet, or override its custom properties after it loads. The accent color setting sets the primary pair for you.

```css
:root {
    --comments-color-primary: #0f766e;
    --comments-color-primary-hover: #115e59;
    --comments-color-bg-primary: #fffdf8;
}
```

The properties you are most likely to want:

| Property | Controls |
|---|---|
| `--comments-color-primary`, `--comments-color-primary-hover` | Buttons and links. |
| `--comments-color-text`, `--comments-color-text-light`, `--comments-color-text-muted` | Text colors. |
| `--comments-color-border`, `--comments-color-border-light` | Borders. |
| `--comments-color-bg-primary`, `--comments-color-bg-secondary` | Backgrounds. |
| `--comments-color-success`, `--comments-color-error`, `--comments-color-warning`, `--comments-color-info` | Toasts and status colors. |
| `--comments-color-upvote`, `--comments-color-downvote` | Vote buttons. |
| `--comments-color-gray-50` to `-950` | The gray scale the stylesheet builds on. |

The built-in dark styles apply when a `dark` class is on `<html>` or `<body>`. If your theme marks dark mode another way, set the properties above under your own selector.

Useful classes: `.comments-section`, `.comment-container` (with `.status-<status>` and `.comment-reply`), `.comment-text`, `.comment-header`, `.comment-actions`, `.comment-form`, `.form-field-author`, `.form-field-email`, `.form-field-text`, `.vote-score` and `.status-badge`.

### JavaScript events

Comments Pro dispatches these on `document`, and they bubble:

| Event | `event.detail` | When |
|---|---|---|
| `comments:loaded` | `{count, page}` | The list was rendered or more comments were loaded. `page` is the page route. |
| `comment:added` | `{id, parentId, status}` | A comment or reply was posted. |
| `comment:updated` | `{id}` | A comment was edited. |
| `comment:deleted` | `{id}` | A comment was deleted from the page. |
| `comment:voted` | `{id, vote, score}` | A vote was accepted. `score` is `null` when scores are hidden. |
| `comments:realtime-update` | `{changes}` | The live update channel reported changes. |

```javascript
document.addEventListener('comment:added', function (event) {
    console.log(event.detail.id, event.detail.status);
});
```

The older `commentPosted` event still fires too. After you replace comment markup yourself, call `CommentsCore.reinitialize()` to attach the handlers again.

---

## Endpoints

The comment endpoint is `/_comments/<page-route>`. It is built for HTMX, so most responses are HTML. Posts are form-encoded, not JSON.

| Request | What it does |
|---|---|
| `GET /_comments/<page-route>` | The comment list as HTML. Query: `limit`, `offset`, `sort`, `status`, `view`, `depth`, `voting`, `per_page`. |
| `GET ...?count_only=1` | The visible comment count as plain text. |
| `GET ...?id=<id>&action=replies` | One comment's replies as HTML. |
| `GET ...?action=fragment&ids=<id>,<id>` | Just these comments (up to 25), with the same visibility rules and query options as the list. Live updates use it. |
| `GET ...?check_updates=1&since=<ISO date>` | JSON saying whether comments changed. |
| `POST /_comments/<page-route>` | Add a comment. Fields: `author`, `email`, `text`, `parent_id`, `nonce`, `form_timestamp` and, when consent is required, `consent=1`. |
| `PUT ...?id=<id>` | Edit a comment's text. |
| `PUT ...?id=<id>&action=vote` | Vote with `type=up` or `type=down`. |
| `PATCH ...?id=<id>` | Change status with `status=published`, `pending`, `unpublished`, `spam` or `deleted`. |
| `DELETE ...?id=<id>` | Soft delete. |

Every request first checks that the visitor may read the page, and answers `403` if not. Only adding a comment checks the nonce. Votes, edits, status changes and deletes are checked against the logged-in user's permissions.

---

## Where Things Are Stored

### Where comments are stored

With **Storage** set to `data` (`storage.mode`, the default), each page's comments are in one file under `user/data/comments-pro/comments/`, named after the page's storage ID, for example `3edafc68acbaefd5.yaml`. The ID is kept in a hidden `.comments-id` file in the page's folder, written when the page gets its first comment. It travels with the folder however the page is moved or renamed (Admin2, classic admin, Git, SFTP, rsync), and no Markdown file is touched. All languages of a page share one folder, so they share one set of comments.

Each comments file starts with a `page` block recording where the page was last seen (`folder`, `route`, `title`), which the admin list and the privacy tools use. When a page is moved, Admin2 updates it straight away, and moves done outside the admin are picked up when the page is next visited or by `rebuild-index`.

- **Copies:** a copied page folder carries the `.comments-id` with it, but Comments Pro sees that the original is still there, so the copy starts with no comments and gets its own ID on its first comment. Copies made by Grav itself leave hidden files behind, so they start empty anyway.
- **Deleted pages:** the comments file is kept in case the page comes back. `rebuild-index` and `migrate-storage` list such files.
- **Page mode:** with `storage.mode: page`, comments stay in `comments.yaml` inside each page's folder, as in 3.x. Use it if you want comments versioned with your content, for example with Git Sync. Every comment, vote and status change then changes the page folder, and Grav rebuilds its page index on the next request, which gets slow on big sites.
- **Switching modes:** a page whose comments are still in the other location is read from there and moves on its next write. The new file is written before the old one is removed, so nothing is lost if a write is interrupted. **Move comments now** in Admin2 and `bin/plugin comments-pro migrate-storage` move everything at once.
- **Two copies of a page's comments** (for example after a write was interrupted, or while the mode was being switched) are merged on the page's next view or write. Every comment in either copy is kept. When both hold the same comment, the copy changed last wins, and votes from both are combined.
- **Locks:** every write to a page's comments takes a lock in `user/data/comments-pro/locks/`, in both modes, so simultaneous comments and votes are never lost. The folder can be deleted while the site is offline.

### Other files

| What | Where |
|---|---|
| Comments | `user/data/comments-pro/comments/<id>.yaml` (or `comments.yaml` in each page folder with `storage.mode: page`) |
| Commenter index (for auto-approval) | `user/data/comments-pro/commenters.json` |
| Automatic blocks | `user/data/comments-pro/blocked.json` |
| Spam strikes toward blocks | `user/data/comments-pro/spam-strikes.json` |
| Daily post times | `user/data/comments-pro/daily-posts.json` |
| Write locks | `user/data/comments-pro/locks/` |
| Rate limit data | `cache/comments-pro-rate-limit.json` |

---

## Troubleshooting

**Comments don't show.** Check that the plugin is enabled, that the page does not say `comments: false`, and that your template calls `comments_section()` or auto-inject covers the page's template. Then run `bin/grav clear`.

**The list never loads.** Open the browser's console and network tab. The list loads from `/_comments/<page-route>`. Make sure **Built-in JS** is on so HTMX loads, and that your web server passes that path to Grav.

**A comment can't be saved.** `user/data/comments-pro/` must be writable by the web server, and so must the page's folder when its first comment creates the `.comments-id` file (or for every write with `storage.mode: page`).

**The Comments list in Admin2 shows a page's old address.** The page was moved outside the admin. The address updates when the page is next visited, or run `bin/plugin comments-pro rebuild-index`.

**"Form submission too fast or too slow".** The form's timestamp must be between **Form timing min** and **max** seconds old. A custom form needs a hidden `form_timestamp` field with the current Unix time, and a nonce from `nonce_field('comments-pro')`.

**Everyone is rate limited at once.** You are probably behind Cloudflare or a proxy. Turn on the matching option under `system.http_x_forwarded`.

**Moderators don't get emails.** The Email plugin must be enabled and set up, moderation must be on so comments land as `pending`, and the Grav log shows a line starting `Comments Pro: moderator notification` when a message is skipped.

**A returning commenter isn't trusted.** Trust needs moderation on, a stored email address or a login, and at least **Trust threshold** published comments. After importing comments, run `bin/plugin comments-pro rebuild-index`.

**Retention does nothing.** At least one window must be above 0, and Grav's scheduler cron entry must be installed. Use `bin/plugin comments-pro retention --dry-run` to see what it would do.

**No live updates.** Check `realtime.enabled`. If you use the Sync transport, the Sync plugin must be enabled. Without any transport, the page polls every `realtime.check_interval` seconds.
