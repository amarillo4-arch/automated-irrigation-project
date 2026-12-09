# Automated Irrigation Project

GreenFlow is a browser-based irrigation simulation for Mahaplag Elementary School. Signed-in accounts use Supabase Auth and save each garden to the Supabase `garden_states` table, so the same email and password can be used on multiple devices. Demo workspace changes remain local to the browser.

## Account setup

1. Open the site over HTTPS: <https://amarillo4-arch.github.io/automated-irrigation-project/>.
2. Create an account with an email address you can access, then confirm it from the email if prompted.
3. Sign in with that same email and password on each device.

The Supabase Auth URL Configuration must use the GitHub Pages address as the Site URL and allow it as a redirect URL. Email/password sign-in must be enabled. The `garden_states` table must have row-level security enabled with authenticated users limited to their own `user_id` rows.

The browser app contains only the Supabase project URL and public publishable key. Never put a Supabase secret or service-role key in this public repository.

Existing accounts and garden data saved by the former local-only login are not automatically transferred; create a Supabase account and export any old local data before switching.
