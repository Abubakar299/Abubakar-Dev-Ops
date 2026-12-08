# Challenge 2 – Check Terraform formatting with GitHub Actions

I built a GitHub Actions workflow that checks the formatting of `main.tf` whenever a push changes this challenge folder or the workflow file. The runner checks out the repository, installs Terraform 1.17.1, and runs `terraform fmt -check -diff`.

[View the workflow](../../../.github/workflows/terraform-format.yml)

## How I tested it

**Run #2 failed as expected.** I deliberately added extra spaces before `=` in the `value` line. The workflow log showed the exact line Terraform wanted to change.

![Run 2 showing the spacing difference in main.tf](screenshots/01-terraform-format-failed.png)

**Run #3 passed.** I ran `terraform fmt` locally, committed the corrected file, and pushed it. GitHub Actions repeated the same check and found no formatting differences.

![Run 3 showing the successful Terraform formatting check](screenshots/02-terraform-format-passed.png)

## Try it locally

From the repository root, check the file and display any formatting differences:

```bash
terraform fmt -check -diff 08-cicd/projects/challenge-2/main.tf
```

To apply a formatting fix:

```bash
terraform fmt 08-cicd/projects/challenge-2/main.tf
```

Run the check again. If the file is correctly formatted, the command exits successfully without printing a diff.