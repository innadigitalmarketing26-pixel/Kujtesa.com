# Kujtesa.com
Kujtesa is a future-memory inbox for a child: parents can save photos, milestones, funny stories, achievements, and heart messages until the inbox opens when the child grows up.
Run locally
pnpm install
pnpm dev
Build
pnpm build
The production website is created in dist/.
Publish with GitHub Pages
Create a new GitHub repository, for example kujtesa.
Upload or push this project folder to the repository.
In GitHub, open Settings > Pages.
Set Build and deployment > Source to GitHub Actions.
Push to the main branch.
GitHub will run .github/workflows/deploy-github-pages.yml and publish the
website. The public URL will appear in the workflow summary after deployment.
Real accounts, photos, and email backups
The current prototype saves accounts and memories in the visitor's browser. For
real public use, connect:
Supabase Auth for parent accounts.
Supabase Database for children and memories.
Supabase Storage for uploaded photos.
Resend or Postmark for automatic email backups.
Keep service keys in the hosting provider's environment variables, never inside
frontend source files.













    To pick up a draggable item, press the space bar.
    While dragging, use the arrow keys to move the item.
    Press space again to drop the item in its new position, or press escape to cancel.
