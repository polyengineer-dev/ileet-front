Yes — the clean approach is:

```txt id="0hnc4n"
PHP app
  ↓
redirects to Clerk hosted auth
  ↓
Clerk handles signup/login
  ↓
redirects back to PHP callback
  ↓
PHP verifies Clerk JWT/session
  ↓
PHP creates local session
  ↓
redirect user into app
```

That way:

* Clerk handles auth complexity
* PHP remains simple
* you avoid building auth yourself

---

# Recommended Structure

```txt id="7i2iq5"
public/
  index.php
  login.php
  callback.php
  logout.php

src/
  auth.php
  config.php
```

---

# 1. Create Clerk App

Go to:

[Clerk Dashboard](https://dashboard.clerk.com?utm_source=chatgpt.com)

Create app.

Enable:

```txt id="lzh4jj"
Email
→ Email verification code
```

Disable:

* passwords
* socials
* unnecessary providers

---

# 2. Get Clerk Keys

From Clerk dashboard:

```txt id="oefi08"
Publishable Key
Secret Key
```

Also set:

```txt id="j4j9qv"
Authorized redirect URL
```

Example:

```txt id="z7l4jj"
http://localhost:8000/callback.php
```

or production:

```txt id="8zvvtr"
https://yourdomain.com/callback.php
```

---

# 3. Install Clerk PHP JWT Verification

Use Composer:

```bash id="v0f4qq"
composer require firebase/php-jwt
```

You only need JWT verification.

---

# 4. `config.php`

```php
<?php

return [
    'clerk_publishable_key' => 'pk_live_xxx',
    'clerk_secret_key' => 'sk_live_xxx',

    'clerk_frontend_api' => 'https://YOUR_INSTANCE.clerk.accounts.dev',

    'app_url' => 'http://localhost:8000',
];
```

---

# 5. `login.php`

This redirects to Clerk hosted auth.

```php
<?php

$config = require __DIR__ . '/../src/config.php';

$redirectUrl = urlencode(
    $config['app_url'] . '/callback.php'
);

$signInUrl =
    $config['clerk_frontend_api']
    . '/sign-in?redirect_url='
    . $redirectUrl;

header('Location: ' . $signInUrl);
exit;
```

---

# 6. Clerk Redirects Back

Clerk returns user to:

```txt id="9l7s1q"
callback.php
```

with Clerk session cookies already set.

---

# 7. `callback.php`

This verifies Clerk session token.

```php
<?php

session_start();

require __DIR__ . '/../vendor/autoload.php';

use Firebase\JWT\JWT;
use Firebase\JWT\Key;

$config = require __DIR__ . '/../src/config.php';

$jwt = $_COOKIE['__session'] ?? null;

if (!$jwt) {
    die('Missing Clerk session.');
}

try {

    // Clerk JWKS endpoint
    $jwks = json_decode(
        file_get_contents(
            $config['clerk_frontend_api'] . '/.well-known/jwks.json'
        ),
        true
    );

    $publicKey = $jwks['keys'][0];

    // Convert JWK → PEM
    $pem = <<<PEM
-----BEGIN PUBLIC KEY-----
{$publicKey['x5c'][0]}
-----END PUBLIC KEY-----
PEM;

    $decoded = JWT::decode(
        $jwt,
        new Key($pem, 'RS256')
    );

    $_SESSION['user_id'] = $decoded->sub;
    $_SESSION['email'] = $decoded->email ?? null;

    header('Location: /app/');
    exit;

} catch (Exception $e) {

    die('Authentication failed.');
}
```

---

# 8. Protect Pages

## `auth.php`

```php
<?php

session_start();

if (!isset($_SESSION['user_id'])) {

    header('Location: /login.php');
    exit;
}
```

Then on protected pages:

```php
require '../src/auth.php';
```

---

# 9. Logout

## `logout.php`

```php
<?php

session_start();

session_destroy();

header('Location: /');
exit;
```

---

# Recommended Simpler Alternative

Honestly?

For your use case, easier approach:

```txt id="5r8yq2"
PHP app
↓
Clerk JS frontend widget
↓
PHP only verifies token
```

Instead of manually building redirects.

Because Clerk already provides:

* hosted sign in
* OTP flow
* session management
* redirects

The simplest architecture is:

```txt id="8gw2hy"
landing page (php/html)
↓
login button
↓
Clerk hosted auth
↓
redirect back to /app
↓
PHP checks session
```

Minimal.

---

# Important Security Note

Do NOT:

* trust frontend user IDs
* trust query params
* trust raw Clerk tokens blindly

Always:

* verify JWT signature
* validate issuer
* validate expiration

---

# Suggested Actual Flow

```txt id="7l0bxe"
index.php
  ↓
login.php
  ↓
Clerk hosted auth
  ↓
callback.php
  ↓
$_SESSION
  ↓
/app/index.php
```

Very simple and enough for your hidden/internal tool.

