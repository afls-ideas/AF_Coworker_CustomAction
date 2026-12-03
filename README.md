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
| Action Target | `https://<your-my-domain>.lightning.force.com/lightning/coworker` |
| Org Level | `true` (required — see [Visibility](#visibility-why-isorglevel-must-be-true)) |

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

## Before you deploy: set your org's URL

The Action Target in the metadata is a placeholder. Replace `YOUR-MY-DOMAIN` with your org's My Domain (e.g. `acme` for `https://acme.lightning.force.com`):

```bash
sed -i '' 's/YOUR-MY-DOMAIN/<your-my-domain>/' \
  force-app/main/default/lifeSciConfigRecords/CustomAction_AFCoworker.lifeSciConfigRecord-meta.xml
```

(On Linux, drop the `''` after `-i`.)

## Deploying

This is an sfdx source-format project targeting API version **68.0**.

```bash
sf project deploy start --manifest manifest/package.xml --target-org <org-alias>
```

Or deploy the source directly:

```bash
sf project deploy start --source-dir force-app --target-org <org-alias>
```

## After deploying: regenerate the mobile metadata cache

The iPad app only picks up new or changed actions after the mobile metadata cache is regenerated. In the **Admin Console**, regenerate the cache for each profile that should see the action (e.g. Field Medical for MSLs), then refresh metadata on the device (or log out and back in).

## Visibility: why `isOrgLevel` must be `true`

Custom actions are **not** scoped to profiles the way Quick Actions are:

- Creating a profile-level `LifeSciConfigAssignment` for a `CustomAction` record is rejected: *"You can't set profile-level assignments for the CustomAction category."*
- Quick Actions do have a `Profiles` field, but their `ActionName` only accepts predefined actions (Email, NewVisit, IntelligentContent, …), so they can't be used to wrap a custom action.

With `isOrgLevel=false` and no assignment, the action is deployed and active but **no user sees it** on the iPad. Setting `isOrgLevel=true` makes it visible to **every** profile whose mobile metadata cache is regenerated. There is no per-profile option.

If you already deployed an earlier version with `isOrgLevel=false`, either redeploy this version or fix it in place via the Tooling API:

```bash
sf data update record --use-tooling-api --target-org <org-alias> \
  --sobject LifeSciConfigRecord --where "DeveloperName=CustomAction_AFCoworker" \
  --values "IsOrgLevel=true"
```

Then regenerate the mobile metadata cache.

## Troubleshooting: action not showing on the iPad

1. **Org level:** confirm `IsOrgLevel = true`:
   ```bash
   sf data query --use-tooling-api --target-org <org-alias> \
     -q "SELECT DeveloperName, IsActive, IsOrgLevel FROM LifeSciConfigRecord WHERE DeveloperName='CustomAction_AFCoworker'"
   ```
2. **Active:** `IsActive` must be `true`.
3. **Cache:** the mobile metadata cache for the user's profile must have been regenerated (status *Published*) **after** the change.
4. **Device:** refresh metadata in the app, or log out and back in.
5. **Action Target:** make sure it points at *your* org's domain, not the placeholder or another org.

## Retrieving

```bash
sf project retrieve start --manifest manifest/package.xml --target-org <org-alias>
```
