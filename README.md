# AF Coworker Custom Action

Salesforce metadata package that adds an **AF Coworker** custom action to the Life Sciences Cloud (LSC) Home Page. The action launches an external URL that opens the Agentforce "Ask" assistant experience for field reps.

## What it does

The action is deployed as a `LifeSciConfigRecord` under the `CustomAction` config category and shows up in **Setup > Custom Actions** alongside the org's other actions (Quick Actions, URL actions, etc.):

![Custom Actions list](./docs/custom-actions-list.png)

Opening the record shows its configuration:

![Edit Custom Action](./docs/edit-custom-action.png)

| Field | Value |
|---|---|
| Label | `AF Coworker` |
| Name | `CustomAction_AFCoworker` |
| Entity Type | Home Page |
| Action Type | URL |
| Target Type | Internal |
| Action Target | `https://trailsignup-f6b64eb2870155.lightning.force.com/lightning/search/agent` |

When tapped from the Home Page, it opens the Agentforce "Ask" panel where users can type natural-language requests (e.g. *"What's changed with my enterprise accounts since last Wednesday?"*):

![Ask Home experience](./docs/ask-home-experience.png)

## Project structure

```
force-app/main/default/lifeSciConfigRecords/
  └── CustomAction_AFCoworker.lifeSciConfigRecord-meta.xml
manifest/
  └── package.xml
sfdx-project.json
```

## Deploying

This is an sfdx source-format project targeting API version **66.0**.

```bash
sf project deploy start --manifest manifest/package.xml --target-org <org-alias>
```

Or deploy the source directly:

```bash
sf project deploy start --source-dir force-app --target-org <org-alias>
```

## Retrieving

```bash
sf project retrieve start --manifest manifest/package.xml --target-org <org-alias>
```
