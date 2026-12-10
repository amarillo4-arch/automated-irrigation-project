# Automated Irrigation Project

GreenFlow is a browser-based irrigation simulation for Mahaplag Elementary School. Signed-in accounts use Supabase Auth and save each garden to the Supabase `garden_states` table, so the same email and password can be used on multiple devices. Demo workspace changes remain local to the browser.

## Account setup

1. Open the site over HTTPS: <https://amarillo4-arch.github.io/automated-irrigation-project/>.
2. Create an account with an email address you can access, then confirm it from the email if prompted.
3. Sign in with that same email and password on each device.

The Supabase Auth URL Configuration must use the GitHub Pages address as the Site URL and allow it as a redirect URL. Email/password sign-in must be enabled. The `garden_states` table must have row-level security enabled with authenticated users limited to their own `user_id` rows.

### Classroom demo logins

The sign-in page supports sample Administrator and User logins for classroom walkthroughs. The Administrator can add, edit, and remove local demo profiles from **Manage users**; the User role does not see that page. Both roles have the same garden features. Demo profiles and garden data are saved only in the current browser and do not sync to Supabase or other devices. Profile changes affect future demo sign-ins only and cannot end existing sessions. The sample credentials are visible in the public page source, and demo role checks are client-side labels—not authentication or authorization controls. Never use these demo accounts for private or production data.

### Account creation troubleshooting

If sign-up reports that Supabase could not send a confirmation email, the failure is in the Supabase project's email delivery configuration, not the browser app. The project owner should check the Supabase Auth logs and Authentication > Users, configure and verify a working SMTP provider under Authentication > SMTP Settings, and confirm the GitHub Pages URL is allowed under Authentication > URL Configuration. Once email delivery works, users can complete confirmation and sign in. Do not disable email confirmation on a public project just to work around a mail delivery failure.

The browser app contains only the Supabase project URL and public publishable key. Never put a Supabase secret or service-role key in this public repository.

Existing accounts and garden data saved by the former local-only login are not automatically transferred; create a Supabase account and export any old local data before switching.
