# Models

Models own intrinsic invariants and domain behavior; explicit callers own composition and product defaults.

## Facts and invariants

- No implicit population of optional children or product defaults. The owning use case initialises them, copies configuration and picks presets explicitly (`Table#add_default_view`); no hidden initialisation callbacks or caller-specific validation exceptions. Intrinsically required structure still belongs to the primitive.
- Validate intrinsic configuration once at its owner, consistently across callers. Uniqueness is backed by unique indexes, ownership by foreign keys ([migrations](migrations.md)); permissions live in [policies](authorization.md).
- Store simple domain facts and derive generic shapes and API representations, never the reverse. Columns for known configuration, child records for behavior-rich choices (identity, order, associations); JSON only for unknown or opaque payloads and dynamic user data.
- Independent options are attributes, genuinely different types are types. Concrete owners declare classifications; allow a real unknown or not-applicable state over a misleading default. Protocol metadata must stay distinguishable from ordinary valid data.
- Make invalid combinations unrepresentable through ownership: derive context through one owner instead of storing independent references and policing their agreement. One short public operation beats a coordination protocol.

## Query and organise

- State predicates and derived data live on their owner; reuse canonical metrics, do not recompute them.
- Query the entities the feature represents, not join or reference rows that multiply them. Associations and `has_many :through`; count without loading collections; preload bounded associations.
- `dependent:` follows real lifecycle ownership and keeps required history. Soft deletion only where already established. No parsed markdown or duplicate facts.
- Declaration order: concerns, constants, associations and scopes, enums, normalisation and validation, callbacks, nested attributes and broadcasts, class methods, instance methods, private methods.
- Statuses are strings backed by an owning constant.

## Edit and transition

- Drafts and previews use real unsaved models and nested attributes; a separate form object only for a need native assignment cannot express. Edits keep nested IDs and `_destroy` markers; copies duplicate children without their identities, never by round-tripping URL serialisation.
- Explicit transitions and guards, using the `verb_now!` / `verb_later!` convention; jobs delegate to the domain method and keep only execution concerns. Synchronous results stay synchronous.

## Effects

Callbacks only for unavoidable local invariants. External effects after commit; mail with `deliver_later`. Keep enqueue decisions consistent with state changes and retries idempotent. Generated files go through Active Storage. Broadcast background changes through the established model mechanism. Rescue narrowly, keep the failure's meaning, and never report failures in a way that can fail validation again.
