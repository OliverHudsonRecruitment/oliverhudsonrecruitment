# OliverHudson Recruitment Website

A responsive static website package for OliverHudson Recruitment.

## Included
- Home, About, Employers, Job Seekers, Services, Industries, Opportunities, Contact, and Privacy pages
- Responsive desktop/mobile navigation
- Employer, candidate, and contact demo forms
- SEO-friendly titles and descriptions
- Click-to-call and email links
- Brand assets and website concept images

## Preview locally
Open `index.html` in a browser, or run a local web server:

```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish free
Upload the entire folder to GitHub Pages, Netlify, or Cloudflare Pages.

## Before launch
1. Register/connect `oliverhudsonrecruitment.ca`.
2. Confirm `chad@oliverhudsonrecruitment.ca` is active.
3. Replace sample job postings with real vacancies.
4. Connect forms to Formspree, Netlify Forms, HubSpot, Zoho, or an ATS.
5. Add real social profile links.
6. Have the privacy policy and service terms reviewed for Canadian compliance.
7. Replace placeholder performance claims/testimonials with verifiable information only.

## Contact details used
- Phone: 403-928-0522
- Email: chad@oliverhudsonrecruitment.ca
- Service area: Canada-wide


## Form behaviour
The employer, candidate, and contact forms prepare an email to chad@oliverhudsonrecruitment.ca using the visitor's default email application. Candidate résumé files must be attached manually before sending. A hosted form service or ATS can be connected later for direct uploads and automated storage.

## GitHub Pages publishing

This package includes a `CNAME` file for `oliverhudsonrecruitment.ca` and a `.nojekyll` file for GitHub Pages.

1. Upload the contents of this folder to the repository root so `index.html` is visible beside `README.md`.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. In **Custom domain**, enter `oliverhudsonrecruitment.ca`.
5. Update the domain DNS in IONOS using the records GitHub displays, then enable **Enforce HTTPS** after verification.
