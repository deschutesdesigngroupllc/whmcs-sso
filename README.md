# Single Sign-On (SSO) for WHMCS

#### Providing a Seamless and Secure Login Experience for WHMCS

Single Sign-On (SSO) for WHMCS is a WHMCS addon module that replaces the WHMCS client login with an OpenID Connect (OIDC) identity provider such as Okta or Auth0. Clients sign in with your identity provider and are logged in to the WHMCS client area automatically.

## Features

- Sign in through any OpenID Connect identity provider (for example Okta or Auth0)
- Links WHMCS users to identity provider accounts by subject (`sub`), falling back to email address
- Onboarding form that creates a WHMCS client account for users signing in for the first time
- Redirects the WHMCS login, registration, password reset and change password pages to the identity provider, or to URLs you configure
- Optional identity provider logout, with configurable ID token and redirect parameters
- Requires authentication before checkout and returns the user to checkout afterward
- Supports the WHMCS user invitation flow
- Admin page listing linked accounts, with the option to unlink them
- Removes the SSO link when a client is deleted

## Requirements

- WHMCS 8.2 or later
- PHP 8.1 or later
- An OpenID Connect application with your identity provider (client ID, client secret and endpoints)

## Installation

1. Download the module from the Deschutes Design Group client area, or build it from source (see [Development](#development)).
2. Upload the module to your WHMCS installation so that it is located at `/modules/addons/sso/`.
3. In the WHMCS admin area, go to **System Settings > Addon Modules**.
4. Click **Activate** next to Single Sign-On (SSO) for WHMCS, then click **Configure**.
5. Fill in the settings below with the details from your identity provider.
6. Register `https://<your-whmcs-domain>/index.php?m=sso&controller=login` as a redirect (callback) URL in your identity provider.

Activating the module creates the `mod_sso_members` table. Deactivating it drops the table.

## Configuration

| Setting                   | Description                                                                                                            |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Provider                  | Your identity provider's base URL                                                                                      |
| Authorization Endpoint    | Your identity provider's authorization endpoint                                                                        |
| Token Endpoint            | Your identity provider's token endpoint                                                                                |
| Userinfo Endpoint         | Your identity provider's userinfo endpoint                                                                             |
| Client ID                 | Your application's client ID                                                                                           |
| Client Secret             | Your application's client secret                                                                                       |
| Scopes                    | Comma-separated scopes with no spaces, for example `openid,profile,email`                                               |
| Disable SSL Verification  | Turns off SSL verification. For development systems only; not recommended in production                               |
| Registration URL          | Where clients are sent to create an account. Query parameters are appended to the authorization request               |
| Change Password URL       | Where clients are sent to change their password                                                                        |
| Logout URL                | Where clients are sent when they log out                                                                               |
| Append ID Token Parameter | If set, the logout URL includes the user's ID token in a query parameter with this name                                |
| Logout Redirect Parameter | If set, the logout URL includes a query parameter with this name, set to the Logout Redirect Location                  |
| Logout Redirect Location  | Where to send the user after a successful logout                                                                       |

## Development

The module source is in `src/`. Install its PHP dependencies there:

```bash
cd src
composer install
```

A Docker Compose environment (Nginx, PHP, MySQL, Redis and MailHog) is included for local development. It expects a WHMCS installation in a `whmcs/` directory at the repository root, which is not included, and mounts `src/` into it as `modules/addons/sso`.

```bash
docker-compose up --build
```

## Support

Submit a ticket at [deschutesdesigngroup.com/support](https://www.deschutesdesigngroup.com/support) or email [support@deschutesdesigngroup.com](mailto:support@deschutesdesigngroup.com). More information is available at [deschutesdesigngroup.com](https://deschutesdesigngroup.com).

## License

Released under the MIT License. Copyright (c) Deschutes Design Group LLC. See [LICENSE.md](LICENSE.md).
