# OpenShift Technical Knowledge Hub

A MkDocs Material site built from R. Edwin Moses' 19-page OpenShift technical knowledge-sharing PDF.

## Publish it free with GitHub Pages

1. Create/sign in to a GitHub account.
2. Create a **public** repository named `openshift-knowledge-hub`.
3. Upload the contents of this folder to the repository (keep the `.github` folder).
4. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
5. In `mkdocs.yml`, replace `YOUR-GITHUB-USERNAME` with your GitHub username in `site_url`, `repo_name`, and `repo_url`. Commit the change.
6. Open **Actions** and wait for “Deploy documentation” to complete. Your site will be at `https://YOUR-GITHUB-USERNAME.github.io/openshift-knowledge-hub/`.

## Local preview (optional)

```bash
pip install -r requirements.txt
mkdocs serve
```

## Before publishing publicly

Review every page and image. Publish only material you own or are authorized to disclose. Remove employer-confidential information, internal hostnames/IPs, credentials, customer data, proprietary diagrams, and any sensitive environment details. This starter preserves the source wording; it has not been independently technically audited.

Google indexing is not immediate or guaranteed. Once the public site is live, submit its URL in Google Search Console and provide a sitemap (`/sitemap.xml`) if needed.
