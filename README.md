# homexercise-status

Uptime checks for homexercise.com. Every 5 minutes GitHub Actions checks the API's readiness
(`https://api.homexercise.com/api/v1/health/ready`) and the website. A target that fails twice in a row, 60 s apart, gets an
open issue "Outage: <target>" assigned to the owner (GitHub emails and, with GitHub Mobile, pushes it). When it answers again
the issue gets a "Recovered" comment and closes.

Public on purpose: public repos have free Actions minutes. The workflow holds no secret and names only public URLs. The same
file is kept in `homexercise_server/.github/workflows/uptime.yml`, where it is skipped because that repo is private.

GitHub turns off scheduled workflows in a repo with no activity for 60 days: if that email comes, press "Enable workflow" in
the Actions tab.
