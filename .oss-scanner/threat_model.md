# Threat model: Connect (ernestdefoe/connect)

## What this project does
Connect is a Flarum 2 extension for automation. It does three things. It sends outgoing webhooks when a discussion is started, a reply is posted or a user registers (src/Listener/DispatchWebhooks.php, src/Webhook). It offers a small REST API under /api/connect/* for Zapier, Make, IFTTT and n8n, authenticated with a Connect API key ("Bearer ck_…") that acts as a real forum user (src/Middleware/AuthenticateWithConnectKey.php, src/Api/Resource/ConnectResource.php). And it runs admin-built Rules (trigger, conditions, actions) on the queue (src/Rules). Keys, rules and subscriptions live in connect_api_keys, connect_rules and connect_hooks. The zapier/ folder is a Node app that runs on Zapier's platform, not on the forum.

The core idea: a key turns an outside service into a forum user, and webhooks copy forum content to outside URLs. Both must respect what that user may see and do.

## Where untrusted input enters
- The key-authenticated routes in ConnectResource: GET /connect/me, POST /connect/hooks, DELETE /connect/hooks/{hook}, GET /connect/samples/{event}, GET /connect/discussions, GET /connect/tags, POST /connect/actions/discussions, POST /connect/actions/posts. The Bearer token, JSON bodies, targetUrl, zapId, discussionId, tags, page and limit are all attacker-controlled once a key leaks or is held by a less trusted user.
- AuthenticateWithConnectKey runs before CheckCsrfToken on the api stack. It only acts on route names listed in its ROUTES map, looks the key up by SHA-256 hash, refuses suspended users, checks the scope (null = any key, "read", "write"; empty scopes mean all), then sets the actor and bypassCsrfToken. A ck_ key must never authenticate on any other API route.
- Webhook target URLs (POST /connect/hooks) and the URL in a Rule's call_webhook action. Both go through src/Http/SafeUrl.php: https only, every resolved address must be public (FILTER_FLAG_GLOBAL_RANGE, plus multicast and NAT64 checks), no redirects, connection pinned to the checked IP with CURLOPT_RESOLVE, and re-checked at send time in SendWebhook. Any port is allowed.
- Forum content written by members: discussion titles, post content, display names, usernames, emails. It flows into webhook payloads (src/Webhook/Payload.php) and into Rule conditions (src/Rules/Conditions.php, including the "matches" regex).
- Admin-only JSON:API resources: connect-keys (ApiKeyResource), connect-rules (RuleResource), connect-subscriptions (HookResource), and GET /connect/meta. Admins are trusted, but these must refuse guests, members, moderators and API keys.
- Console command connect:key is run by the server owner and is trusted.

## Trust boundaries
- Guest → member → moderator → administrator. Only administrators may manage keys, rules and subscriptions.
- A key holder is exactly as trusted as the key's user, limited further by its scopes. A key made in the admin page acts as the admin who made it unless userId is set; connect:key defaults to the first administrator. A read-only key must not be able to post, and a key must not reach data its user cannot see.
- Webhook recipients are outside parties. Dispatcher::fire builds each payload once per key user with Audience::payloadFor: the subject must pass whereVisibleTo for that user, suspended users get nothing, and a user's email is nulled unless the key user has editCredentials on them. post.created payloads carry the raw post content, so a gap here leaks private discussions.
- Rules run as run_as_user_id (defaults to the admin who made the rule; if that user is gone, RunRule falls back to the first administrator). Members trigger rules with their content, but they do not choose the actions. A Rule's call_webhook sends the unfiltered payload to a URL the admin picked; that is the admin's choice.
- The HMAC secret (cs_…) is stored in plain text because it signs every delivery; the token is stored only as a hash. The secret is shown to admins in the key list.

## Components that matter most / least
- Most: src/Middleware/AuthenticateWithConnectKey.php (route map, scope check, actor swap, CSRF bypass), src/Model/ApiKey.php (hashing, hasScope), src/Http/SafeUrl.php (SSRF guard), src/Webhook/Audience.php and Dispatcher.php (who gets which payload), src/Integration/Lookups.php (samples and pickers must stay visibility-scoped), src/Integration/Hooks.php (unsubscribe must stay scoped to the calling key), src/Integration/Actions.php (posting through Flarum's own API as the key user), src/Rules/ActionRunner.php (actions taken as the rule's actor).
- Less: src/Rules/BuilderOptions.php, the admin JS (js/src/admin), the loop guard ActionRunner::$running, last_used_at bookkeeping, migrations.
- Out of scope: the zapier/ Node app as it runs on Zapier, Zapier/Make/IFTTT themselves, and Flarum core's own permission checks once Actions hands a request to its API.

## How to exercise it
- `ext-test` runs the integration suite (tests/integration/api/ConnectTest.php, PHPUnit) offline on SQLite. There is no unit suite.
- `forum-start` serves a forum with Connect enabled at http://127.0.0.1:8080/ (PHP's built-in server, no proxy). Accounts: admin (administrator), mod (Mods group), alice and bob (members), password "password"; a discussion by alice exists. Mail goes to the log.
- Make keys in Admin → Connect, or with `php flarum connect:key "scan" --scopes=read --user=<id>` to get a key that acts as alice or bob. Then call the /api/connect/* routes with `Authorization: Bearer ck_…`, and try the same key on ordinary routes such as /api/users and /api/discussions (it should be ignored there).
- There is no network and DNS fails, so a hostname target is refused. Test SafeUrl with IP literals instead (loopback, private ranges, 169.254.169.254, IPv4-mapped IPv6, NAT64, odd ports). To see payloads, subscribe a key and start a discussion in a tag or state the key user cannot see. If the forum uses the sync queue, webhook jobs and rules run inside the triggering request.

## How we rate severity
- Critical: a guest or member gets code execution or admin takeover; a key authenticates on routes outside its ROUTES map (for example the admin's key used on /api/users or /api/settings); forging or guessing a key; reading other members' private data at scale through samples or webhooks.
- High: a read-only key that can post or act; a key that reaches content or emails its user cannot see; a webhook payload that carries a private discussion, private post or email to a key user who may not see it; SSRF from POST /connect/hooks or call_webhook to a loopback, private or link-local address (a SafeUrl bypass, DNS rebinding past the pin, or redirect following); one key removing or reading another key's subscriptions; any admin resource (connect-keys, connect-rules, connect-subscriptions, /connect/meta) reachable by a non-admin; stored XSS in the admin page from member content or a key label.
- Medium: issues that need an admin to act on attacker input in a non-obvious way; a Rule action that does more than its actor may do; CSRF on low-impact actions; a key that keeps working after its user is suspended or deleted.
- Low: denial of service that needs an admin (for example a slow admin-written regex against post content), retries that hammer a target, hardening without a demonstrated exploit.
- Administrators are fully trusted. An admin making a key that acts as an admin, or a Rule that posts the full payload to a URL they chose, is not a vulnerability.

## Anything to leave alone
- Keys act as a real user by design, and a key without scopes has every scope.
- The HMAC secret is stored readable because it has to sign deliveries.
- Rules fall back to the first administrator when their actor is deleted; that is intended.
- Payloads are checked when the event fires. A post hidden later may already have been delivered.
