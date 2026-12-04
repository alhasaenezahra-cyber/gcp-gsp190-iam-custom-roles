# Google Cloud IAM – Custom Roles and Least Privilege (GSP190)

## Project Overview

In this guided Google Skills lab, I configured and maintained custom IAM roles in a temporary Google Cloud project. I reviewed available permissions, used YAML and the Google Cloud CLI to manage role definitions, and checked the state of a restored role.

## Tools & Technologies

| Tool or technology | Use in the lab |
| --- | --- |
| Google Cloud IAM | Reviewed permissions, role metadata and project-level custom roles. |
| Cloud Shell and Google Cloud CLI (`gcloud`) | Inspected IAM configuration and managed role definitions and lifecycle states. |
| YAML | Defined and updated a project-level custom role. |

## Technical Skills Demonstrated

- Inspected testable permissions and grantable roles, and reviewed the metadata of the basic Viewer role (`roles/viewer`).
- Defined project-level custom roles using YAML and CLI flags.
- Updated permission sets while retaining the existing permissions documented in the lab report.
- Checked the state of a custom role after deletion and restoration.

## IAM Permissions and Custom Roles

| Project-level custom role | Initial permissions | Permissions added |
| --- | --- | --- |
| `editor` | `appengine.versions.create`, `appengine.versions.delete` | `storage.buckets.get`, `storage.buckets.list` |
| `viewer` | `compute.instances.get`, `compute.instances.list` | `storage.buckets.get`, `storage.buckets.list` |

The custom `viewer` had a project-level definition. The basic Viewer role (`roles/viewer`) was inspected separately.

## YAML Role Definitions

I used YAML to define the custom `editor` role and its included permissions. The YAML-based update retained the App Engine permissions and added two Cloud Storage bucket permissions. Reviewing the included permissions together makes it easier to see which access a change adds or preserves.

## Role Creation and Permission Updates

The report documents two methods: YAML for `editor` and CLI flags for `viewer`. A Cloud Shell excerpt records the creation of `editor`. The report narrative documents the creation of `viewer` and the addition of the bucket permissions to both roles.

## Custom Role Lifecycle

### Original Role Lifecycle Diagram

![Lifecycle of the custom viewer role, from configuration through disabling, deletion and restoration at the DISABLED stage.](diagrams/custom-role-lifecycle.svg)

### Disabling, Deleting and Restoring Roles

The report documents disabling the custom `viewer` role before deleting it. The recorded Cloud Shell output shows the role marked as deleted and subsequently restored with its stage still set to `DISABLED`. The final stage confirms the state of the role definition after restoration. Effective access for a principal would require a separate check of the relevant bindings and permissions.

## Least-Privilege Security Analysis

In this lab, the `editor` role combined App Engine version changes with Cloud Storage bucket reads, while `viewer` combined Compute Engine instance reads with bucket reads. In a production design, each permission should have a documented purpose and match the duties of the principals who receive it. Review the included permissions to determine what access a role provides.

## Security Observations and Recommendations

- Review permission changes and affected bindings before modifying a shared role.
- Keep unrelated permissions in separate roles where the same principals do not need both sets of access.
- After restoration, verify the role stage and review the affected bindings before approving reactivation.
- Test intended access with a representative principal and confirm that operations outside its duties are denied.

## Verified Assessment Result

The Google Skills Progress dashboard records **IAM Custom Roles** as completed and passed on **16 November 2026**, with a score of **100/100 (100%)**. The dashboard verifies the overall assessment result. The lab report documents the practical work.

## Key Lessons Learned

- Review the permissions inside a role before relying on its name.
- Check that an update preserves required permissions and adds only the intended ones.
- Verify a role’s stage after restoration and assess effective access separately.

## Verified Official Lab Reference

[Google Skills · IAM Custom Roles (GSP190)](https://www.skills.google/focuses/1035?parent=catalog)

### Acknowledgements and Disclaimer

This portfolio documents my personal learning experience and practical skills developed through the Google Skills GSP190 guided hands-on lab.

This independent educational portfolio is not affiliated with, sponsored by or endorsed by Google.

All third-party trademarks and materials remain the property of their respective owners.
