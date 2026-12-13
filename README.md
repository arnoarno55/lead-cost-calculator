# lead-cost-calculator
A B2B lead cost calculator for comparing campaign quality and acquisition costs. Live at https://arnaudjoakim.com/lead-cost-calculator/

Change a campaign input to check that the target cost updates. The portfolio homepage is managed separately.

## Publishing

Changes to `calculator.css`, `index.html` on `main` trigger **Publish to InMotion** in GitHub Actions. Deployment code changes also trigger a check. Review changes on a branch first. A merge is a release. The workflow previews phone and desktop layouts with the shared /brand/ assets, then publishes only the listed files and checks their live bytes over HTTPS. No hosting password is stored in GitHub.

To retry, run the workflow manually on the latest main. To roll back, revert the affected files on main. A direct cPanel change pauses deployment if it conflicts with GitHub. Reconcile both copies first. New filenames require a matching change to the server allowlist, client and workflow. For local checks, run `python3 -I deploy.py check` with Python 3.10+, Node and Chrome available. The deployed page uses the site's shared /brand/ directory.
