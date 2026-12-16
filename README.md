# Automation utilities

This public repository contains only a small GitHub Actions runner shell.
Cloudflare Cron triggers it through `workflow_dispatch`; the runner checks out
the private `zjtvoid/wheretogo` repository, runs its collector, and writes back
only generated `web/data` files.

The crawler source code, parser rules, prompts, activity data, and detailed
logs remain in the private repository. The workflow intentionally does not
upload artifacts or print private collector output.
