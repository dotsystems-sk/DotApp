# EX-19 — DotSIP telephony module (webhook, voice-agent tools, click-to-call)

Canonical law: [50-DOTSIP.md](../50-DOTSIP.md). Routing: [03](../03-MODULES-AND-ROUTING.md). Catch bus: [18](../18-ERROR-HANDLING-AND-RETURN-VALUES.md) §9. Hooks: [41](../41-MODULE-HOOKS.md).

A complete module `Phone`. It was run inside the framework on PHP 7.4 (the builders also on PHP 8.3); the outputs in §10 are the real ones.

What it does:

- answers the **one URL DotSIP posts to**: gives a customer the voice agent, connects a colleague who dials from an own phone, serves two agent tools (`opening_hours` reads, `connect_reception` transfers);
- lets a logged-in operator **place a call** (the agent calls a number);
- writes its **route and tool rows** into DotSIP on request.

| File | Role |
|---|---|
| `app/config.php` | The API key and the two values only the operator knows |
| `module.init.php` | Defaults, the webhook route, the operator routes, the wake list |
| `Middleware/DotsipGate.php` | The wall of the webhook: secret + optional IP allow list |
| `Middleware/Gate.php` | Login + CRC of the browser API (the usual prefix gate) |
| `Controllers/Webhook.php` | `return DotSIP::handle($request);` |
| `Libraries/Desk.php` | The dialplan and the tools — every function DotSIP's messages reach |
| `Controllers/Calls.php` | Operator actions: dial, set up |
| `Libraries/Provision.php` | Creates / updates the rows in DotSIP |
| `Libraries/Report.php` | The catch-bus helper |
| `.hooks` | The hook this module fires |

Create the module and the files with dotapper ([02](../02-DOTAPPER-CLI.md)); do not hand-create the folder.

---

## 1. `app/config.php`

```php
// One key is one DotSIP installation. The API key lives here and nowhere else.
Config::set('dotsip', 'default', [
    'base_url' => 'https://pbx.example.com:19555',
    'token'    => 'PASTE_THE_API_KEY',
    'timeout'  => 5,
]);

// php -r "echo rtrim(strtr(base64_encode(random_bytes(32)), '+/', '-_'), '=');"
Config::module('Phone', 'webhookToken', 'PASTE_43_URL_SAFE_CHARACTERS');
Config::module('Phone', 'publicUrl', 'https://app.example.com');

// Optional second wall: only DotSIP's address may post.
// Config::module('Phone', 'webhookAllow', ['203.0.113.10/32']);
```

Without `webhookToken` the webhook route is **not registered** — the module boots, the URL answers 404.

---

## 2. `module.init.php`

```php
<?php
namespace Dotsystems\App\Modules\Phone;

use Dotsystems\App\Parts\Auth;
use Dotsystems\App\Parts\Config;
use Dotsystems\App\Parts\Router;

/**
 * Phone — the telephone desk of the application, built on DotSIP.
 *
 * Owns the one URL DotSIP posts to (route asks, tool calls, plan callbacks) and the
 * logged-in actions that ask DotSIP to do something with a call.
 */
class Module extends \Dotsystems\App\Parts\Module
{
    /**
     * Every default this module owns. app/config.php wins.
     *
     * @return void
     */
    public static function defaultSettings()
    {
        Config::module('Phone', 'prefix') ?? Config::module('Phone', 'prefix', '/Phone');
        // Why: the name of the installation in Config::set('dotsip', <name>, [...]). The API key itself never lives in a module.
        Config::module('Phone', 'dotsip') ?? Config::module('Phone', 'dotsip', 'default');
        // Why: the secret path segment of the webhook. Empty means "not configured" and the webhook is not registered.
        Config::module('Phone', 'webhookToken') ?? Config::module('Phone', 'webhookToken', '');
        // Why: optional second wall. IPv4 rules for $request->firewall(); an empty list means the secret is the only wall.
        Config::module('Phone', 'webhookAllow') ?? Config::module('Phone', 'webhookAllow', []);
        // Why: DotSIP needs an absolute address of this application for callback_url. It is never taken from the Host header.
        Config::module('Phone', 'publicUrl') ?? Config::module('Phone', 'publicUrl', '');
        // Why: ids of rows that exist in DotSIP (agent, right, extension). The operator names his own in app/config.php.
        Config::module('Phone', 'agent') ?? Config::module('Phone', 'agent', 'agent-desk');
        Config::module('Phone', 'right') ?? Config::module('Phone', 'right', 'right-1');
        Config::module('Phone', 'reception') ?? Config::module('Phone', 'reception', '101');
        Config::module('Phone', 'route') ?? Config::module('Phone', 'route', 'route-desk');
        Config::module('Phone', 'trunk') ?? Config::module('Phone', 'trunk', 'trunk-main');
        // Why: a dialed number of at most this many digits is another extension; a longer one leaves through the trunk.
        Config::module('Phone', 'extensionDigits') ?? Config::module('Phone', 'extensionDigits', 4);
    }

    public function initialize($dotApp)
    {
        self::defaultSettings();

        $authApi = '/api/v1/auth/Phone';
        $hook = '/api/v1/dotsip/Phone';

        // Section: machine endpoint DotSIP posts to. No browser, no session, no CRC.
        // Why: fail closed. Without a configured secret the URL does not exist.
        if (Config::module('Phone', 'webhookToken') !== '') {
            Router::post($hook . '/{token}', 'Phone:Webhook@dotsip!')
                ->before('#Phone:DotsipGate@secret!');
        }

        // Section: logged-in actions of the operator (browser, dotapp.js, CRC).
        Router::before(['POST'], [$authApi, $authApi . '/*'], '#Phone:Gate@loginAndCrc!');
        if (Auth::isLogged() === true) {
            Router::post($authApi . '/calls/dial', 'Phone:Calls@dial!', Router::STATIC_ROUTE)
                ->throttle([60 => 6, 3600 => 60]);
            Router::post($authApi . '/setup/sync', 'Phone:Calls@setup!', Router::STATIC_ROUTE)
                ->throttle([60 => 3]);
        }
    }

    public function initializeRoutes()
    {
        self::defaultSettings();
        // Own prefixes only. The DotSIP family is listed, or the module sleeps while a call asks for its plan.
        return [
            '/Phone', '/Phone/*',
            '/api/v1/auth/Phone', '/api/v1/auth/Phone/*',
            '/api/v1/dotsip/Phone/*',
        ];
    }

    public function initializeCondition($routeMatch)
    {
        return $routeMatch;
    }
}

new Module($dotApp);
```

- The webhook is **not** under `/api/v1/auth/…`: that prefix has the CRC gate, and DotSIP has no token to send.
- No `Router::STATIC_ROUTE` on the webhook (the path has `{token}`); no `->throttle()` (it could never trip — DotSIP sends no cookie).
- `->throttle()` on the operator routes takes **seconds** as keys: `[60 => 6, 3600 => 60]`.

---

## 3. `Middleware/DotsipGate.php` and `Middleware/Gate.php`

```php
<?php
namespace Dotsystems\App\Modules\Phone\Middleware;

use Dotsystems\App\Parts\Config;
use Dotsystems\App\Parts\Response;

/**
 * The wall in front of the DotSIP webhook.
 */
class DotsipGate extends \Dotsystems\App\Parts\ModuleMiddleware
{
    /**
     * CRCchecking — none (DotSIP is not a browser: no session, no CRC token).
     *
     * Lets a request through only when it carries the secret path segment and, when
     * an allow list is configured, comes from an allowed address.
     *
     * @param  object $request The framework request.
     * @return Response|null   404 stops the pipeline; null lets the controller run.
     */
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
            // Why: default false = an address no rule names is refused.
            if ($request->firewall($allow, (string) ($_SERVER['REMOTE_ADDR'] ?? ''), false) !== true) {
                return new Response(404, '');
            }
        }
    }
}
```

```php
<?php
namespace Dotsystems\App\Modules\Phone\Middleware;

use Dotsystems\App\Parts\Auth;
use Dotsystems\App\Parts\Response;

/**
 * Login and CRC walls of the browser API of this module.
 */
class Gate extends \Dotsystems\App\Parts\ModuleMiddleware
{
    /**
     * CRCchecking — this hook, for every POST under /api/v1/auth/Phone (the action MUST NOT check again).
     *
     * Stops a POST that has no valid one-time token or no logged-in user.
     *
     * @param  object $request The framework request.
     * @return Response|null   403 stops the pipeline.
     */
    public static function loginAndCrc($request)
    {
        if ($request->crcCheck() === false || !Auth::isLogged()) {
            return new Response(403, 'Forbidden');
        }
    }
}
```

---

## 4. `Libraries/Report.php` — the catch-bus helper

```php
<?php
namespace Dotsystems\App\Modules\Phone\Libraries;

use Dotsystems\App\Parts\Auth;
use Dotsystems\App\Parts\Events;
use Dotsystems\App\Parts\Logger;

/**
 * The one catch-bus helper of the module (AIRULES 18 §9).
 */
class Report
{
    /**
     * Reports one caught failure to the catch bus and the log.
     *
     * @param  string          $source    'Phone:Webhook@dotsip'
     * @param  string          $operation Stable slug, e.g. 'phone.dotsip.route'
     * @param  \Throwable|null $e         The caught throwable, or null for a failure branch
     * @param  string          $severity  'error' (aborted) or 'info' (recovered / expected)
     * @param  array           $context   Ids and counts only. Never the API key, the webhook secret, a transcript or a body.
     * @param  string          $message   Technical text of a failure branch without a throwable
     * @return void
     */
    public static function caught($source, $operation, $e = null, $severity = 'error', $context = [], $message = '')
    {
        $payload = [
            'severity'  => $severity,
            'module'    => 'Phone',
            'source'    => $source,
            'operation' => $operation,
            'message'   => $e instanceof \Throwable ? $e->getMessage() : (string) $message,
            'exception' => $e instanceof \Throwable ? get_class($e) : null,
            'code'      => $e instanceof \Throwable ? $e->getCode() : 0,
            'file'      => $e instanceof \Throwable ? $e->getFile() : __FILE__,
            'line'      => $e instanceof \Throwable ? $e->getLine() : __LINE__,
            'time'      => microtime(true),
            'context'   => $context,
            'user_id'   => Auth::isLogged() ? Auth::userId() : null,
        ];

        try {
            Events::trigger('dotapp.catch', $payload);
            Events::trigger('dotapp.catch.' . $severity, $payload);
        } catch (\Throwable $busError) {
            // Why: a broken listener must not replace the answer a live call is waiting for.
            Logger::use()->error('catch bus listener failed', ['msg' => $busError->getMessage()]);
        }

        Logger::use()->{$severity === 'info' ? 'warning' : 'error'}($operation, $payload);
    }
}
```

`context` carries ids only. Never the API key, the webhook secret, a message body or a transcript.

---

## 5. `Controllers/Webhook.php`

```php
<?php
namespace Dotsystems\App\Modules\Phone\Controllers;

use Dotsystems\App\Modules\Phone\Libraries\Desk;
use Dotsystems\App\Modules\Phone\Libraries\Report;
use Dotsystems\App\Parts\DotSIP;

/**
 * The one URL DotSIP posts to.
 */
class Webhook extends \Dotsystems\App\Parts\Controller
{
    /**
     * CRCchecking — none (machine endpoint; the wall is #Phone:DotsipGate@secret! on the route).
     *
     * Answers one message DotSIP posted: a route ask, a tool call or a callback of a running plan.
     *
     * @param  object $request The framework request.
     * @return \Dotsystems\App\Parts\Response The status and JSON DotSIP reads. Never ajaxReply, never HTML.
     */
    public static function dotsip($request)
    {
        // Section: POST /api/v1/dotsip/Phone/{token}
        // Why: the functions are registered here, not in initialize(), so other URLs of the module do not load the part.
        Desk::register();

        $response = DotSIP::handle($request);

        // Why: handle() never throws. A function that threw was answered 500 so DotSIP runs its failover;
        // the failure still has to reach the catch bus, or nobody ever learns about it.
        $failed = DotSIP::endpoint()->lastException();
        if ($failed !== null) {
            Report::caught('Phone:Webhook@dotsip', 'phone.dotsip.dispatch', $failed, 'error');
        }

        return $response;
    }
}
```

The class is `Webhook`, not `Dotsip` — PHP class names ignore case and `Dotsip` collides with the imported `DotSIP`.

---

## 6. `Libraries/Desk.php` — the dialplan and the tools

```php
<?php
namespace Dotsystems\App\Modules\Phone\Libraries;

use Dotsystems\App\Parts\Config;
use Dotsystems\App\Parts\DotSIP;
use Dotsystems\App\Parts\Events;

/**
 * What the telephone desk answers when DotSIP asks: the dialplan and the tools of the voice agent.
 *
 * Every method here runs while a caller is waiting on the line. No slow work, no HTML, no session.
 */
class Desk
{
    /** Opening hours the agent may say. The keys are the only values the tool accepts. */
    const HOURS = [
        'monday' => '8:00 to 16:00', 'tuesday' => '8:00 to 16:00', 'wednesday' => '8:00 to 16:00',
        'thursday' => '8:00 to 16:00', 'friday' => '8:00 to 14:00', 'saturday' => 'closed', 'sunday' => 'closed',
    ];

    /**
     * Registers one function per message this module answers.
     *
     * @return void
     */
    public static function register()
    {
        DotSIP::onCall([self::class, 'incoming']);
        DotSIP::onTransferFailed([self::class, 'transferFailed']);
        DotSIP::onEnded([self::class, 'ended']);
        DotSIP::onTool('opening_hours', [self::class, 'toolOpeningHours']);
        DotSIP::onTool('connect_reception', [self::class, 'toolConnectReception']);
    }

    /**
     * The absolute address DotSIP posts to; also the `callback_url` of a plan and the `endpoint` of a tool row.
     *
     * @return string Empty when the module is not configured yet.
     */
    public static function hookUrl()
    {
        $base = rtrim((string) Config::module('Phone', 'publicUrl'), '/');
        $token = (string) Config::module('Phone', 'webhookToken');
        // Why: built from Config only. The Host header of a request is chosen by whoever sends the request.
        return ($base === '' || $token === '') ? '' : $base . '/api/v1/dotsip/Phone/' . $token;
    }

    /**
     * The first ask of a call: decides who or what picks it up.
     *
     * @param  \Dotsystems\App\Parts\DotSIPRouteRequest $ask The message DotSIP posted.
     * @return \Dotsystems\App\Parts\DotSIPPlan              The plan DotSIP runs.
     */
    public static function incoming($ask)
    {
        try {
            // About: one call asking for its plan (event incoming, outgoing or callback).
            // Why: sip_phone is set only when one of our own phones dials. That is a colleague, not a customer.
            if ($ask->sipPhone() !== null) {
                return self::fromOwnPhone((string) $ask->dialed());
            }

            // Why: the agent and the right are ids of rows in DotSIP. They come from Config, never from the message.
            return DotSIP::routeReply()
                ->answer()
                ->agent((string) Config::module('Phone', 'agent'))
                ->rights((string) Config::module('Phone', 'right'));
        } catch (\Throwable $e) {
            Report::caught('Phone:Desk@incoming', 'phone.dotsip.route', $e, 'error', ['call_id' => $ask->callId()]);
            // Why: degrade, do not drop. The plain agent still answers the caller.
            return DotSIP::routeReply()->answer()->agent((string) Config::module('Phone', 'agent'));
        }
    }

    /**
     * Connects a colleague to what he dialed. DotSIP connects nothing by itself.
     *
     * @param  string $dialed The digits typed on the phone.
     * @return \Dotsystems\App\Parts\DotSIPPlan
     */
    private static function fromOwnPhone($dialed)
    {
        // Why: typed by a person. Digits with an optional leading + or the call is refused.
        if (!preg_match('/^\+?[0-9]{2,20}$/', $dialed)) {
            return DotSIP::routeReply()->reject()->reason('rejected');
        }

        // Why: a short number is another extension → dial. A long one leaves through the trunk → forward.
        // dial()->number() would only send a REFER; it places no call.
        if (strlen($dialed) <= (int) Config::module('Phone', 'extensionDigits')) {
            return DotSIP::routeReply()->dial()->phones([$dialed])->timeoutMs(25000);
        }

        return DotSIP::routeReply()
            ->forward((string) Config::module('Phone', 'trunk'), $dialed)
            ->timeoutMs(25000);
    }

    /**
     * A transfer or a dial found nobody: gives the call back to the agent.
     *
     * @param  \Dotsystems\App\Parts\DotSIPRouteRequest $ask
     * @return \Dotsystems\App\Parts\DotSIPPlan|null    Null lets the running plan go on.
     */
    public static function transferFailed($ask)
    {
        try {
            return DotSIP::routeReply()
                ->agent((string) Config::module('Phone', 'agent'))
                ->rights((string) Config::module('Phone', 'right'))
                ->prompt('The colleague did not answer. Apologise and offer a call back.');
        } catch (\Throwable $e) {
            Report::caught('Phone:Desk@transferFailed', 'phone.dotsip.route', $e, 'error', ['call_id' => $ask->callId()]);
            return null;
        }
    }

    /**
     * The call is over. DotSIP discards the answer, so nothing is returned.
     *
     * @param  \Dotsystems\App\Parts\DotSIPRouteRequest $ask
     * @return void
     */
    public static function ended($ask)
    {
        // Hook: module.phone.call_ended.hook
        // Why: a CRM or an audit module can keep call history without patching Phone.
        // About: one call that reached this desk has ended.
        // Params: call_id (string), direction (string), duration_s (float|null), end_reason (string|null). No number, no transcript.
        // Use: call history, statistics, follow-up tasks.
        Events::trigger('module.phone.call_ended.hook', [
            'call_id'    => $ask->callId(),
            'direction'  => $ask->direction(),
            'duration_s' => $ask->durationS(),
            'end_reason' => $ask->endReason(),
        ]);
    }

    /**
     * Tool `opening_hours`: the hours of one day. Effect: read.
     *
     * @param  \Dotsystems\App\Parts\DotSIPToolCall $call
     * @return \Dotsystems\App\Parts\DotSIPToolReply
     */
    public static function toolOpeningHours($call)
    {
        try {
            // Why: the arguments were written by a language model that listened to a stranger. Whitelist, never trust.
            $day = strtolower(trim((string) $call->argument('day', '')));
            if (!isset(self::HOURS[$day])) {
                return DotSIP::toolReply()->error('unknown_day')->message('I do not have the opening hours of that day.');
            }

            return DotSIP::toolReply()
                ->ok(['day' => $day, 'hours' => self::HOURS[$day]])
                ->message('On ' . $day . ' we are open ' . self::HOURS[$day] . '.');
        } catch (\Throwable $e) {
            Report::caught('Phone:Desk@toolOpeningHours', 'phone.dotsip.tool.opening_hours', $e, 'error', ['call_id' => $call->callId()]);
            return DotSIP::toolReply()->error('temporarily_unavailable');
        }
    }

    /**
     * Tool `connect_reception`: hands the caller to the reception phone. Effect: transfer.
     *
     * @param  \Dotsystems\App\Parts\DotSIPToolCall $call
     * @return \Dotsystems\App\Parts\DotSIPToolReply
     */
    public static function toolConnectReception($call)
    {
        try {
            // Why: the extension is ours, from Config. It rides in `phone`, never in `result`: the model must not read it aloud.
            return DotSIP::toolReply()
                ->ok()
                ->message('I am connecting you with the reception.')
                ->transfer((string) Config::module('Phone', 'reception'));
        } catch (\Throwable $e) {
            Report::caught('Phone:Desk@toolConnectReception', 'phone.dotsip.tool.connect_reception', $e, 'error', ['call_id' => $call->callId()]);
            return DotSIP::toolReply()->error('temporarily_unavailable');
        }
    }
}
```

What to copy from this file:

- Every function has `try/catch`, reports to the catch bus and **still returns a valid reply**. A customer gets the plain agent, a tool gets an error the agent can apologise for.
- Agent, right, extension and trunk come from `Config`. The only thing taken from the message is `dialed`, and it is validated before it is used.
- `connect_reception` puts the extension into `->transfer()`. The `result` holds nothing the agent must not say.
- `ended()` returns nothing and fires a hook with ids only.

---

## 7. `Controllers/Calls.php` — what a logged-in operator may ask

```php
<?php
namespace Dotsystems\App\Modules\Phone\Controllers;

use Dotsystems\App\DotApp;
use Dotsystems\App\Modules\Phone\Libraries\Provision;
use Dotsystems\App\Modules\Phone\Libraries\Report;
use Dotsystems\App\Parts\Auth;
use Dotsystems\App\Parts\Config;
use Dotsystems\App\Parts\DotSIP;
use Dotsystems\App\Parts\DotSIPApiException;
use Dotsystems\App\Parts\DotSIPConflictException;
use Dotsystems\App\Parts\DotSIPException;
use Dotsystems\App\Parts\DotSIPValidationException;

/**
 * What a logged-in operator asks DotSIP to do.
 */
class Calls extends \Dotsystems\App\Parts\Controller
{
    /**
     * CRCchecking — #Phone:Gate@loginAndCrc! on /api/v1/auth/Phone/* (no crcCheck here).
     *
     * Lets the voice agent call one number (a reminder, a call back).
     *
     * @param  object $request The framework request; the number is in data.number.
     * @return mixed  ajaxReply: HTTP 200, status 0|1, message.
     */
    public static function dial($request)
    {
        // Section: POST /api/v1/auth/Phone/calls/dial — the "Call" button of a contact.
        // About: one outgoing call the logged-in operator starts. A call costs money: rights first, a limit on the route.
        if (!Auth::can(['Phone.dial'])) {
            return DotApp::DotApp()->ajaxReply(['status' => 0, 'message' => 'You may not place calls.'], 200);
        }

        // Why: load() nests the fields under data; data(true) is the original text, so "+" stays "+".
        $posted = $request->data(true)['data'] ?? [];
        $number = preg_replace('/[\s()\-]/', '', (string) ($posted['number'] ?? ''));
        if (!preg_match('/^\+?[0-9]{3,20}$/', $number)) {
            return DotApp::DotApp()->ajaxReply(['status' => 0, 'message' => 'The number is not valid.', 'field' => 'number'], 200);
        }

        return DotApp::DotApp()->ajaxReply(self::place($number, (int) Auth::userId()), 200);
    }

    /**
     * CRCchecking — #Phone:Gate@loginAndCrc! on /api/v1/auth/Phone/* (no crcCheck here).
     *
     * Writes the route and the tools of this module into DotSIP.
     *
     * @param  object $request The framework request.
     * @return mixed  ajaxReply: HTTP 200, status 0|1, message.
     */
    public static function setup($request)
    {
        // Section: POST /api/v1/auth/Phone/setup/sync — the "Set up the phone system" button of the settings page.
        if (!Auth::can(['Phone.admin'])) {
            return DotApp::DotApp()->ajaxReply(['status' => 0, 'message' => 'You may not change the phone system.'], 200);
        }

        return DotApp::DotApp()->ajaxReply(Provision::sync(), 200);
    }

    /**
     * Asks DotSIP for the call and turns every outcome into a reply the page can show.
     *
     * @param  string $number Digits with an optional leading +.
     * @param  int    $userId Who asked; part of the idempotency key only.
     * @return array  status 0|1 + message (+ call when placed).
     */
    public static function place($number, $userId)
    {
        try {
            // Why: a double click or a retry within the same minute gets the first call_id back, not a second call.
            $key = 'phone-' . $userId . '-' . substr(hash('sha256', $number . '|' . floor(time() / 60)), 0, 32);

            // Why: the ids (extension, route) are ours, from Config. After the answer DotSIP asks that route for the
            // plan, so the webhook of this module decides what the call does (Desk::incoming → the agent).
            $result = DotSIP::use((string) Config::module('Phone', 'dotsip'))
                ->calls()
                ->originate(
                    DotSIP::originate($number)
                        ->extension((string) Config::module('Phone', 'reception'))
                        ->route((string) Config::module('Phone', 'route'))
                        ->idempotencyKey($key)
                );

            return ['status' => 1, 'message' => 'The call was started.', 'call' => (string) $result->get('call_id')];
        } catch (DotSIPValidationException $e) {
            // Why: refused by the library before anything was sent — a value of ours breaks a documented rule.
            Report::caught('Phone:Calls@place', 'phone.dotsip.originate', $e, 'info', ['field' => $e->field(), 'rule' => $e->rule()]);
            return ['status' => 0, 'message' => 'The number is not valid.', 'field' => 'number'];
        } catch (DotSIPConflictException $e) {
            // Why: 409 (already_calling, call_failed) is an expected outcome, not a breakdown.
            Report::caught('Phone:Calls@place', 'phone.dotsip.originate', $e, 'info', ['http' => $e->status(), 'error' => $e->error()]);
            return ['status' => 0, 'message' => 'This number is being called already, or it could not be reached.'];
        } catch (DotSIPApiException $e) {
            // Why: DotSIP answered with an error status (400 field, 401 key, 403 scope or firewall, 503 runtime).
            Report::caught('Phone:Calls@place', 'phone.dotsip.originate', $e, 'error', ['http' => $e->status(), 'error' => $e->error()]);
            return ['status' => 0, 'message' => 'The phone system refused the call.'];
        } catch (DotSIPException $e) {
            // Why: no answer at all (transport), or the installation is not configured.
            Report::caught('Phone:Calls@place', 'phone.dotsip.originate', $e, 'error');
            return ['status' => 0, 'message' => 'The phone system does not answer. Try again in a moment.'];
        } catch (\Throwable $e) {
            Report::caught('Phone:Calls@place', 'phone.dotsip.originate', $e, 'error');
            return ['status' => 0, 'message' => 'The call could not be placed.'];
        }
    }
}
```

The page side is an ordinary control slice ([26](../26-CONTROL-SLICE.md)): the button posts `{ number }` to `/api/v1/auth/Phone/calls/dial` with the module request helper and shows `message` (and marks `field` on `status` 0). Nothing DotSIP-specific lives in JavaScript — no address, no key, no call to DotSIP from the browser.

---

## 8. `Libraries/Provision.php` — the rows in DotSIP

```php
<?php
namespace Dotsystems\App\Modules\Phone\Libraries;

use Dotsystems\App\Parts\Config;
use Dotsystems\App\Parts\DotSIP;
use Dotsystems\App\Parts\DotSIPException;
use Dotsystems\App\Parts\DotSIPNotFoundException;

/**
 * Writes the rows this module needs into DotSIP: its route and its tools.
 *
 * Runs when an administrator asks for it (after install, after the public address changed). Never on a call.
 */
class Provision
{
    /**
     * Creates or updates the route row and the tool rows. Safe to run again.
     *
     * @return array status 0|1 + message.
     */
    public static function sync()
    {
        $url = Desk::hookUrl();
        if ($url === '') {
            Report::caught('Phone:Provision@sync', 'phone.dotsip.provision', null, 'info', [], 'publicUrl or webhookToken is not set');
            return ['status' => 0, 'message' => 'Set the public address and the webhook secret first.'];
        }

        try {
            $pbx = DotSIP::use((string) Config::module('Phone', 'dotsip'));
            $right = (string) Config::module('Phone', 'right');

            // Why: the failover is what the caller gets when this application is down or slow. Never leave it empty.
            self::put($pbx->route((string) Config::module('Phone', 'route')), $pbx->routes(), (string) Config::module('Phone', 'route'), [
                'url'             => $url,
                'timeout_ms'      => 5000,
                'failover_action' => 'answer',
                'failover_agent'  => (string) Config::module('Phone', 'agent'),
            ]);

            // Why: the description and the parameter descriptions are read by the model. They say when to use the
            // tool and how to fill it. The effects say what a reply may do: without `transfer` DotSIP drops the transfer.
            self::put($pbx->tool('opening_hours'), $pbx->tools(), 'opening_hours', [
                'description' => 'Returns the opening hours of one day. Use it when the caller asks when the office is open.',
                'endpoint'    => $url,
                'rights'      => [$right],
                'parameters'  => DotSIP::toolParameters()
                    ->enum('day', array_keys(Desk::HOURS), 'The day the caller asks about, in English, lower case.')
                    ->dotsipEffects(['read'])
                    ->toArray(),
            ]);
            self::put($pbx->tool('connect_reception'), $pbx->tools(), 'connect_reception', [
                'description' => 'Connects the caller to a person at the reception. Use it when the caller asks for a human.',
                'endpoint'    => $url,
                'rights'      => [$right],
                'parameters'  => DotSIP::toolParameters()->dotsipEffects(['transfer'])->toArray(),
            ]);

            return ['status' => 1, 'message' => 'The phone system is set up.'];
        } catch (DotSIPException $e) {
            Report::caught('Phone:Provision@sync', 'phone.dotsip.provision', $e, 'error');
            return ['status' => 0, 'message' => 'The phone system could not be set up.'];
        } catch (\Throwable $e) {
            Report::caught('Phone:Provision@sync', 'phone.dotsip.provision', $e, 'error');
            return ['status' => 0, 'message' => 'The phone system could not be set up.'];
        }
    }

    /**
     * Updates the row when it exists, creates it when it does not.
     *
     * @param  object $one    The item resource: ->get(), ->update($fields).
     * @param  object $many   The list resource: ->create($fields).
     * @param  string $id     The id of the row.
     * @param  array  $fields The fields without the id.
     * @return void
     * @throws DotSIPException Any answer other than "not found" goes to the caller.
     */
    private static function put($one, $many, $id, array $fields)
    {
        try {
            $one->get();
        } catch (DotSIPNotFoundException $e) {
            // Why: 404 is the expected first run, not a failure. A second create of the same id would be 409.
            Report::caught('Phone:Provision@put', 'phone.dotsip.provision', $e, 'info', ['id' => $id]);
            $many->create(['id' => $id] + $fields);
            return;
        }
        $one->update($fields);
    }
}
```

Needs the scopes `config:read`, `config:write` and `tools:write` on the API key. Run it again whenever `publicUrl` or the secret changes — the rows hold the full URL.

---

## 9. `app/modules/Phone/.hooks`

```markdown
# Phone hooks

Shape: module.{modulename}.{hook_name}.hook
`trigger()` ignores listener return values — they are not a veto.

## Fired

### module.phone.call_ended.hook

- **When:** DotSIP reported the end of a call that reached this module (webhook request, no session, no logged-in user).
- **Payload (`$result`):** `call_id` (string), `direction` (`inbound` | `outbound` | `callback`), `duration_s` (float|null), `end_reason` (string|null).
- **Extra:** none.
- **Use:** call history, statistics, follow-up tasks.
- **Secrets:** none. No phone number, no transcript.

## Subscribed

_(none)_
```

A module that listens **MUST** cover `/api/v1/dotsip/Phone/*` in its `Listeners::initializeRoutes()` — that is the request where the hook fires — and must be fast: it runs inside DotSIP's 5 seconds.

---

## 10. Try it

`route.json` — a customer calls:

```json
{"format":"dotsip.route","format_version":1,"direction":"inbound","call_id":"c-7f3a","sip_account":{"id":"trunk-main","name":"trunk-main"},"sip_phone":null,"dialed":"101","route":"route-desk","caller":{"number":"+421901234567","name":null,"rights":null,"groups":[]}}
```

```powershell
curl.exe -s -i -X POST -H "Content-Type: application/json; charset=utf-8" -H "User-Agent: DotSIP-Route/1" --data-binary "@route.json" "https://app.example.com/api/v1/dotsip/Phone/THE_SECRET"
```

| Message | Status | Body |
|---|---|---|
| A customer calls | 200 | `{"format_version":2,"commands":[{"do":"answer"},{"do":"agent","agent":"agent-desk","rights":"right-1"}]}` |
| Own phone 102 dials `101` | 200 | `{"format_version":2,"commands":[{"do":"dial","phones":["101"],"timeout_ms":25000}]}` |
| Own phone 102 dials `0905123456` | 200 | `{"format_version":2,"commands":[{"do":"forward","account":"trunk-main","number":"0905123456","timeout_ms":25000}]}` |
| Own phone dials `*72#abc` | 200 | `{"format_version":2,"commands":[{"do":"reject","reason":"rejected"}]}` |
| Event `transfer_failed` | 200 | `{"format_version":2,"commands":[{"do":"agent","agent":"agent-desk","rights":"right-1","prompt":"The colleague did not answer. Apologise and offer a call back."}]}` |
| Tool `opening_hours`, `{"day":"Monday"}` | 200 | `{"ok":true,"result":{"day":"monday","hours":"8:00 to 16:00","message":"On monday we are open 8:00 to 16:00."}}` |
| Tool `opening_hours`, `{"day":"someday"}` | 200 | `{"ok":false,"error":"unknown_day","result":{"message":"I do not have the opening hours of that day."}}` |
| Tool `connect_reception` | 200 | `{"ok":true,"result":{"message":"I am connecting you with the reception."},"do":"transfer","phone":"101"}` |
| A tool nobody registered | 200 | `{"ok":false,"error":"unknown tool"}` |
| Event `ended` | 200 | `{}` — and `module.phone.call_ended.hook` fired |
| A wrong secret, no secret, or `GET` | 404 | empty |
| A body that is not a DotSIP message | 400 | `{"error":"invalid_message"}` |
| A function threw (database down) | 500 | `{"error":"handler_failed"}` — and `dotapp.catch` + `dotapp.catch.error` fired |

The operator action answers, always with HTTP 200:

| Outcome | Reply |
|---|---|
| Call started | `{"status":1,"message":"The call was started.","call":"out-e438c3"}` |
| DotSIP: 409 `already_calling` | `{"status":0,"message":"This number is being called already, or it could not be reached."}` + `dotapp.catch.info` |
| A value the part refuses before sending | `{"status":0,"message":"The number is not valid.","field":"number"}` + `dotapp.catch.info` |
| DotSIP: 403 / 503, or no answer at all | `{"status":0,"message":"…"}` + `dotapp.catch.error` |
| Without a login | 404 — the route is registered only inside `Auth::isLogged()` |

---

## 11. What a person sets up in DotSIP

The module cannot do these; put them into the operator click list of the final answer:

1. An **API key** (administration → API) with the scopes the module uses: `calls:originate`, `config:read`, `config:write`, `tools:write`. Its value goes to `app/config.php`.
2. An **agent** (`agent-desk`) with its voice, its prompt and the tools `opening_hours` and `connect_reception` ticked.
3. The **SIP account** of the provider with its inbound route set to `route-desk`, and the extension `101`.
4. The stored WAV files a plan names in `media()`.
5. Run the module's **Set up the phone system** action, then make one test call and read the call history in DotSIP.
