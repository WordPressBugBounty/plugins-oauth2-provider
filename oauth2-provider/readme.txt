=== WP OAuth Server (OAuth Authentication) ===

Contributors: justingreerbbi, askjayson
Donate link: http://justin-greer.com/
Tags: OAuth2 Service, oauth2, OAuth provider, Provider, OAuth
Requires at least: 4.7.2
Tested up to: 6.9
Requires PHP: 7.4
Stable tag: 4.5.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Adds Authentication through OAuth 2. Provides the ability for Single Sign On for websites & Mobile Applications.

== Description ==

Connect your app to WordPress or use SSO to connect multiple websites with the same username and passwords. No 3rd party servers are needed with WP OAuth Server. Everything you need is in this plugin.

[youtube https://youtu.be/ZOUsY4Kp_6U]

= Features =

* WP REST API Authentication. Provides the ability to make authorized calls to protected REST API endpoints.
* WP REST API Lock Down. Prevent any calls to the REST API unless authorized.
* Unlimited OAuth 2.0 Clients
* Support for Implicit Flow
* Built-In Resource Server
* Automated Authorization Flow (User does not have to see authorization screen)
* Easily Extend/Modify the Endpoints
* OAuth 2.0 PKCE
* Modern and Legacy JWT authorization support. OAuth 2.0 JSON Web Token Support

= Supported Grant Types =

* Authorization Code w/Implicit
* User Credentials (Pro)
* Client Credentials (Pro)
* Refresh Token (Pro)
* OpenID Connect (Pro)
* OpenID Discovery
* Public Clients (Pro)
* Public Client Proof Key for Code Exchange (PKCE)

= Supports =

* Connecting any Custom Mobile and Desktop Application to WordPress's Backend.
* Any software or web platform utilizing OAuth 2.0.
* Allows RocketChat to use WordPress as a Backend.
* Connects Moodle LMS and use WordPress users.
* Alexa Skills Authentication
* Tribe.so Community OAuth 2 SSO Support

= How to Use =

Visit https://wp-oauth.com/support/documentation/ for detailed documentation on installing, configuring and using WordPress OAuth Server.

= Licensing =

WP OAuth Server is free to use. Please support the project by licensing. You can view more information at https://wp-oauth.com.

= Minimum Requirements =

* PHP 7.4 or greater *(latest version recommended)*
* OpenSSL installed and enabled if you plan on using OpenID Connect

= Other Information =

* NOTE: As of 3.0.0, there is no backward compatibility for any version older than 3.0.0.
* NOTE: Due to IIS's inability to play nice, WP OAuth Server may work but is very limited on Windows OS.

= Support =

Support requests should be made by opening a support request at https://wp-oauth.com/support/submit-ticket/.

== Installation ==

1. Upload the `oauth2-provider` folder to the `/wp-content/plugins/` directory, or install the plugin through the WordPress plugins screen.
1. Activate the plugin through the 'Plugins' menu in WordPress.
1. Go to 'Settings' and then 'Permalinks'. Click 'Save Changes' to flush the rewrite rules so that the OAuth endpoints are registered.
1. Go to 'OAuth Server' and then 'Settings'. Check 'Enable OAuth Server' and save.
1. You're Ready to Rock

== Frequently Asked Questions ==

= Do I need OAuth2 or App Passwords? =
This depends. If your project requires many different users to access an application, then OAuth2 is the route you need. If you are making a server that handles a one time client ID and secret for authorization, then Application Passwords is for you.

= How do I add an APP/Client? =
Click on `OAuth Server` in the admin menu and then `Clients`. Click `Add New Client`, enter the client information and you are done.

= Should I set a Redirect URI on my clients? =
Yes. Setting a Redirect URI on every client is strongly recommended. It will become a requirement in a future release.

= Does WordPress OAuth Server Support SSO (Single Sign On)? =
Yes, WordPress OAuth Server does support Single Sign On for both Traditional OAuth2 Flow and OpenID Connect.

= Is there support for this plugin? Can you help me? =
You can visit https://wp-oauth.com/support/submit-ticket/ to open up a support request directly with developers.

= Can you set this up for me on my current website? =
* DRINKS COFFEE * Can I? "YES". You are more than welcome to contact us if you should ever need assistance.

= How do I use WordPress OAuth Server? =
You can visit https://wp-oauth.com/support/documentation/. You will find in-depth documentation as well as examples of how to get started.

== Changelog ==

= 4.5.3 =
* Security Update: Fixed a client authentication bypass on the token endpoint where a malformed `client_secret` could skip the secret check. Updating is highly recommended.
* Client secrets are now compared in constant time and are case-sensitive. Client IDs and secrets must be sent as strings.
* Hardened redirect URI matching when "Require Exact Redirect URI" is off. The scheme and host must now match the registered Redirect URI.
* User-generated profile token clients are no longer assigned the authorization code grant.
* Fixed a PHP error when `redirect_uri` was sent as an array.
* Recommendation: Set a Redirect URI on every client. This will become a requirement in a future release.

= 4.5.2 =
* Security Update: Fixed a Contributor-to-Administrator stored XSS via unescaped `client_id` meta on the OAuth clients admin table. Updating is highly recommended.
* Hardened `wo_client` post type capabilities so only administrators can create or edit OAuth clients through core APIs (including XML-RPC).
* Protected OAuth client post meta (`client_id`, `client_secret`, `redirect_uri`, `grant_types`, `user_id`, `scope`) from unauthorized custom-fields writes.
* Hardened user-generated profile token clients so they remain available to logged-in users without allowing arbitrary client meta.

= 4.5.1 =
* Security Update: Scoped the revoke-token AJAX nonce to a named action so a generic default-action nonce cannot be reused. Updating is recommended.
* Fixed Generate/Regenerate Token nonce fields on the user profile so those actions submit a valid nonce.

= 4.5.0 =
* Security Update: A patch has been added to protect the private key during certain server configurations. Updating is highly recommended.
* Added a new admin notice for permalink setting recommendations.
* Updated with WP 6.9 and up to PHP 8.5.0.

= 4.4.0 =
* (Security Update) Refactored the "destroy" endpoint to remove the auto redirect in favor for a manual checkpoint.
* Cleaned up misc functions. This should not effect any existing implementations.
* Tested with 6.4 installed.

= 4.3.4 =
* Updated to fix deprecated messages for PHP 8.1 and WP 6.2
* Added prepare statements in CRON cleanup
* Adjustments to make some options more clear.

= 4.3.3 =
* Updated `wpoauth_authenicate_bypass` to return false.
* Tested with WP 6.2

= 4.2.5 =
* Updated sanity checks in AJAX

= 4.2.3 =
* Tested WP 6.0.3

= 4.2.2 =
* Refactored codebase with PHPCS and PHPCBF WordPress Standards
* Security updates to data handling.
* General cleanup of unneeded functionality

= 4.2.0 =
* Updated/fixed subdirectory issues during Authorization Code Grant Type requests. (duplicate subdirectory issue)
* PHP 8 Compatibility Check

= 4.1.8 =
* Updated ME method to now return user roles by default with an Oauth 2.0 access token
* Tested with WordPress version 5.8 and PHP 8. All Test Passed.

= 4.1.7 =
* Updated S256 code challenge method logic for OAuth 2.0 PKCE
* Fixed issue with headers during initial activation by moving db update to admin_init hook after any activation.

= 4.1.6 =
* User info mapping options added. Custom map user data points easily in the editor.
* Role based restriction logic has been added with filter use.

= 4.1.5 =
* Added new DB version check to ensure DB upgrades are triggered as needed

= 4.1.4 =
* Patched security concern with file include

= 4.1.3 =
* Fixed SQL syntax on normal plugin activation

= 4.1.2 =
* Table update and install fixed for code challenge
* Full support for PKCE has been added.

= 4.1.1 =
* Refactored base code to reconcile to 4.1.1
* Improvements include typeahead.js, JWT support, PKCE support (Proof Key of Code Exchange)

Older releases are listed in changelog.txt, included with the plugin.

== Upgrade Notice ==

= 4.5.3 =
Security update. Updating is highly recommended. Please make a full backup of your site before upgrading.

= 3.0.0 =
Versions 2.0.0 and lower are not compatible with version 3.0.0. If you built your service on 2.0.0 or lower, open a support request at https://wp-oauth.com/support/submit-ticket/ before upgrading.
