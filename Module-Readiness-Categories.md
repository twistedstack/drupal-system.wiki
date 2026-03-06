---

# Recommended Final Category Set

| Category | Meaning |
| -- | -- |
| **D11 Ready** | Stable, compatible, low risk |
| **D11-Compatible, Pending Evaluation** | Stable D11-compatible version exists, but business/technical validation is still needed |
| **D11 Beta Path Available** | Beta version provides D11 compatibility and may be a viable path |
| **No Supported D11 Path Yet** | No supported stable/beta D11 path currently available |
| **Post-Update Validation Required** | Module or core has been updated and testing is required to confirm outcome |





## 1\. **D11 Ready**

Use for modules that:

* have a stable Drupal 11-compatible release
* are compatible in code and dependency requirements
* show low implementation risk
* do not require special remediation beyond standard validation

---

## 2\. **D11-Compatible, Pending Evaluation**

Use for modules that:

* have a stable and supported Drupal 11-compatible version
* are technically ready for upgrade
* still require evaluation and pre-testing due to functional, integration, or regression risk

This is a strong label for modules that are **ready in principle, but not yet approved in practice**.

---

## 3\. **D11 Beta Path Available**

Use for modules that:

* are not supported for Drupal 11 through a stable release currently in use
* do have a beta release that provides Drupal 11 compatibility
* may be viable, but need risk review and testing before adoption

This helps distinguish beta-based options from fully supported ones.

---

## 4\. **No Supported D11 Path Yet**

Use for modules that:

* do not have a stable or beta Drupal 11-compatible release
* may only have a dev release or alpha version
* may require waiting, monitoring, patching, or replacement with an alternative solution

---

## 5\. **Post-Update Validation Required**

Use for modules that:

* have already been updated locally, or were impacted by a Drupal core update
* now require structured validation to confirm they remain stable and compatible
* may pass, reveal conflicts, or require rollback based on testing results

This is the best category for your new need.



---

# Testing Workflow: Pass, Conflict, or Rollback

Use this workflow after either:

* a **module update**
* a **Drupal core update**
* a **dependency/composer update**
* or a **combined D11 readiness change**

## Step 1. Confirm upgrade integrity

Validate that the update completed cleanly.

Check for:

* successful Composer update
* no dependency resolution issues
* no failed database updates
* no config import failures
* no PHP fatal errors or warnings blocking execution

### Decision

* **Pass to next step** if environment is healthy
* **Conflict** if dependency/config/update issues appear
* **Rollback** if site is unstable or unrecoverable without reversion

---

## Step 2. Verify module enablement and site availability

Confirm:

* site loads normally
* admin UI is accessible
* affected module is enabled
* no immediate errors in logs
* critical pages render correctly

### Decision

* **Pass** if basic platform behavior is normal
* **Conflict** if errors are isolated and diagnosable
* **Rollback** if update causes severe site disruption

---

## Step 3. Execute focused functional testing

Test the module’s primary business functions.

Examples:

* content creation/edit workflows
* form submissions
* media handling
* search behavior
* caching behavior
* permissions/access
* integrations with related modules
* custom code dependencies
* cron/queue behaviors if relevant

### Decision

* **Pass** if all critical functions succeed
* **Conflict** if regressions are found but may be fixable
* **Rollback** if core module purpose is broken or business-critical flows fail

---

## Step 4. Review integration impact

Assess related dependencies and custom code.

Review:

* custom modules calling the updated module
* theme-layer dependencies
* API/interface changes
* hook/event/subscriber behavior
* config dependencies
* contrib module interoperability

### Decision

* **Pass** if downstream integrations are unaffected
* **Conflict** if issues require remediation, patches, or coordinated updates
* **Rollback** if dependent systems fail in a way that blocks release

---

## Step 5. Inspect logs and deprecations

Review:

* watchdog / dblog
* PHP logs
* web server logs
* Composer warnings
* deprecation notices
* schema/config warnings

### Decision

* **Pass** if no critical errors appear
* **Conflict** if issues are non-blocking but require follow-up
* **Rollback** if logs show high-risk failures, repeated exceptions, or data integrity concerns

---

## Step 6. Assess content/config/data integrity

Confirm that the update did not corrupt or alter expected behavior in:

* existing content
* field data
* entity references
* configuration
* display modes
* migrations or stored data structures

### Decision

* **Pass** if no integrity issues exist
* **Conflict** if repair is possible without reversion
* **Rollback** if data loss, corruption, or invalid configuration occurs

---

## Step 7. Final disposition

Assign one of three outcomes:

### **Pass**

Use when:

* update succeeds technically
* critical functionality works
* no major conflicts exist
* logs are clean or acceptable
* release can move forward

### **Conflict**

Use when:

* environment remains usable
* issues are identified that need remediation
* update should not yet be approved for promotion
* additional fixes, patches, or vendor monitoring are needed

Typical examples:

* minor regressions
* integration incompatibility
* UI issues
* warnings/deprecations
* incomplete test results

### **Rollback**

Use when:

* update causes site instability
* critical business functions fail
* dependency chain becomes unusable
* data/config integrity is at risk
* repair effort exceeds acceptable testing scope

---

# Simple Decision Matrix

| Outcome | When to Use |
| -- | -- |
| **Pass** | Update is stable and acceptable for progression |
| **Conflict** | Issues exist, but rollback is not immediately required |
| **Rollback** | Update introduces blocking failure or unacceptable risk |

---

# Suggested Status Labels for Testing Outcome

You may want a separate **test result** field in addition to the readiness category.

## Readiness Category

Example values:

* D11 Ready
* D11-Compatible, Pending Evaluation
* D11 Beta Path Available
* No Supported D11 Path Yet
* Post-Update Validation Required

## Test Outcome

Example values:

* **Pass**
* **Conflict**
* **Rollback**

That separation is useful because a module can be:

* **D11-Compatible, Pending Evaluation** with test outcome = **Conflict**
* **Post-Update Validation Required** with test outcome = **Pass**

---

# Recommended Workflow Status Progression

A clean workflow could look like this:

**Identified** → **Updated Locally** → **Post-Update Validation Required** → **Pass / Conflict / Rollback**

Or, if you want slightly more formal governance wording:

**Assessed** → **Upgraded in Local** → **Validation in Progress** → **Passed / Conflict Identified / Rolled Back**

---

# Suggested wording for your documentation

## Post-Update Validation Required

Modules in this category have been updated locally, or have been affected by a module or Drupal core update, and require validation testing to determine whether the update can be accepted, whether a conflict exists that requires remediation, or whether rollback is necessary.

## Testing Outcome Definitions

**Pass**
The update completed successfully and testing confirms the module is stable, compatible, and acceptable for progression.

**Conflict**
The update introduced issues, incompatibilities, or regressions that require further investigation or remediation before approval.

**Rollback**
The update caused blocking failures, instability, or unacceptable risk and should be reverted pending a safer path forward.

---

# Best-practice recommendation

For tracking, I’d use **three columns** instead of trying to force everything into one label:

| Module | Readiness Category | Current Action | Test Outcome |
| -- | -- | -- | -- |
| Example Module | D11-Compatible, Pending Evaluation | Local upgrade and validation | Conflict |

That keeps readiness, activity, and result clearly separated.

I can turn this into a polished **spreadsheet-ready matrix** with exact column names, status values, and sample entries.

## Metadata
- URL: [https://linear.app/twistedstack/issue/CMF-187](https://linear.app/twistedstack/issue/CMF-187)
- Identifier: CMF-187
- Status: Canceled
- Priority: No priority
- Assignee: Kelly Rock
- Created: 2026-03-06T06:29:30.521Z
- Updated: 2026-03-06T06:29:30.521Z