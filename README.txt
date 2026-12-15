# Salma Alica Portfolio — Complete Admin + Supabase

## Connected features
- Supabase Auth admin login
- Profile and profile photo
- Education
- Work experience
- Projects and project images
- Skills grouped by category
- Certifications with optional public certificate URL or uploaded file
- Supabase Database and Storage

## Supabase project
Project URL: https://wiyhqglslilzcdfmkams.supabase.co
The Supabase publishable key is configured in index.html. Never add a secret/service_role key to browser code.

## Admin login
Open the published site with `?admin=1` appended. Sign in with the Supabase Auth account email and its password.

## Publish with GitHub Pages
Upload the contents of this folder to the repository root (index.html must be at root). In Settings > Pages, select Deploy from branch, `main`, `/ (root)`.

## Storage
The existing public bucket `portfolio-images` is used for profile photos, project screenshots and certificate files. The SQL policies previously created allow public read and only the configured admin UID to upload/update/delete.

## Notes
- Content edits are saved to Supabase and appear to public visitors when they reload the website.
- Code/design changes still require a GitHub commit and GitHub Pages deployment.
- Certificate upload accepts image or PDF up to 5 MB, stored in the existing bucket.
- RLS must remain enabled on all portfolio tables.
