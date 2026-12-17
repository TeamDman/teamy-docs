# Who gets to move the hand?

*A Cursor Hero design note, 16 December 2026.*

A fingertip touches a key. The code that curls the finger doesn't need the whole body. The system that renders the contact doesn't need to own the rig. And an agent that asks whether contact occurred doesn't necessarily get to know the answer.

The common question is **what is the smallest part we can name and grant access to?** Rust, Bevy, Facet, Cloud Terrastodon, and Minecraft modding answer different parts of that question. Treating them as one kind of access is where the interesting mistakes happen.

## Can a skeleton be a Rust struct?

Yes. For a fixed human rig, a struct can make required anatomy structural rather than conventional: `Skeleton { spine, left_arm, right_arm, … }`, with `Hand<T> { thumb: T, index: T, … }`. A function can take only the part it actually needs. This is a more useful guarantee than “there ought to be an entity tagged Index somewhere.” It doesn't make a generated skeleton anatomically correct.

[MS-Human-700](https://github.com/LNSGroup/MS-Human-700/blob/2d686957aefd5739cf4d2859a6acfd94c8f84400/README.md) is a MuJoCo **musculoskeletal** model, with separate whole-body, locomotion, and arm/hand variants. The 700 count refers to muscle actuators, not bones. The README lists 90 bodies for the whole-body model before optimization and 127 for its more detailed right-arm/hand model; a detailed hand isn't necessarily a slice of the full-body representation. Borrow its distinctions: skeleton topology, joint axes and ranges, and muscle/actuator routing are separate. Muscles can cross joints; imported rigs vary. Put fixed anatomical roles in named records, but use validated IDs and tables for relationships and mappings that vary per rig. A hierarchy of nested structs needn't be the whole simulation format.

### Where Bevy belongs

Bevy gives us dynamic instances, scheduling, transforms and rendering. A `Transform` belongs to an entity; Bevy queries declare component-level access and the world resolves the matching entities. A typed struct can itself be a component. The [skinning component](https://docs.rs/bevy/latest/bevy/mesh/skinning/struct.SkinnedMesh.html) maps ordered joint entities and inverse bind poses; these are not anatomical roles. That isn't weaker across the board. It is weaker at expressing **one complete rig of a specific shape**, but better at expressing “update the current set of all renderable joints.”

I would make the typed rig authoritative, keep pose state separate from topology and calibration, and use Bevy as the projection for entities, animation and rendering. The binding is its own boundary:

- `Hand<Pose>`: thumb and index are distinct owned Rust storage.
- `Hand<Entity>`: thumb and index are distinct **slots**, but the same entity ID can be in both. An entity can also be gone.
- Validate required roles, live targets, uniqueness where required, and expected hierarchy at bind/rebind. Use Bevy's checked mutable lookup (for example [`Query::get_many_mut`](https://docs.rs/bevy_ecs/latest/bevy_ecs/system/struct.Query.html#method.get_many_mut)) before mutating runtime targets. Swap wrist and fingertip IDs and the lookup may still succeed: existence, non-aliasing, and correct anatomy are three different checks. Bevy also sees a write to `HandPose` as a component write, not a write to one finger; split components and system queries only if that granularity matters to scheduling.

There is a second kind of overlap: the [MS-Human-700 hand XML](https://github.com/LNSGroup/MS-Human-700/blob/2d686957aefd5739cf4d2859a6acfd94c8f84400/Body_Manipulation/Body_Arm_Hand_r.xml#L486-L526) gives the proximal index phalanx both splay and bend axes. Those can be disjoint fields in memory, yet they contribute to **one** rendered transform. Compose them once in the rig's specified order rather than having two systems overwrite each other. Memory independence is not physical independence.

The old public [Cursor Hero base](https://github.com/TeamDman/Cursor-Hero/tree/9ba3be8c66d468f0d3e54da5e6b1b4cd0e7718e5) is a Bevy reference, not evidence that the current v2 work already implements this design. See [the rig and motion references](modelling-biology.md#cursor-hero-v2).

## The interesting part of partial borrows

[Stable Rust already splits disjoint struct fields](https://doc.rust-lang.org/reference/expressions/field-expr.html#borrowing). This works:

```rust
struct Arm { curl: f32 }
struct Skeleton { left: Arm, right: Arm }

fn set_curls(skeleton: &mut Skeleton) {
    let left = &mut skeleton.left;
    let right = &mut skeleton.right;
    left.curl = 0.5;
    right.curl = 0.25;
}
```

Replace the first borrow with an ordinary method `left_arm(&mut self) -> &mut Arm`. As long as the returned loan is live, the receiver signature lets the caller conclude only that the **whole** skeleton was borrowed. The body could use fields the caller cannot see; the caller doesn't recheck it. Stable alternatives are explicit field arguments, smaller receiver structs, or a method that returns both disjoint references together.

[Pak et al., *Partial Borrows in Rust*, §§1 and 3](https://arxiv.org/pdf/2611.20576#page=2) make the field footprint part of a checked **view type**. In their proposal, the equivalent signature is:

```text
fn left_arm(&mut {mut left} self) -> &mut Arm
```

Now the method body is restricted to the view and calling code can retain a loan of the left arm while borrowing the right. A view can name a nested path and mix shared and mutable access. This is prototype compiler syntax, not something to put in our stable build. The paper reports a modified rustc and a mechanized soundness result for its extended Aeneas model, not a proof about all of Rust. Its [appendix](https://arxiv.org/pdf/2611.20576#page=94) also shows a revealing privacy tension: a public view can expose the **name** of a private field, even without exposing its value.

## Does Facet support partial borrows?

**No, not as a Rust language or borrow-checking feature.** [Facet](https://facet.rs/contribute/core-concepts/) reifies type and field metadata; the derive and the reflection APIs let runtime code describe and walk a value. In the [reviewed Teamy Facet revision](https://github.com/TeamDman/facet/tree/f570b6e2eefe888b870242836ea40c13e08d5a5f), [`PeekStruct::field_by_name`](https://github.com/TeamDman/facet/blob/f570b6e2eefe888b870242836ea40c13e08d5a5f/facet-reflect/src/peek/struct_.rs#L38-L62) can return shared field views, while [`PokeStruct::field_by_name`](https://github.com/TeamDman/facet/blob/f570b6e2eefe888b870242836ea40c13e08d5a5f/facet-reflect/src/poke/struct_.rs#L40-L75) borrows the cursor mutably and ties the resulting `Poke` to that borrow. Keeping it alive prevents a second call even if the two strings name different fields. [`Partial`](https://github.com/TeamDman/facet/blob/f570b6e2eefe888b870242836ea40c13e08d5a5f/facet-reflect/src/partial/mod.rs#L247-L258) is a builder for partially initialized values, not a feature of the Rust borrow checker. The [mutable path API](https://github.com/TeamDman/facet/blob/f570b6e2eefe888b870242836ea40c13e08d5a5f/facet-reflect/src/poke/value.rs#L471-L513) can consume the parent cursor to return a single child; it is not a split into two children. A reflected field name does not tell rustc that a method's receiver loan is narrower.

I would use Facet for schemas, inspection and a validated rig binding format. For a known pair of fields, expose an ordinary typed projection such as `arms_mut() -> (&mut Arm, &mut Arm)`. For dynamic addresses, do not create two mutable references merely because their strings differ: reject overlaps (including ancestors), aliases through handles, and invalid targets. Reflection helps name the request; the API that owns the data must still enforce it.

## Cloud Terrastodon: small access is not small disclosure

The shell design discussed for the [Cloud Terrastodon](https://github.com/AAFC-Cloud/Cloud-Terrastodon) rewrite separates permission to **run** an operation from permission to **disclose** its result. A pipeline can feed a hidden value into a permitted operation without putting it into the agent's context. The rewrite's provenance join combines source lineage and keeps the stricter visibility; a public input beside a hidden input doesn't make the result public. A hidden parent also isn't made visible just by selecting a field. Source review of the development implementation, not a released or audited security guarantee.

Suppose a pipeline takes a hidden fingertip pose and a public key height, and returns `did_press`. That result is one bit, yet it reveals something about the hidden pose. Choosing whether to emit a row, raising a different error, or changing output count can also reveal data. The rewrite distinguishes metadata intentionally exposed by contract from data-dependent answers: a plain list count can be allowed metadata, but counting only the elements matching a secret-dependent predicate is not equivalent. Selecting a field is not declassification; release needs an explicit policy or independently authorized projection. Keep the bound operation, scope, retained result and disclosure decision distinct. See [delegated authority](delegated-authority.md). This is a design comparison, not a claim that Rust borrowing or Facet enforces end-to-end confidentiality.

## Minecraft: one field, a very different grant

[Superior Placement's access transformer](https://github.com/TeamDman/Superior-Placement/blob/08501f5812fe96ee14eb088757e062d09e77485a/src/main/resources/META-INF/accesstransformer.cfg#L1) makes `Minecraft.rightClickDelay` public under the mapped name. Its [tick handler](https://github.com/TeamDman/Superior-Placement/blob/08501f5812fe96ee14eb088757e062d09e77485a/src/main/java/ca/teamdman/superiorplacement/SuperiorPlacement.java#L32-L46) then reads/writes that field directly. That's a Forge access transformer, **not runtime reflection** in this version. The reflection memory is real too: [Animus's Builder Sigil](https://github.com/TeamDman/Animus/blob/5df55c29851c0080f22740ed68d6e3616090c829/src/main/java/com/teamdman/animus/client/BuilderSigilClientHelper.java#L19-L50) looks up `rightClickDelay`, calls `setAccessible(true)` and uses reflected integer reads and writes. Its fallback picks the first declared `int`, but [Java does not promise declaration order](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Class.html#getDeclaredFields%28%29). That is a risk, not evidence it actually picked the wrong field. Knowing that something is an `int` doesn't make it the cooldown, just as finding two mutable `Transform`s doesn't make them the wrist and fingertip. Both can name a particular member; neither gives this one use an exclusive lifetime or controls who can see the output. The access transformer actually widens visibility of the transformed class member, opposite to the narrow-receiver intent of a view.

## One experiment, four failure cases

1. Borrow two owned arm poses on stable Rust while keeping unrelated topology untouched. Keep a compile-fail example for the whole-receiver case.
2. Bind a tiny rig to Bevy and reject both duplicate live IDs and a stale ID after despawn. A reflected path or a typed rig slot cannot substitute for this check.
3. Drive one finger/key contact from synthetic events. Replay and live delivery should agree until the first divergent event; a repeat must not animate a second physical strike.
4. Derive contact from a synthetic hidden input. The operator may receive it if allowed, but the agent gets neither the value nor a revealing yes/no unless release is explicit.

The useful overlap isn't “everything is reflection.” It's that **shape, address, access and disclosure are four different contracts**. The first slice should prove each at the boundary that owns it, without depending on a compiler prototype or changing the current Bevy runtime.
