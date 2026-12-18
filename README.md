# chrisguidry/.github

The settings of every repository under github.com/chrisguidry that is
neither a fork nor archived, managed with Terraform.

[`repositories.yaml`](repositories.yaml) lists the repositories and what
each one sets beyond the standard.  The standard is:

- Pull requests merge by squash, titled and described by the pull request,
  or by rebase, and never with a merge commit.  A merged branch is deleted.
- Dependabot opens one pull request a week for each package ecosystem
  the repository lists, and for its GitHub Actions, with every update
  that is at least a week old.  Terraform writes the repository's
  `.github/dependabot.yml`, and writes it again over a change made there.
  For a Python library, Dependabot updates only `uv.lock`, and for a
  Python application it also raises the requirements in `pyproject.toml`.
  A repository with no workflows and no dependencies gets no file.
- Dependabot alerts and security updates, secret scanning, and push
  protection are on.  CodeQL's default setup is on, unless the repository
  runs CodeQL from a workflow of its own.
- A workflow's `GITHUB_TOKEN` only reads unless the workflow asks for
  more, and no workflow approves a pull request.  A pull request from a
  fork by someone who has never contributed waits for approval before its
  workflows run.
- Every repository has a `simmer` label.  The owner adds it to an issue or
  a pull request to hand that thread to the `chrisguidry-simmer` GitHub
  App's triage, and only the owner's use of it does anything.
- main keeps a linear history that no one force-pushes or deletes.  A
  repository in the `pr` tier also takes changes only through a pull
  request whose `All checks passed` job succeeded.  A repository in the
  `checks` tier requires that job of everything but an admin's own push,
  so that auto-merge waits for CI.
- Only the repository's admins create, move, or delete a tag.  A
  repository with `workflow_tags` lets a workflow create one too.
- Private vulnerability reporting is on, so a stranger can report a
  vulnerability to the owner alone.

[`images/`](images/README.md) holds the standard for a repository that
publishes a container image: the OCI keys it writes, and the bake file
that writes them.

A private repository gets no secret scanning, CodeQL, or private
vulnerability reporting, because GitHub offers them only on a personal
account's public repositories.  Its rulesets and auto-merge need GitHub
Pro, and an apply fails without it.

## Applying

The state is in a Linode Object Storage bucket (see `backend.tf`).

```
export AWS_ACCESS_KEY_ID=…      # the bucket's access key ID
export AWS_SECRET_ACCESS_KEY=…  # and its secret
export GITHUB_TOKEN=$(gh auth token)
export TF_VAR_settings_app_id=…  # the chrisguidry-settings App's ID
terraform plan
terraform apply
./code-scanning.sh          # report each repository whose CodeQL is off
./code-scanning.sh --apply  # and turn it on
./actions.sh                # report each repository whose forks' pull requests run without approval
./actions.sh --apply        # and require it
./vulnerability-reporting.sh          # report each repository whose private vulnerability reporting is off
./vulnerability-reporting.sh --apply  # and turn it on
```

A new entry in `repositories.yaml` creates its repository.  An entry for
a repository that already exists adopts it by import, and the plan fails
when GitHub has a repository that the file does not list.

To archive a repository, archive it on GitHub with `gh repo archive`,
remove each of its instances from the state with `terraform state rm`,
and then drop its entry.  Dropping the entry alone fails the plan,
because `prevent_destroy` refuses to archive the repository, and the
plan still finds it unarchived on GitHub.

## CI

A pull request plans and posts the plan as a comment on itself, which
each run updates.  A push to main applies, turns on any CodeQL
that is off, requires approval for forks' pull requests where it is
not required, and turns on private vulnerability reporting where it is
off.  A daily run fails when its plan has any change in it, or
when any of the scripts finds a repository to change, which catches a setting changed by hand, an
unlisted repository, and a GitHub App key that stopped working.

The workflow acts as the `chrisguidry-settings` GitHub App, which the
account owns and has installed on every repository, with Administration
read and write, Issues read and write for the labels, and Contents read
and write for each repository's `dependabot.yml`.  The App's ID is in the
variable `SETTINGS_APP_ID`, and the `main checks` rulesets let that App
commit to main.  Each run makes a token of the App's that lasts an hour, with
those permissions and no others, from the App's client ID in the variable
`SETTINGS_APP_CLIENT_ID` and its private key in the secret
`SETTINGS_APP_PRIVATE_KEY`.  The key does not expire.  To replace it,
generate a second key on the App's page, set the secret to it, and delete
the first.  The other secrets are `STATE_ACCESS_KEY_ID` and
`STATE_SECRET_ACCESS_KEY`, the bucket's access key.
