# Authorization (Pundit)

Policies own permission decisions; domain objects own intrinsic validity.

## Enforce

- `ApplicationPolicy` denies by default; permissions are opted into. `verify_authorized` everywhere, `verify_policy_scoped` on indexes. Only established unauthenticated entry points skip; never widen a skip to make an action pass.
- Authorize the matching action (`new?` for `new`), normally `authorize @record`. Anything that changes state, deletes, sends or charges needs its write permission, never just `show?`.
- A distinct operation with different rules gets its own policy, delegating shared access to the related policy and adding only its predicate. Permissions follow meaningful lifecycle state.

## Scope

- Load nested records through the authorized parent, then authorize: `@account.invoices.find(params[:id])`. `policy_scope` for indexes; don't repeat scoping where association ownership and authorization already cover it. Model multi-hop relationships with associations.
- Keep composition short and explicit: reuse established scopes and predicates, no parallel permission state or redundant checks. Brevity never removes enforcement or tenant isolation.
- Protected files go through the established authorized path; a signed or blob URL alone is not application permission.

## One contract

Views ask the same policy methods; a disabled control never replaces server authorization. No permission branches in controllers, validations or utilities; no class-switch dispatch. Before changing access, settle sharing, archived records, ownership transfer and in-flight behavior for this request, and fix the rule rather than its symptoms.

## Verify

The meaningful allow/deny matrix and tenant isolation, through policy tests and narrow request tests ([tests](tests.md)).
