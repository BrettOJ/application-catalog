# Application catalog

Start with **Actions → Assess portfolio → Run workflow** on `main`. Leave the scope set to `sample`. This run uses three public examples, needs no extra token, and cannot publish an image or deploy anything. Download the **portfolio** artifact for the JSON and Markdown reports.

| Example | Expected result | Explanation |
| --- | --- | --- |
| sample-orders | `ready` | The Node.js service has a reviewed descriptor, lockfile and start command. |
| vendor-portal | `review-required` | The vendor example lacks approval. |
| legacy-erp | `review-required` | Installer packaging requires engineering review. |

The sample list is fixed in the manual workflow. Changing `catalog.json` only affects the private `catalog` run. The analyzer comes from [application-modernization](https://github.com/BrettOJ/application-modernization/tree/218ea7d0fbf228ead2e8942ecaa1a38017e7c31c). The inventory command reads the current default branch of each listed repository and records the commit it inspected.

## Add a real pilot

1. **Make this repository private** before adding internal names, source locations or credentials. Restrict who can change workflows and merge to `main`. Confirm that the source owners permit inspection on GitHub-hosted runners.
2. For private source repositories, create an expiring fine-grained GitHub token scoped to the selected repositories with **Contents read-only**. Use **Settings → Secrets and variables → Actions → New repository secret** to store it as `INVENTORY_READ_TOKEN`. The private mode uses it only during read-only cloning. The sample mode never reads this secret.
3. Edit [catalog.json](catalog.json) by pull request. Use one entry per deployable service, even when several services share a repository. Set `directory` to the path containing the runtime manifest or COTS descriptor. Use `.` for the repository root. Keep identifiers unique, lowercase and DNS-safe.
4. After merging, run **Assess portfolio** on `main` with scope `catalog`. This mode checks repository visibility first. Start with one service. Use up to 100 entries per batch.

```json
[
  {
    "id": "orders-api",
    "repository": "example-org/orders",
    "directory": "src/api"
  }
]
```

An `unavailable` entry fails the job but preserves the other results. Check token access, organization approval, directory, size and timeout. A `preview` result calls for owner review. A `ready` result means the static checks passed. Validate the service with its own tests before publishing.

## After inventory

Use the [application onboarding guide](https://github.com/BrettOJ/application-modernization/blob/218ea7d0fbf228ead2e8942ecaa1a38017e7c31c/docs/onboarding.md) to add a preview workflow to one selected application. Leave publishing off. Keep GitOps state and registry credentials outside the catalog.
