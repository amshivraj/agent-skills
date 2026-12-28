# React and TypeScript checklist

## Hooks and state
- Effect or memo with a missing or wrong dependency; stale closure in a callback.
- Effect used to compute state that can be derived during render.
- Subscription, timer or listener with no cleanup.
- Request with no abort or ignore-stale guard: an older response can overwrite a newer one.
- State duplicated from props or from the server cache.
- Hook called conditionally.

## Rendering
- Array index as `key` on a list that reorders, inserts or deletes.
- Long list rendered in full where virtualisation or paging is needed.
- New object, array or function prop on every render into a memoised or heavy child.
- Missing loading, empty or error state; no error boundary around a new route or widget.

## Types
- `any`, a type assertion (`as`), or non-null `!` that hides a real case.
- API response trusted with no runtime validation at the boundary.
- Union handled without an exhaustive check.
- Optional field read as if it were always present.

## Security
- `dangerouslySetInnerHTML` or a URL built from user input.
- Token or secret in `localStorage`, source code or a client-side env variable.
- Permission enforced only in the UI, with no server check.
- PII sent to logs or analytics.

## Accessibility
- Control with no accessible name; click handler on a non-interactive element.
- Not reachable or operable by keyboard; focus lost after a dialog or route change.
- Meaning carried by colour alone.

## Other
- Whole library imported for one function on a first-load path.
- Form with no validation, or submit that can fire twice.
- Hard-coded user-facing string in an app that is localised.
- Test that checks implementation detail in place of what the user sees.
