# nexus-stats

Daily snapshot of the downloads and endorsements on my Nexus Mods uploads.

A GitHub Actions workflow runs once a day, asks the public Nexus Mods GraphQL API for every mod uploaded by evilbananas, and commits the result to `nexus-stats.json`. No API key is needed.

Run it by hand from the Actions tab with "Run workflow".
