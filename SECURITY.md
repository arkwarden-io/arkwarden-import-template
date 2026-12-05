# Security policy

This repository is a template: its workflows and configuration are what a new repository starts from. Vulnerabilities in ArkWarden Import itself, the tool the workflows run, belong to its own repository: see its [security policy](https://github.com/arkwarden-io/arkwarden-import/security/policy).

## Supported versions

Only the latest commit on `main` is supported: a fix lands there, and repositories created from the template take it by copying the changed files. Upgrade to the latest `main` before reporting, if you can.

## Reporting a vulnerability

Please report vulnerabilities privately, and don't open a public issue. Use GitHub's private vulnerability reporting: [report a vulnerability](https://github.com/arkwarden-io/arkwarden-import-template/security/advisories/new) (the repository's **Security → Report a vulnerability**).

Include the affected file or commit, how to reproduce the issue, and its impact.

## What happens next

- **Acknowledgement** within 5 working days.
- **Assessment** within 10 working days of that: whether it is a vulnerability, how severe, and what a fix involves. You hear the outcome either way.
- **A fix** on `main`, aimed at within 90 days of the report, sooner for a severe one. You're kept up to date until it ships.
- **Disclosure**: a GitHub security advisory, with a CVE where one applies, once the fix is on `main`. You can agree a different date with us. Reporters are credited in the advisory unless they ask not to be.

## Scope

In scope, for example:

- A workflow that exposes a secret, or lets a pull request or an untrusted input run with the cloud identity's access.
- A workflow that writes, or makes Terraform apply, a change to a cloud: the workflows only read the cloud and write files.
- A workflow permission broader than the job needs, or an action not pinned to a full commit SHA.

Not in scope: vulnerabilities in ArkWarden Import (report them in its repository), in Terraform, OpenTofu, the providers or the clouds themselves (report those to their maintainers), and what a configuration does once you apply it.
