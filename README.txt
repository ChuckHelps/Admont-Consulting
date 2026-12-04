ADMONT CONSULTING WEBSITE

Contact: Dave Kelly | dave@admontconsulting.com | 972-804-2513
Location: Dallas, Texas 75206

FILES
dist/ contains the complete website. It requires no packages or build tools.
render.yaml configures a Render Static Site.

PREVIEW
From this folder, run: node preview.mjs
Then open http://localhost:4173 in a browser. Press Ctrl+C to stop.

DEPLOY TO RENDER
1. Create a GitHub repository and upload dist/ and render.yaml, preserving folders.
2. In your existing Render account, select New > Blueprint and connect the repo.
3. Review the admont-consulting static site and apply the Blueprint.
   Alternatively select New > Static Site and connect the repository:
   Build command: echo Static site ready
   Publish directory: dist
4. Check the Render-provided onrender.com address after deployment completes.
5. Open the site's Settings > Custom Domains and add admontconsulting.com
   and www.admontconsulting.com. Follow the exact DNS values Render provides.
6. In GoDaddy, edit only the website DNS records needed for those hostnames.
   Keep the Google Workspace MX, SPF, DKIM, DMARC, and verification records.
   Do not change nameservers as part of this setup.
7. Return to Render to verify the domains and certificate status. Test both
   website addresses, the email link, and the phone link.

The domain is intentionally not assigned by render.yaml; attach it after
the initial Render deployment to use the DNS values for the actual service.
Google Workspace continues to host email separately from the website.

CONTENT
The site uses the supplied services and contact details. No credentials,
experience totals, client endorsements, or wider service area are asserted.
Contact buttons open the visitor's email or phone app; there is no web form.

Render Blueprint reference: https://render.com/docs/blueprint-spec
