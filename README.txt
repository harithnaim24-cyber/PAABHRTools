WorkDesk Azure Static Web Apps package

Contents
- index.html: the WorkDesk app
- .github/workflows/azure-static-web-apps.yml: GitHub Actions workflow that deploys this static HTML app without running a Node build

Deploy
1. Extract the ZIP.
2. Create a GitHub repository and upload the extracted files, preserving the .github/workflows folder. Put index.html at the repository root.
3. Create an Azure Static Web App in the Azure portal and connect it to that GitHub repository and the main branch. The workflow is already included, so you do not need to create another workflow in the portal.
4. In the Azure Static Web App resource, copy its deployment token. In GitHub, open the repository's Settings > Secrets and variables > Actions > New repository secret. Name it AZURE_STATIC_WEB_APPS_API_TOKEN and paste the token as its value.
5. Push a commit to main (or rerun the workflow under the Actions tab). The workflow publishes the repository root to the Static Web App.

The workflow expects index.html in the repository root and the deployment token secret named AZURE_STATIC_WEB_APPS_API_TOKEN.

This is a static site without a backend or built-in authentication configuration. If the portal should be restricted to company users, configure Azure Static Web Apps authentication and tenant restrictions before sharing it.

The HTML references Tailwind CSS and Plus Jakarta Sans from external CDNs. Its Support links currently use support@example.org; replace that placeholder with your support address if needed.
