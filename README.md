# OpenShift Technical Knowledge Hub

A MkDocs Material site built from R. Edwin Moses' 19-page OpenShift technical knowledge-sharing PDF.

OpenShift Technical Knowledge Hub

By R. Edwin Moses

About This Knowledge Hub

I have carefully crafted this document to help everyone develop a clear understanding of the core concepts of OpenShift.

While new versions and features are introduced regularly, the fundamental concepts remain largely consistent. These concepts are not limited to OpenShift; they are equally applicable to Kubernetes and other managed Kubernetes platforms such as Amazon EKS, Azure AKS, and Google GKE.

I encourage everyone to take some time to explore this document. Whether you are a beginner or an experienced engineer, I hope it serves as a useful reference in your learning journey.

Please feel free to reach out if you have any questions or need further clarification. I'm always happy to share knowledge and learn together!

## Download the Original Knowledge-Sharing Document

[View the OpenShift Technical Knowledge Sharing PDF](assets/edwin-moses-openshift-technical-knowledge-sharing.pdf)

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
