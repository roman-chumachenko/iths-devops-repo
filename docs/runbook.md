# Runbook
Waypoint, a link shortener, runs in Azure Container Apps (`ca-waypoint-roman`) in resource group 
`rg-waypoint-roman` (container registry `crwaypointroman`). Its address is 
[https://ca-waypoint-roman.ambitiousriver-becf763a.swedencentral.azurecontainerapps.io](https://ca-waypoint-roman.ambitiousriver-becf763a.swedencentral.azurecontainerapps.io).
OBS! It takes some time to run if you opening it for the first time.

## Deploy
Push to `main`. The pipeline builds, tests and deploys. It worked when the run is green
under Actions on GitHub and [/health](https://ca-waypoint-roman.ambitiousriver-becf763a.swedencentral.azurecontainerapps.io/health) shows the new version.

## Roll back
In the Azure portal under the Container App (`ca-waypoint-roman` -> Revisions and replicas), shift 100% 
of traffic back to the previous healthy revision (or redeploy/activate the prior revision). Rollback is 
confirmed when traffic points to the previous revision and [/health](https://ca-waypoint-roman.ambitiousriver-becf763a.swedencentral.azurecontainerapps.io/health) returns the expected previous version.

## Logs
In the Azure portal, open the Container App (`ca-waypoint-roman`) and inspect Show Logs (or Monitoring -> Log stream).

## Last tested
2026-12-07: deployed with the steps above, and it worked.

## Evidence
Rolled back on 2026-11-18 traffic to the previous revision on the Container App (`ca-waypoint-roman`) and verified 
[/health](https://ca-waypoint-roman.ambitiousriver-becf763a.swedencentral.azurecontainerapps.io/health) returned the previous version.
