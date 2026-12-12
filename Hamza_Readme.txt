LoginPress – Force Password Reset

Overview

This extension adds two options to the existing Force Password Reset feature: password reuse prevention and email reminders before expiry. Both options use the existing LoginPress settings page and REST API. No new database tables or separate plugin are required.

Setup

Back up the original plugin and database. Copy the four replacement files into the corresponding locations in `wp-content/plugins/loginpress/`. Keep the remaining plugin files as they are.

Task 1 – Disallow Last Password

The checkbox is off by default and disabled when Force Password Reset is off.

The submitted password is checked against the current password hash using `wp_check_password()`. If a match is found, the existing WordPress form displays:

" You cannot reuse a recently used password. "

Validation runs before the password is saved. The previous hash is added to the user's history after a successful password change. 
The history is stored in user meta, not in plaintext. Five previous hashes is the selected history limit; passwords used before the feature was enabled are not available.

Task 2 – Reminder Emails

The reminder option is off by default, with a default reminder period of three days. Both controls are disabled when Force Password Reset is off. The number input accepts whole numbers from 1 to 500, matching the existing duration input limit.

An hourly WP-Cron event reads the expiry date already maintained by LoginPress.
It checks users in batches of 200 and follows the existing role restrictions. 
When a user's password is due to expire within the configured period, the plugin sends an email through `wp_mail()` with a password reset link.

After a successful mail call, the expiry timestamp is saved in user meta to avoid sending the same reminder again. Failed mail calls can be retried. The scheduled event is cleared when reminders are disabled or the plugin is deactivated.

Files changed:
 
loginpress.php | Register the new hooks, clear cron on deactivation and update the script version. |
classes/class-loginpress-force-password-reset.php | Password validation, history storage and reminder processing. |
classes/traits/loginpress-rest-trait.php | New settings, defaults and input validation. |
build/settings.js | Add the three controls to the existing React settings form. |

The reference folder contains the React fragment for review only. It does not need to be installed.

Storage

The existing `loginpress_setting` option contains `disallow_last_password`, `enable_reminder_emails` and `reminder_days_before_expiry`.

User metadata:

- _lp_password_history: previous password hashes.
- _lp_last_reminder_expiry: expiry timestamp for the last successful reminder call.
- loginpress_password_reset_limit: existing LoginPress expiry data, reused without a new expiry system.

Hooks used

Hook | Purpose 

user_profile_update_errors | Validate profile password before saving. 
validate_password_reset | Validate the standard lost-password form. 
profile_update | Record the previous hash after a profile password change. 
after_password_reset | Record the previous hash after a reset. 
init, update_option_loginpress_setting | Maintain the cron schedule. 
lp_password_expiry_reminder_daily | Process reminders (runs hourly despite the hook name). 

Testing steps

These are manual test instructions, not completed test results.

1. Turn Force Password Reset off and confirm the three controls are disabled.
2. Enable the feature, select an applicable role, enable both new options and save. Reload and check the values persist.
3. Change a test user's password from A to B. Try B and A again; both should be rejected. Repeat through the lost-password form. Check that failed attempts do not add history.
4. Disable password reuse prevention and check that the restriction is removed.
5. Set an eligible test user's expiry to just under three days from now using WP-CLI (replace 123 with the test user ID):

wp eval 'update_user_meta(123, "loginpress_password_reset_limit", array("loginpress_password_reset_time_limit" => (string) (time() + 3 * DAY_IN_SECONDS - 60)));'
wp cron event run lp_password_expiry_reminder_daily

6. Check the email using a local mail catcher. Run cron again and confirm no duplicate. Test excluded roles, expired passwords and a changed expiry date.
7. Disable reminders and deactivate the plugin; check that the cron event is removed. Test invalid reminder values and unauthorized REST requests.

Notes and limitations

The original React source was not supplied, so the compiled settings bundle was updated directly. The reference fragment shows the inserted controls. The switch uses the existing checkbox with switch semantics.

The password checks cover the standard WordPress profile and lost-password forms, not all custom or programmatic password updates. Automatic rehashes may be recorded by the profile hook. Users without expiry metadata are skipped. WP-Cron depends on site traffic, so reminders may be delayed. A successful `wp_mail()` call does not guarantee delivery, and concurrent cron workers could send duplicates. Uninstall cleanup and multisite behavior have not been verified; metadata is retained on deactivation.

PHP and JavaScript syntax checks are separate from integration testing. email delivery still need to be tested.
