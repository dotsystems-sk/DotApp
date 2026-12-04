# 50 — DotSIP (phone calls, voice agents, PBX webhook)

`Dotsystems\App\Parts\DotSIP` (`app/parts/DotSIP.php`) is the one-file part for **DotSIP**, the Dotsystems telephone exchange with voice AI agents. It answers what DotSIP asks the application (the dialplan, the tools of the voice agent) and it calls the DotSIP API (place a call, control a live call, read history and recordings, configure DotSIP).

**Open this file whenever a task mentions a phone call, a PBX, an IVR menu, a voice / AI agent on the phone, click-to-call, call history, a call recording, or "the webhook from DotSIP".** Do not write JSON for DotSIP by hand and do not call its API with `HttpHelper` or cURL.

Full sample module: [EX-19](examples/EX-19-dotsip-telephony.md). Every snippet in this file and in EX-19 was run on PHP 7.4 and PHP 8.3 inside the framework.

---

## 1. The model (read this first)

DotSIP has **no dialplan**. Before it answers a call it asks **your module** what to do, and while a voice agent talks it asks **your module** to do the work. So there are two directions, and they follow opposite rules:

| | A. DotSIP → application (webhook) | B. Application → DotSIP (API) |
|---|---|---|
| Who starts | DotSIP, during a live call | Your code: a logged-in action, a cron job |
| Code | `DotSIP::on…()` + `return DotSIP::handle($request);` | `DotSIP::use('name')->calls()->…` |
| Identity | **None.** No session, no cookie, no CRC, no `Authorization`, no signature | API key from `app/config.php` |
| Wall | Secret path segment + optional IP allow list (§4) | Login gate + CRC + `Auth::can` + throttle ([08](08-FORMS-AND-SECURITY.md)) |
| Answer | Raw JSON DotSIP reads — **never** `ajaxReply` | `ajaxReply`, HTTP 200, `status` 0\|1 + `message` |
| Time | Under 5 seconds, a caller is waiting | Default timeout 10 s per request |
| Failure | A valid degraded reply, or an error status so DotSIP runs its failover | Typed exception → catch ladder (§8) |

The life of one call:

1. A call arrives. DotSIP posts `dotsip.route` to the URL of the route row. `onCall()` returns a **plan**: a list of commands (`answer`, `agent`, `transfer`, `menu`, …).
2. A voice agent talks. Each time it uses a tool, DotSIP posts `dotsip.tool-call` to the URL of the tool row. `onTool()` returns a **tool reply**: facts the agent says, and optionally one action (`transfer`, `queue`, `callback`).
3. A running plan reports back (`transfer_failed`, `menu_input`, `dotsip.dtmf`, `dotsip.recording`, …). The handler returns the next plan, or nothing to let the plan go on.
4. The call ends. DotSIP posts `dotsip.route` with event `ended`. Nothing is returned.

One module owns **one** webhook URL and answers all of these on it.

The part has **no** WebSocket client, **no** retries, **no** database and **no** session. What a module needs of those (call history table, idempotency ledger) it writes itself by [06](06-DATABASE.md) / [07](07-SCHEMA-AND-INSTALL.md).

---

## 2. Laws

1. **MUST** use the part for everything that touches DotSIP. **MUST NOT** build a plan or a tool reply as a PHP array / `json_encode`, and **MUST NOT** call the DotSIP API with `HttpHelper`, cURL or `file_get_contents`. The builders check every field against the rules of DotSIP **before** anything is sent.
2. **MUST NOT** edit `app/parts/DotSIP.php` (core, generated). A missing field goes through `->set($name, $value)` on a step or `DotSIP::use()->request($method, $path, $body)`; tell the user when the part truly lacks something.
3. **MUST** make the first touch of the part a static call on `DotSIP` (`DotSIP::use()`, `DotSIP::onCall()`, `DotSIP::routeReply()`, …). The autoloader knows the file only by that class; `DotSIPConfig::create()`, `new DotSIPClient()` or `DotSIPRouteRequest::EVENT_ENDED` as the very first line is `Class not found`. Type hints, `catch` and `instanceof` are safe.
4. **MUST** keep the API key in `app/config.php` as `Config::set('dotsip', '<name>', [...])` (§3). A module stores only the **name** (`Config::module('<Module>', 'dotsip')`, default `'default'`). **MUST NOT** put the key in module source, JavaScript, a view, a log, a catch payload or a hook payload.
5. **MUST** give the webhook its own route family: `POST /api/v1/dotsip/{Module}/{token}`, listed in `initializeRoutes()` as `'/api/v1/dotsip/{Module}/*'`. **MUST NOT** place it under `/api/v1/auth/…` or `/api/v1/noauth/…` (their CRC prefix answers 403 and every call falls to the failover) and **MUST NOT** call `crcCheck()` or require a login there.
6. **MUST** wall the webhook with a secret path segment compared by `hash_equals()`, refuse with **404**, and register the route only when the secret is configured (fail closed). An IP allow list through `$request->firewall()` is the optional second wall. DotSIP cannot sign a request, so the signature row of [24](24-ATTACK-VECTORS.md) §10 is replaced by this wall — say so in the plan.
7. **MUST** answer the webhook with `return DotSIP::handle($request);` and nothing else. **MUST NOT** use `ajaxReply`, `Response::json` of an own array, HTML, a redirect or `echo` there.
8. **MUST** register the `DotSIP::on…()` functions in the webhook action, through one library method, right before `handle()`. **MUST NOT** register them in `initialize()` or `module.listeners.php`: other URLs would load the part for nothing, and a second registration replaces the first.
9. **MUST** return the right type from every function: `onCall()` → a plan, always. Other route events and callbacks → a plan or `null`. `onEnded()` → nothing. `onTool()` / `onAnyTool()` → a `DotSIP::toolReply()`, always. An array, a string or `true` is answered `500 no_reply`.
10. **MUST** finish a webhook answer in well under 5 seconds. **MUST NOT** send mail or SMS, call a slow third party, or run a heavy report inside a handler. Slow work runs after the call (event `ended`, a module hook, cron) or behind a background tool (`dotsipWait(false)`, §7).
11. **MUST** treat every field of a message as untrusted. `caller.number` is a claim of the telephone network and can be forged — it is **never** a login. Tool `arguments` were written by a language model that listened to a stranger — validate them like a web form ([19](19-VALIDATION-AND-INPUT.md)), whitelist where possible.
12. **MUST** take every id that steers a call (agent, right, extension, group, SIP account, route) from `Config` or the module's own tables. **MUST NOT** copy one from the message or from a tool argument. The right an agent works with is decided by your code in `->rights()`, never by the caller.
13. **MUST** put into a tool `result` only what the agent may say aloud. **MUST NOT** put an extension, a phone number, a SIP URI or an internal id there. The target of a transfer rides in `->transfer($phone)`, which the model does not read.
14. **MUST** list on the tool row every effect its replies use (`x-dotsip-effects`, §7). DotSIP drops a `transfer` / `queue` / `callback` / agent switch that the row does not allow **without any error**.
15. **MUST** make a tool that changes data idempotent on `$call->invocationId()` (the same id can arrive twice), and **MUST** send `->idempotencyKey()` with every `originate`.
16. **MUST** report every caught failure to the catch bus ([18](18-ERROR-HANDLING-AND-RETURN-VALUES.md) §9) and still return a valid reply: a handler degrades (plain agent, apology sentence), it does not drop the caller. After `handle()` **MUST** read `DotSIP::endpoint()->lastException()` and report it — `handle()` never throws.
17. **MUST** guard every action that makes DotSIP dial: login + CRC prefix, `Auth::can`, `->throttle()` with **numeric seconds** (`[60 => 6]`), the number read from `$request->data(true)` and validated. A call costs money and rings a real person.
18. **MUST NOT** use `DSM`, `Auth` or `->throttle()` to protect or remember anything on the webhook: DotSIP sends no cookie, every request is a new empty session and a session-based limit never trips.
19. **MUST NOT** hold a web request open with `events()->read()` and `wait()`. A long poll belongs to a CLI / cron worker; inside a request use `wait(0)` or read `history()`.
20. **MUST NOT** log or store a whole message body, a transcript, the webhook URL or its secret. Catch `context` carries ids only (`call_id`, `tool`, `field`, `rule`, HTTP status).
21. **MUST** give the route row a failover (`failover_action` `answer` + `failover_agent`), so a caller still gets an agent when the application is down or slow.
22. **MUST** use `https://` for `publicUrl` in production: the secret is part of the URL. Rotate it like a password (change it in `app/config.php`, run the provisioning again).

---

## 3. Plan first — ASK, then configure

Telephony decisions are the user's. **ASK** in the plan ([45](45-MODULE-PLANNING.md)) and record the answers:

- One DotSIP installation for the whole application, or one per customer (multi-tenant)?
- The public `https://` address of the application as DotSIP reaches it. Is an IP allow list possible?
- Which agent answers, with which right? Which tools does it need, and what may each tool do (read, transfer, queue, call back, switch agent)?
- May operators place calls from the application? Who (`Auth::can` right), how many per minute?
- Are calls recorded or transcribed, and is call history kept? That is personal data — who may read it and for how long?

### `app/config.php`

```php
// One key is one DotSIP installation. Nothing is read from the database.
Config::set('dotsip', 'default', [
    'base_url' => 'https://pbx.example.com:19555',   // the API-key port of DotSIP
    'token'    => 'PASTE_THE_API_KEY',
    'timeout'  => 5,                                 // seconds for a whole request; default 10
]);

Config::module('Phone', 'webhookToken', 'PASTE_43_URL_SAFE_CHARACTERS');
Config::module('Phone', 'publicUrl', 'https://app.example.com');
```

Generate the secret. URL-safe characters only — a `/` or a `+` in a path segment breaks the route:

```powershell
php -r "echo rtrim(strtr(base64_encode(random_bytes(32)), '+/', '-_'), '=');"
```

| Key | Default | |
|---|---|---|
| `base_url` | — | `http://` or `https://` + host (+ port). Required |
| `token` | — | The API key. Required. Sent as `Authorization: Bearer` |
| `timeout` / `connect_timeout` | 10 / 5 | Seconds |
| `verify_tls` | `true` | **MUST** stay on in production |
| `ca_file` | — | Path of a CA bundle for a private certificate |
| `user_agent` | — | Name of your program |
| `api_key_header` | `false` | `true` sends the key as `X-Api-Key` |

### `DotSIP::use()` — one entry to the API

| Call | Meaning |
|---|---|
| `DotSIP::use('main')` | The installation of `Config::set('dotsip', 'main', [...])`. **One string is always a name, never an address** |
| `DotSIP::use()` | The default installation: the last one connected with an address, else the config key `default` |
| `DotSIP::use($baseUrl, $token)` | Connects in code and makes it the default |
| `DotSIP::use($baseUrl, $token, 'tenant-7')` | The same, and keeps it under a name. Same as `->name('tenant-7')` on the result |
| `DotSIP::use(DotSIP::config($baseUrl, $token)->timeout(3)->caFile($path), null, 'tenant-8')` | For a timeout or a CA file set in code |

Nothing is sent by `use()`. The same name returns the same client object. A named installation is **not** the default: the short forms `DotSIP::calls()`, `DotSIP::call($id)`, … ask the default one. Prefer the explicit `DotSIP::use($name)->…` in module code.

The two-string form is for **multi-tenant** modules only: the address and the key come from the module's own table, the key stored encrypted ([11](11-AUTH-AND-CRYPTO.md)), decrypted for the request and never logged. A single-installation module **MUST** use the config name.

Every wrong setup throws `DotSIPConfigurationException` with a message that names the config key and never contains the API key.

---

## 4. The webhook — route, wall, action

```php
// module.init.php — initialize(), after self::defaultSettings()
$hook = '/api/v1/dotsip/Phone';

// Why: fail closed. Without a configured secret the URL does not exist.
if (Config::module('Phone', 'webhookToken') !== '') {
    Router::post($hook . '/{token}', 'Phone:Webhook@dotsip!')
        ->before('#Phone:DotsipGate@secret!');
}
```

```php
// initializeRoutes() — or the module sleeps while a call asks for its plan
return ['/Phone', '/Phone/*', '/api/v1/auth/Phone', '/api/v1/auth/Phone/*', '/api/v1/dotsip/Phone/*'];
```

```php
// Middleware/DotsipGate.php
public static function secret($request)
{
    $expected = (string) Config::module('Phone', 'webhookToken');
    $given = (string) ($request->matchData()['token'] ?? '');

    // Why: hash_equals compares in constant time. 404 (not 403) does not confirm that the endpoint exists.
    if ($expected === '' || !hash_equals($expected, $given)) {
        return new Response(404, '');
    }

    $allow = Config::module('Phone', 'webhookAllow');
    if (is_array($allow) && $allow !== []) {
        if ($request->firewall($allow, (string) ($_SERVER['REMOTE_ADDR'] ?? ''), false) !== true) {
            return new Response(404, '');
        }
    }
}
```

```php
// Controllers/Webhook.php
public static function dotsip($request)
{
    Desk::register();                       // DotSIP::onCall(...), DotSIP::onTool(...), ...

    $response = DotSIP::handle($request);

    // Why: handle() never throws. A function that threw was answered 500 so DotSIP runs its failover;
    // the failure still has to reach the catch bus.
    $failed = DotSIP::endpoint()->lastException();
    if ($failed !== null) {
        Report::caught('Phone:Webhook@dotsip', 'phone.dotsip.dispatch', $failed, 'error');
    }

    return $response;
}
```

Name the controller `Webhook`, **not** `Dotsip`: PHP class names ignore case, and `Controllers\Dotsip` collides with the imported `DotSIP`.

### What `DotSIP::handle()` answers

| Situation | HTTP | Body | What DotSIP does |
|---|---|---|---|
| The function returned a plan / a tool reply | 200 | its JSON | Runs it |
| A later route event or a callback returned `null`, or has no function | 200 | `{}` | The running plan goes on |
| Event `ended`, or an event this version does not know | 200 | `{}` | Nothing |
| A tool with no function and no `onAnyTool()` | 200 | `{"ok":false,"error":"unknown tool"}` | The agent hears that the tool failed |
| First ask with no `onCall()`, or a function returned a wrong type | 500 | `{"error":"no_reply"}` | Route: failover. Tool: error for the agent |
| The function threw, or built a reply that breaks a rule | 500 | `{"error":"handler_failed"}` | The same. The exception is on `lastException()` and in the PHP error log |
| The body is not a DotSIP message | 400 | `{"error":"invalid_message"}` | The same |

DotSIP treats **every status of 300 or more** as a failure, never follows a redirect, and needs a JSON **object** in the body. The answer may be at most 64 KB.

---

## 5. Messages — what arrives

Register one function per message. Each gets **one** argument, the message object.

| Register | Arrives when | Argument | Return |
|---|---|---|---|
| `DotSIP::onCall($fn)` | A call asks for its plan: `dotsip.route` with event `incoming`, `outgoing`, `callback` | `DotSIPRouteRequest` | plan — **always** |
| `DotSIP::onTransferFailed($fn)` | A transfer, forward or dial found nobody | `DotSIPRouteRequest` | plan \| `null` |
| `DotSIP::onMenuInput($fn)` | A `menu` collected digits | `DotSIPRouteRequest` | plan \| `null` |
| `DotSIP::onAnnounceDone($fn)` | An `announce` with `then('ask')` has played | `DotSIPRouteRequest` | plan \| `null` |
| `DotSIP::onAgentRequest($fn)` | The agent escalated | `DotSIPRouteRequest` | plan \| `null` |
| `DotSIP::onEnded($fn)` | The call is over | `DotSIPRouteRequest` | nothing |
| `DotSIP::onTool($id, $fn)` | The agent uses the tool with that id | `DotSIPToolCall` | tool reply — **always** |
| `DotSIP::onAnyTool($fn)` | A tool that has no function of its own | `DotSIPToolCall` | tool reply — **always** |
| `DotSIP::onDtmf($fn)` | A `gather` with `callbackUrl()` finished and no digit branch matched | `DotSIPDtmfCallback` | plan (takes the call over) \| `null` |
| `DotSIP::onHook($fn)` | A `hook` command of the plan ran | `DotSIPHookCallback` | plan \| `null` |
| `DotSIP::onLine($fn)` | Before a `transfer` that has a `callbackUrl()` | `DotSIPLineCallback` | plan (the transfer is not sent) \| `null` |
| `DotSIP::onTransferResult($fn)` | A `transfer`, `dial` or `queue` that has a `callbackUrl()` found nobody: a transfer that was sent failed, a dial (either mode) reached nobody, a queue wait ran out. A success is never posted. A line that is busy or offline **before** a transfer is reported by `dotsip.line` only | `DotSIPTransferResultCallback` | plan \| `null` |
| `DotSIP::onDial($fn)` | A **parallel** `dial` with `callbackUrl()` connected. A sequence dial that connects posts nothing | `DotSIPDialCallback` | plan \| `null` |
| `DotSIP::onRecording($fn)` | A `record` command finished | `DotSIPRecordingCallback` | plan \| `null` |

A function is anything callable; in a module use `[Desk::class, 'incoming']`.

### `DotSIPRouteRequest`

| Method | Value |
|---|---|
| `callId()` | Id of the call — the key for everything you store |
| `event()` | `incoming`, `outgoing`, `callback`, `transfer_failed`, `announce_done`, `menu_input`, `agent_request`, `ended`, or `null` |
| `direction()` | `inbound` (also an own phone that dials out), `outbound`, `callback` |
| `caller()` | `->number()`, `->name()`, `->rights()`, `->groups()`. `rights()` is `null` except on `agent_request` — **you** assign the right in the reply |
| `dialed()` | What was dialed. When an own phone dials, the destination |
| `sipPhone()` | Object (`->user()`, `->name()`) when one of DotSIP's own phones is calling, on the **first** ask only; else `null` |
| `sipAccount()` | The SIP account of the call (`->id()`), or `null` |
| `route()` | Id of the route row |
| `history()` | Earlier outcomes on this call, oldest first: `->action()`, `->phone()`, `->status()`, `->digits()`, `->agent()` |
| `reason()`, `phone()`, `digits()` | Set on `transfer_failed`, `announce_done`, `menu_input`, `agent_request`, `callback` |
| `parentCallId()` | On `callback`: the call that scheduled it |
| `durationS()`, `endReason()` | On `ended` |

### `DotSIPToolCall`

| Method | Value |
|---|---|
| `tool()` | The tool id |
| `arguments()` / `argument($name, $default)` | What the model sent. **Untrusted** |
| `invocationId()` | Id of this use of the tool. The same id may arrive twice — do the work once |
| `callId()`, `caller()` | The call; `caller()->rights()` is the right of the call |

Callbacks: `DotSIPDtmfCallback` `digits()`, `timeout()`; `DotSIPHookCallback` `event()`; `DotSIPLineCallback` `phone()`, `status()` (`idle`, `busy`, `unavailable`, `unknown`); `DotSIPTransferResultCallback` `phone()`, `status()` (`no_answer`, `failed`, `busy`, `timeout`); `DotSIPDialCallback` `phone()`, `status()`; `DotSIPRecordingCallback` `file()`, `digits()`. All have `callId()` and `caller()`.

Every message also has `->get('caller.number')` (a path, `null` when missing) and `->raw()` (the whole array) for a field the part has no method for yet.

---

## 6. Plans — `DotSIP::routeReply()`

A plan is one chain. A command method adds the command; the setters after it belong to that command; the next command method starts the next command.

```php
return DotSIP::routeReply()
    ->answer()
    ->play()->media('welcome.wav')
    ->agent((string) Config::module('Phone', 'agent'))->rights((string) Config::module('Phone', 'right'));
```

| Command | Setters | Note |
|---|---|---|
| `answer()` | — | Picks up. Does not start an agent |
| `agent($id)` | `rights($id)`, `user($name)`, `prompt($text)` | Starts the voice agent. **Closes the list** — nothing may follow |
| `play()` | `media($file)` \| `url($url)`, `bargeIn(bool)` | Plays a WAV |
| `announce()` | `media($file)` \| `audioUrl($url)`, `then('hangup'\|'ask')` | `ask` → event `announce_done` |
| `menu()` | `media()` \| `audioUrl()`, `digitsMax()`, `timeoutS()`, `terminator()`, `bargeIn()` | Digits come back as event `menu_input` |
| `gather()` | `maxDigits()`, `timeoutMs()`, `finishOn()`, `digit($key, $plan)`, `callbackUrl()`, `wait()` | Needs a digit branch or a `callbackUrl()` (→ `dotsip.dtmf`). Key `'timeout'` is the no-input branch |
| `transfer($phone)` | `timeoutMs()`, `onBusy($plan)`, `onFail($plan)`, `callbackUrl()`, `wait()` | To one extension |
| `dial()` | `phones([..])`, `phone()`, `group()`, `mode('sequence'\|'parallel')`, `media()`, `timeoutMs()`, `onFail($plan)`, `callbackUrl()`, `wait()` | Rings up to 8 phones, connects the one that answers |
| `queue()` | `group()`, `phones()`, `phone()`, `media()`, `timeoutMs()`, `onFail($plan)`, `callbackUrl()`, `wait()` | Holds the caller until a phone is free |
| `forward($account, $number)` | `display()`, `timeoutMs()` | Dials an **outside** number through a SIP account |
| `room($room)` | `mode('talk'\|'listen'\|'whisper'\|'hold')`, `coach()`, `onFail($plan)` | Conference room |
| `hook($url)` | `event($name)`, `wait(bool)` | Posts `dotsip.hook` |
| `record()` | `timeoutMs()`, `finishOn()`, `callbackUrl()`, `wait()` | One slice (voicemail) → `dotsip.recording` |
| `waitMs($ms)` | — | Pause |
| `reject()` | `reason('busy'\|'rejected'\|'capacity'\|'policy')` \| `sipCode(404\|480\|486\|603)` | Refuses a ringing call |
| `hangup()` | `reason()`, `sipCode()`, `announce(['media' => $file])` \| `announce($url)` | Ends the call |
| `->recording(DotSIP::replyRecording(true)->name($name))` | on the plan | Whether this call is recorded. `replyRecording(false)->overwriteglobal(true)` turns the global recording off |
| `DotSIP::noPlan()` | — | The empty reply `{}` |

Rules the builders enforce (a broken one throws `DotSIPInvalidReplyException`; `->rule()` and `->field()` name it):

- At most 32 commands, nested lists (`onFail`, `onBusy`, `digit`) two levels deep, 64 KB.
- `media` is a **file name** in the media folder of DotSIP: letters, digits, `.`, `_`, `-`, ending `.wav`. No path, no other format.
- Every URL (`callbackUrl`, `hook`, `url`, `audioUrl`) is an absolute `http://` / `https://` address. Build it from `Config::module('<Module>', 'publicUrl')` — **never** from the `Host` header.
- `wait()` on a step with a callback: `true` (the default) makes DotSIP wait for the answer and run the plan it returns; `wait(false)` posts and goes on — whatever the function returns is thrown away.
- Numbers are checked against their range (`transfer` `timeoutMs`: 200 to 120000).
- A field the part does not know yet: `->set('field_name', $value)` on the step.

### Recipes

```php
// Closed: say it and end the call.
DotSIP::routeReply()->answer()->announce()->media('closed.wav')->then('hangup');

// Busy line without picking up.
DotSIP::routeReply()->reject()->reason('busy');

// Reception first, the agent when nobody takes it.
DotSIP::routeReply()->answer()
    ->transfer('101')->timeoutMs(20000)
        ->onBusy(DotSIP::routeReply()->agent('agent-desk')->prompt('The line is busy. Offer a call back.'))
        ->onFail(DotSIP::routeReply()->agent('agent-desk')->prompt('Nobody answered. Offer a call back.'));

// Menu with branches inside the plan (no second request).
DotSIP::routeReply()->answer()
    ->play()->media('menu.wav')->bargeIn(true)
    ->gather()->maxDigits(1)->timeoutMs(8000)
        ->digit('1', DotSIP::routeReply()->transfer('101'))
        ->digit('2', DotSIP::routeReply()->queue()->group('sales')->media('hold.wav')->timeoutMs(60000))
        ->digit('timeout', DotSIP::routeReply()->agent('agent-desk'))
    ->agent('agent-desk');

// Menu decided by PHP: the digits come back as event menu_input.
DotSIP::routeReply()->answer()->menu()->media('menu.wav')->digitsMax(1)->timeoutS(8);
DotSIP::onMenuInput(function ($ask) {
    return $ask->digits() === '1' ? DotSIP::routeReply()->transfer('101') : null;
});

// Ring the whole reception at once.
DotSIP::routeReply()->answer()->dial()->group('reception')->mode('parallel')->media('hold.wav')->timeoutMs(25000);

// Voicemail.
DotSIP::routeReply()->answer()
    ->play()->media('leave-message.wav')
    ->record()->timeoutMs(60000)->finishOn('#')->callbackUrl(Desk::hookUrl())
    ->hangup();
```

**An own phone that dials** arrives as `direction` `inbound` with `sipPhone()` set and the destination in `dialed()`. DotSIP connects nothing by itself: another extension → `dial()->phones([$dialed])`; an outside number → `forward($account, $dialed)`. `dial()->number()` only sends a SIP REFER and places no call.

---

## 7. Tool replies — `DotSIP::toolReply()`

```php
// Facts + the sentence the agent says.
return DotSIP::toolReply()
    ->ok(['day' => 'monday', 'hours' => '8:00 to 16:00'])
    ->message('On Monday we are open from 8:00 to 16:00.');

// A failure the agent can explain. `do`, `call`, `agent`, `prompt` are refused on an error reply.
return DotSIP::toolReply()->error('order_not_found')->message('I cannot find an order with that number.');
```

| Method | What DotSIP does | Effect the tool row needs |
|---|---|---|
| `ok($result)` / `error($code)` | Start. `$result` is an array with string keys, or nothing | — |
| `message($sentence)` | The sentence the agent says | — |
| `transfer($phone)` | Transfers to an extension after the sentence. Checks the line first | `transfer` |
| `queue()` + `phone()` \| `phones([..])` \| `group()`, `timeoutMs()` | Waits for a free extension, then transfers | `queue` |
| `callback()` + `delaySeconds(0..1800)` | Calls the caller back after this call ends. The number is not sent by you | `callback` |
| `call($plan)` | One route command: `transfer`, `forward`, `place`, `hangup`, `announce` | `transfer` |
| `agent($id)` | The call goes on with another agent, same right | `switch-agent` |
| `prompt($text)` | An extra instruction for the rest of the call | `prompt` (or `switch-agent`) |
| `set($name, $value)` | An extra field the model reads | — |

One reply carries **one** of `transfer()`, `queue()`, `callback()`, `call()`.

The part refuses, with `DotSIPInvalidReplyException`, what DotSIP itself would refuse or silently drop:

- the keys `extension`, `klapka`, `sip_uri`, `target_uri`, `refer_uri`, `uri`, `extension_status_resource`, `phone_e164`, `e164`, `dest_uri` anywhere in the reply, and any text that starts with `sip:`, `sips:` or `tel:`;
- a `result` that is a list, a reply over 32768 bytes, `message()` together with a `message` key in the result;
- `set('rights', …)` — a tool cannot change the right of the call.

The key `phone` inside `result` is **not** refused, and the agent will read it aloud. Law 13 still forbids it.

### The tool row and its schema

The model sees the tool through its row in DotSIP: `id`, `description`, `parameters`, `rights`, `endpoint`. The descriptions are **read by the model** — they say when to use the tool and how to fill each value. **MUST NOT** put a URL, a token or a number into a description.

```php
DotSIP::use($name)->tools()->create([
    'id'          => 'opening_hours',
    'description' => 'Returns the opening hours of one day. Use it when the caller asks when the office is open.',
    'endpoint'    => Desk::hookUrl(),
    'rights'      => ['right-1'],
    'parameters'  => DotSIP::toolParameters()
        ->enum('day', ['monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday'], 'The day the caller asks about, in English, lower case.')
        ->dotsipEffects(['read'])
        ->toArray(),
]);
```

| Builder | |
|---|---|
| `string($name, $description)`, `integer()`, `number()`, `boolean()` | One property |
| `enum($name, $values, $description)` | A closed set of strings — prefer it; the handler still whitelists |
| `object($name, $properties, $description)`, `property($name, $schema)` | Nested / raw JSON schema |
| `dotsipEffects([...])` | `read`, `business-write`, `transfer`, `queue`, `callback`, `switch-agent`, `prompt` |
| `dotsipWait(false)` | Background tool: the agent does not wait for the answer |

Every property is **required** for the model (the builder writes that). For a value that may be empty, say in the description to send `""`. A tool is offered on a call only when the agent lists it **and** the row lists the exact right of the call.

### Idempotent write tool

```php
public static function toolBookSlot($call)
{
    try {
        $slot = (string) $call->argument('slot', '');
        if (!preg_match('/^\d{4}-\d{2}-\d{2} \d{2}:\d{2}$/', $slot)) {
            return DotSIP::toolReply()->error('invalid_slot')->message('I did not catch the date and time.');
        }

        // Why: the same invocation_id can arrive twice after a network error. The ledger is a table of this
        // module with a UNIQUE key on the id; it runs the closure once and returns the stored outcome after that.
        $booked = Ledger::once((string) $call->invocationId(), function () use ($slot, $call) {
            return Bookings::reserve($slot, $call->callId());
        });

        return $booked === true
            ? DotSIP::toolReply()->ok(['slot' => $slot])->message('Your appointment is booked.')
            : DotSIP::toolReply()->error('slot_taken')->message('That time is no longer free.');
    } catch (\Throwable $e) {
        Report::caught('Phone:Desk@toolBookSlot', 'phone.dotsip.tool.book_slot', $e, 'error', ['call_id' => $call->callId()]);
        return DotSIP::toolReply()->error('temporarily_unavailable');
    }
}
```

`Ledger` and `Bookings` are libraries of **your** module ([06](06-DATABASE.md), [07](07-SCHEMA-AND-INSTALL.md)); the part has no storage.

---

## 8. Calling DotSIP — `DotSIP::use($name)->…`

```php
$pbx = DotSIP::use((string) Config::module('Phone', 'dotsip'));

$result = $pbx->calls()->originate(
    DotSIP::originate($number)                      // digits and + only, at least 3
        ->extension('101')                          // the SIP From user; no handset has to be registered
        ->route('route-desk')                       // after the answer DotSIP asks this route for the plan
        ->idempotencyKey($key)                      // letters, digits, - and _, at most 80
);
$callId = $result->get('call_id');
```

| Resource | Methods |
|---|---|
| `calls()` | `list()`, `all()`, `originate($builder)` |
| `call($id)` | `get()`, `hangup()`, `play($fileOrBuilder)`, `playStop()`, `dtmf($digits)`, `variables($array)`, `gather($builder)`, `gatherStop()`, `record($builder)`, `recordPause()`, `recordResume()`, `recordStop()`, `transcribe($builder)`, `transcript()` |
| `rooms()`, `room($name)` | `list()`, `all()`; `get()`, `join(DotSIP::join($callId)->mode('listen'))`, `leave($callId)`, `record()`, `recordStop()`, `transcribe()` |
| `history()` | `list($query)`, `all(DotSIP::historyQuery()->limit(20)->sinceSeconds(600))`, `get($callId)` |
| `recordings()` | `list()`, `all()`, `files(DotSIP::recordingQuery())`, `file($path)` → `->contentType()`, `->size()`, `->body()`, `->save($path)` |
| `events()` | `read(DotSIP::eventQuery($after)->wait(0)->limit(100))` → `->events()`, `->lastSeq()`, `->lost()` |
| `callbacks()`, `callback($jobId)` | `list()`, `all()`; `cancel()` |
| `phone($user)` | `get()` — is the phone registered, is it in a call |
| `tools()`, `tool($id)` · `routes()`, `route($id)` · `agents()`, `agent($id)` · `rights()`, `right($id)` · `groups()`, `group($id)` · `routers()`, `router($id)` · `models()`, `model($id)` | `list()`, `all()`, `create($fields)`; `get()`, `update($fields)`, `delete()` |
| `extensions()`, `extension($user)` | `list()`, `all()`, `create()`; `get()`, `update($fields, $etag)`, `delete($etag)`, `enabled($bool, $etag)`, `cloneAs($fields)` |
| `sipAccounts()`, `sipAccount($id)`, `settings()`, `sipSettings()`, `languages()`, `firewallSip()`, `firewallWeb()`, `builtinPrompts()`, `reasoningEfforts()`, `endpoints()` | System configuration |
| `request($method, $path, $body, $query)` | The way out for an endpoint the part does not know. Nothing is checked |

Field names of `create()` / `update()` are the names of the DotSIP documentation (`snake_case`). An unknown field is refused **before** the request is sent.

**Result.** `->status()`, `->get('items.0.call_id')` (a path, `null` when missing), `->item()`, `->items()`, `->raw()`, `->etag()`, `->header($name)`. `all()` returns the items directly.

**Extensions need the ETag:** `$r = $pbx->extension('101')->get();` then `->update($fields, $r->etag())`. A stale tag throws `DotSIPPreconditionException` — read again and decide.

**The client never retries and never follows a redirect.** A retry is your decision — and only with an idempotency key.

### The catch ladder (**MUST**, most specific first)

```php
try {
    // DotSIP::use(...)->...
} catch (DotSIPValidationException $e) {
    // Refused by the part before anything was sent: a value breaks a documented rule.
    Report::caught($source, $operation, $e, 'info', ['field' => $e->field(), 'rule' => $e->rule()]);
    return ['status' => 0, 'message' => 'The number is not valid.', 'field' => 'number'];
} catch (DotSIPConflictException $e) {
    // 409: already_calling, a duplicate id. An expected outcome.
    Report::caught($source, $operation, $e, 'info', ['http' => $e->status(), 'error' => $e->error()]);
    return ['status' => 0, 'message' => 'This number is being called already, or it could not be reached.'];
} catch (DotSIPApiException $e) {
    // DotSIP answered with an error status.
    Report::caught($source, $operation, $e, 'error', ['http' => $e->status(), 'error' => $e->error()]);
    return ['status' => 0, 'message' => 'The phone system refused the request.'];
} catch (DotSIPException $e) {
    // No answer at all (transport), or the installation is not configured.
    Report::caught($source, $operation, $e, 'error');
    return ['status' => 0, 'message' => 'The phone system does not answer. Try again in a moment.'];
} catch (\Throwable $e) {
    Report::caught($source, $operation, $e, 'error');
    return ['status' => 0, 'message' => 'The request could not be completed.'];
}
```

| Exception | When | Read |
|---|---|---|
| `DotSIPConfigurationException` | Unknown name, missing token, bad URL | message |
| `DotSIPInvalidRequestException` / `DotSIPInvalidReplyException` (both `DotSIPValidationException`) | A value breaks a rule, before sending / while building a reply | `rule()`, `field()`, `allowed()` |
| `DotSIPBadRequestException` 400 | DotSIP refused a field | `error()`, `field()`, `apiMessage()` |
| `DotSIPUnauthorizedException` 401 | Wrong API key | |
| `DotSIPForbiddenException` 403 | The API key may not do this. `forbidden`: a scope is missing, or the firewall of the key does not allow the address of this server. `transport`: the key is used over another transport than it was created for | `error()` |
| `DotSIPNotFoundException` 404 | Unknown id. For a call: `unknown_call` — DotSIP knows live calls and the last 500 that ended | `error()` |
| `DotSIPConflictException` 409 | `already_calling`, duplicate id, row in use | `error()` |
| `DotSIPPreconditionException` 412 / 428 | Stale or missing ETag | |
| `DotSIPPayloadTooLargeException` 413, `DotSIPRateLimitException` 429 | Body over 64 KB; more than 120 configuration requests a minute from one key | |
| `DotSIPServerException` 5xx | DotSIP failed | |
| `DotSIPTransportException` | No answer: refused, timeout, TLS | message |

All API exceptions extend `DotSIPApiException` (`status()`, `error()`, `apiMessage()`, `field()`, `body()`); everything extends `DotSIPException`. **MUST NOT** show `getMessage()` to the user — it is technical text for the catch bus.

**Scopes of the API key** (ask the operator for the smallest set): `calls:originate` (originate), `calls:control` (live calls, rooms, events, callbacks), `recordings:read` (history, recordings, transcripts), `config:read`, `config:write` (routes, agents, extensions, groups, rights), `tools:write` (tools, routers), `credentials:write`, `system:write`.

**Serving a recording to a browser** follows [48](48-UPLOADER.md) §5: a logged-in GET action, `Auth::can`, then `$file = $pbx->recordings()->file($path)` and `Response::contentType()` — never a public link, never the DotSIP address in the page.

---

## 9. Provisioning — the rows your module needs in DotSIP

The route row and the tool rows point at **your** webhook URL, so the module writes them itself: one library method, run by an administrator action (after install, after `publicUrl` or the secret changed). It reads the row; on `DotSIPNotFoundException` it creates, otherwise it updates — safe to run again. **MUST NOT** run it on every request or from `initialize()`.

The agent rows, the voice keys, the SIP accounts and the API key are set up by a person in the DotSIP administration; do not create them from a module unless the user asked for it. Sample: [EX-19](examples/EX-19-dotsip-telephony.md) §8.

---

## 10. Traps (verified)

| Trap | Reality |
|---|---|
| `DotSIPConfig::create(...)` or `DotSIPRouteRequest::EVENT_ENDED` before any `DotSIP::…` call | `Class not found`, HTTP 500. Touch `DotSIP::` first (law 3) |
| Controller named `Dotsip` in a file that imports the part | Fatal: the name is already in use. Name it `Webhook` |
| Webhook under `/api/v1/auth/…` or `/api/v1/noauth/…` | The CRC prefix answers 403; DotSIP runs the failover on **every** call |
| `ajaxReply([...])` as the webhook answer | The body is base64 text with `text/html` — not JSON for DotSIP → failover |
| `->throttle([60 => 2])` on the webhook | Never trips: DotSIP sends no cookie, each request starts an empty session |
| `->throttle(['per_minute' => 10])` anywhere | The key must be **seconds**. A word gives a warning and no limit on PHP 7.4, a `TypeError` on PHP 8. Write `[60 => 10]` |
| A handler returns an array "that looks like the JSON" | `500 no_reply`. Return the builder object |
| A command after `agent()` | `DotSIPInvalidReplyException` → `500 handler_failed`. `agent` closes the list |
| `hangup()->announce('bye.wav')` | A string is a URL. A stored file is `->announce(['media' => 'bye.wav'])` |
| `media('hello.mp3')`, `media('../x.wav')`, `callbackUrl('/api/…')` | Refused: a `.wav` file name; an absolute `http(s)` URL |
| `toolReply()->ok(['extension' => '101'])` | Throws → 500 → the agent hears that the tool failed |
| `toolReply()->error('x')->transfer('101')` | Refused: an action runs only on `ok` |
| `transfer()` in a reply of a tool whose row lacks the effect `transfer` | DotSIP drops it silently; the caller hears the sentence and nothing happens. Check the row |
| `DotSIP::use('https://pbx…')` | One string is a name → `DotSIPConfigurationException`. Pass the token too |
| `DotSIP::calls()` when only named installations exist | "No DotSIP installation is connected yet". Use `DotSIP::use($name)->calls()` |
| `Config::set('dotsip', …)` after the name was used | Not seen in this request. Config belongs to `app/config.php` |
| `dial()->number('+421…')` to reach an outside number | Sends a REFER, places no call. Use `forward($account, $number)` |
| `$ask->sipPhone()` on a later event | `null` after the first ask — decide on the first ask |
| `$ask->caller()->rights()` in `onCall()` | `null`. The right is what **you** put into `->rights()` |
| `originate` answers 409 | `already_calling` — expected, severity `info`, a calm sentence for the user |
| An API call inside a handler with the default timeout | 10 s is longer than the 5 s DotSIP waits. Set `timeout` 3 in the config, or do not call the API there |
| A test message without `caller.name` / `caller.rights` | `400 invalid_message`. Send the whole shape (§11) |
| Number from `$request->data()` | The protected copy rewrites characters. Read `data(true)` — `+` stays `+` |

---

## 11. Testing without a phone

`DotSIP::dispatch($json)` is `handle()` without HTTP: text in, `->status()` and `->body()` out. `DotSIP::reset()` forgets every installation and every function.

```php
DotSIP::reset();
Desk::register();
$answer = DotSIP::dispatch('{"format":"dotsip.route","format_version":1,"direction":"inbound","call_id":"c-1",'
    . '"sip_account":null,"sip_phone":null,"dialed":"101","route":"route-desk",'
    . '"caller":{"number":"+421901234567","name":null,"rights":null,"groups":[]}}');
// $answer->status() === 200
// $answer->body()   === '{"format_version":2,"commands":[{"do":"answer"},{"do":"agent","agent":"agent-desk","rights":"right-1"}]}'
```

A tool call (all three `caller` keys shown are required):

```json
{"format":"dotsip.tool-call","format_version":1,"call_id":"c-1","tool":"opening_hours",
 "arguments":{"day":"monday"},"invocation_id":"inv-1","tool_call_id":"inv-1",
 "caller":{"number":"+421901234567","name":null,"rights":"right-1"}}
```

Over HTTP, the way DotSIP sends it:

```powershell
curl.exe -s -X POST -H "Content-Type: application/json; charset=utf-8" -H "User-Agent: DotSIP-Route/1" --data-binary "@route.json" "https://app.example.com/api/v1/dotsip/Phone/THE_SECRET"
```

Check: the right secret → 200 + plan; a wrong secret → 404; a thrown handler → 500 **and** a `dotapp.catch` event.

---

## 12. Checklist

- [ ] Everything DotSIP is built with the part: no hand-made JSON, no `HttpHelper` / cURL to DotSIP, `app/parts/DotSIP.php` untouched
- [ ] API key only in `app/config.php` (`Config::set('dotsip', …)`); the module holds the name; `verify_tls` on; `publicUrl` is `https://`
- [ ] Webhook: `POST /api/v1/dotsip/{Module}/{token}`, in `initializeRoutes()`, registered only with a secret, `hash_equals`, 404 on refusal, no CRC, no login, no `->throttle()`
- [ ] Action returns `DotSIP::handle($request)`; functions registered there through one library method; `lastException()` reported
- [ ] `onCall()` always returns a plan; tools always return a tool reply; every handler has `try/catch` → catch bus → degraded valid reply
- [ ] No slow work in a handler; API timeout below 5 s if a handler calls the API
- [ ] Nothing from a message steers a call: ids from `Config` / own tables; tool arguments validated; `caller.number` never treated as identity
- [ ] Tool `result` has no extension / number / URI; every used effect is listed on the tool row; write tools dedupe on `invocationId()`
- [ ] Dialing actions: login + CRC prefix, `Auth::can`, `->throttle([seconds => n])`, number from `data(true)`, `idempotencyKey()`
- [ ] API calls use the catch ladder; `getMessage()` never reaches the user; 409 is `info`
- [ ] No body, transcript, secret or key in logs, catch payloads or hooks; recordings served only behind a rights check
- [ ] Route row has a failover agent; provisioning is one re-runnable admin action
- [ ] Plan records the ASK answers: installations, public URL, agent / right / tools / effects, who may dial, recording and retention
