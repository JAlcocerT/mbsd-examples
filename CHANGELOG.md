# Changelog

## v0.9.9 - Release Candidate, Paired

Paired with core v0.9.9, which reopens the 1.0 candidate to add torque pairs,
a spatial prismatic joint, non-overshooting tables, a cheaper constraint bias
and experimental stateful force elements. Still requires `mbsd>=0.9.8,<0.10`;
CI now checks out core `v0.9.9`.

- Every example, the gallery tests and the golden interop fixtures pass
  unchanged against core v0.9.9. Spatial results are now written as
  constrained-result v4 (core's new default bias moves them within
  integrator tolerance); `release-compatibility.json` consumes v3 and v4.
- **Tagged on a passing tree.** `v0.9.8` was tagged before two test-only
  fixes to the golden interop fixture test (quaternions compared up to sign,
  and at float32-relevant precision), so that commit failed CI. `v0.9.9`
  includes both.

## v0.9.8 - Release Candidate

Paired with core v0.9.8 (the 1.0 release candidate); requires
`mbsd>=0.9.8,<0.10` and pins CI to core `v0.9.8` for the candidate period.

- Add the Blender reference consumer (`examples/adapters/blender_consumer.py`),
  run headless in Blender with no mbsd import: it checks the transform-track
  contract before creating anything (capabilities, target, handedness, `wxyz`
  quaternions, proper axis matrix, metres, unique stable IDs, shared time
  grid, `artifact_id`), imports one keyframed empty per track with geometry
  kept as a reference, and measures `matrix_world` against every sample
  (position 4e-23 m, rotation 3e-7 rad: Blender's float32 floor). `make
  blender` runs it; `tests/test_blender_consumer.py` runs it when Blender is
  installed and always checks the contract verdicts.
- Add golden interop fixtures (`fixtures/interop/`, `make fixtures`): a real
  Cardan handoff mapped y-up to Blender z-up with geometry references, and
  ten variants that each break exactly one rule and must be rejected.

- Add `planar_counter_agitator.py`: crank, connecting rod, rack-and-pinion
  and a reverser as portable `rack()` / `gear()` meshes. The paddle sets swing
  opposite and their inertia torques cancel on the frame; same-direction and
  unmatched-inertia variants quantify it. The pinion is phased at the
  slider-crank's true mid-stroke.
- Add `planar_internal_motor.py`: a reaction wheel driven relative to its
  platform keeps the total angular momentum at zero and puts no torque on the
  frame; the absolute-drive variant shows the difference. The power balance
  uses the solved accelerations (`result.a`).
- `release-compatibility.json` consumes planar mechanism and joint-loads v3.

## v0.9.7 - Cardan Shafts, Linear Actuators, and One Spatial simulate()

- Add `spatial_cardan_joint.py`: single and double Cardan shafts using
  `parallel_axes` and `revolute_drive`, checked against the closed-form speed
  ratio, with the redundant two-revolute-bearing model rejected by `validate()`.
- Add `planar_linear_actuator.py`: excavator boom and stick driven by two
  portable `distance_drive` cylinders, with an offset-COM stick, cylinder
  forces, pivot and chassis loads, and an exact JSON replay.
- Add `planar_rocker_valve.py`: a `point_on_line` rocker tip on a valve stem,
  reporting when the valve would float.
- Move the free-body, coupled, and constrained spatial examples to
  `SpatialMechanism.simulate()` and `check()`.
- Rewrite the agent instructions and analysis playbook for the 0.9.7 surface.
- Add the Cardan and excavator gallery figures.
- Correct `release-compatibility.json` (it still described 0.9.5), move to
  `0.9.7`, require `mbsd>=0.9.7,<0.10`, and pin CI to core `v0.9.7`.

## v0.9.6 - Planar Reactions and Guardrails

- Add `planar_joint_loads.py`: slider-crank inverse dynamics with named pin
  forces, drive torque and power, shaking force, and the
  `mbsd.planar.joint_loads` v1 export.
- Add `planar_guardrails.py`: `validate` before solving, `check` after,
  tabulated-law domain errors, an exact `to_json` / `from_json` round trip, and
  the structured `NotPortableError` for callable drives.
- Add `planar_penalty_contact.py`: floor contact as a `force(fn)` callback,
  keeping contact out of core and reporting the model as non-portable.
- Add the joint-load and penalty-contact gallery figures.
- Move the examples package to `0.9.6`, require `mbsd>=0.9.6,<0.10`, and pin CI
  to the paired core `v0.9.6` tag.

## v0.9.5 - Reference Interoperability Consumers

- Add one constrained result consumed through the same neutral transform
  handoff by FreeCAD-, Blender-, and browser/PWA-oriented mappings.
- Exercise metre-to-millimetre scaling, quaternion ordering, stable body IDs,
  shared time grids, external geometry references, and content-derived artifact
  identity.
- Consume spatial-model schema v3, constrained-result schema v2, and transform-
  track handoff schema v1.
- Keep all reference mappings dependency-free; no external engine is imported.
- Move the examples package to `0.9.5` and require `mbsd>=0.9.5,<0.10`.

## v0.9.4 - Constrained Rotational Dynamics

- Add a gravity-driven spherical pendulum with constrained-result JSON and
  three-level residual reporting.
- Add a torque-driven revolute hinge checked against analytic angle and angular
  velocity histories.
- Exercise physical reactions, projection, stabilization, and the stable
  spherical/fixed/revolute joint boundary.
- Consume coupled-result schema version 2 with reproducible simulation
  identity and portable pair-interaction histories.
- Move the examples package to `0.9.4`, require `mbsd>=0.9.4,<0.10`, and pin CI
  to the paired core `v0.9.4` tag.

## v0.9.3 - Coupled Six-DOF Rigid-Body Dynamics

- Add a two-body arbitrary-orientation free-fall example with analytic
  translation checks and complete coupled-result JSON export.
- Add an equal-and-opposite pair-interaction example demonstrating total
  linear-momentum balance.
- Print the unsupported joint, constraint, and reaction-load boundary.
- Move the examples package to `0.9.3`, require `mbsd>=0.9.3,<0.10`, and pin CI
  to the paired core `v0.9.3` tag.

## v0.9.2 - Free-Body Rotational Dynamics

- Add a constant-principal-torque example checked against its analytic angular
  velocity and orientation.
- Add a torque-free asymmetric-top example that checks rotational energy and
  inertial angular-momentum conservation.
- Export a free-rigid-body JSON result while printing the unsupported
  multi-body constraint boundary.
- Move the examples package to `0.9.2`, require `mbsd>=0.9.2,<0.10`, and pin CI
  to the paired core `v0.9.2` tag.

## v0.9.1 - Fixed-Orientation Spatial Translational Dynamics

- Add an analytic constant-force translation example with dynamic-result JSON.
- Add an acceleration-driven constrained translation example exposing the
  drive reaction and all three constraint-residual levels.
- Print the unsupported rotation and torque boundary alongside preview results.
- Move the examples package to `0.9.1`, require `mbsd>=0.9.1,<0.10`, and pin CI
  to the paired core `v0.9.1` tag.

## v0.9.0 - Empty Release Correction

- The published `v0.9.0` tag accidentally referenced the same source commit as
  `v0.8.1`; it did not contain the new dynamics examples announced in its
  GitHub release.
- Version `v0.9.1` is the first release containing those examples. The
  `v0.9.0` tag remains unchanged to preserve public release history.

## v0.8.1 - Spatial Kinematics Hardening

- Exercise the strict spatial kinematic-result reader against complete 0.8.1
  exports.
- Report structural and excitation identities plus separate linear/angular
  trajectory derivative errors in the spherical-pendulum example.
- Label that example as an underdetermined prescribed kinematic path with two
  remaining degrees of freedom, not a physical pendulum simulation.
- Keep the result schema at version 1 and the spatial API experimental.
- Move the examples package to `0.8.1`, require `mbsd>=0.8.1,<0.9`, and pin CI
  to the paired core `v0.8.1` tag.
- Keep spatial dynamics examples outside this release and targeted at `0.9.0`.

## v0.8.0 - Constrained Spatial Kinematics

- Add a driven spherical pendulum-like pose sequence with published position
  and velocity residual metrics.
- Add two-body spherical-joint and fixed-attachment examples with hand-checked
  rank and degree-of-freedom expectations.
- Add a deliberately redundant model and an inconsistent model with actionable
  diagnostic output.
- Add a minimal public reader for the versioned spatial kinematic-result JSON.
- Report translation and rotation residuals separately with explicit SI units.
- Move the examples package to `0.8.0`, depend on `mbsd>=0.8,<0.9`, and pin CI
  to the paired core `v0.8.0` tag.

## v0.7.0 - Spatial Kinematics Preview

- Add an experimental spatial kinematics example using point transforms and
  velocities, resolved frames, and spherical/fixed-joint residuals.
- Move the examples package version to `0.7.0`, depend on `mbsd>=0.7,<0.8`,
  and pin CI to the paired core `v0.7.0` tag.
- Exercise the spatial-model v2 conventions used by downstream engineering
  readers while core retains validated legacy-v1 reading.
- Report point velocity, fixed-joint residual, and spherical residual-Jacobian
  metrics from the spatial kinematics preview.
- Record paired tags, the supported core range, and consumed schemas in
  `release-compatibility.json`.
- Keep the example residual-based; no general 3D position solver is claimed yet.

## v0.6.0 - Diagnostics and Validation

- Add a planar diagnostics-panel example around
  `PlanarMechanism.configuration_diagnostics()`.
- Move the examples package version to `0.6.0` and depend on
  `mbsd>=0.6,<0.7`.
- Keep the example focused on portable status metrics rather than UI code.
- Demonstrate healthy, underconstrained, and rank-deficient configurations.
- Build paired core/examples distributions and smoke-test their wheels in CI.

## v0.5.0 - Experimental 3D Vocabulary

- Add a pendulum-like spatial vocabulary example with a posed body, body-local
  frame, and spherical world-pivot joint sketch.
- Write and validate a versioned spatial-model JSON handoff artifact.
- Move the examples package version to `0.5.0` and depend on
  `mbsd>=0.5,<0.6`.
- Keep the examples 3D scope to data modeling and pose/frame/joint exports; no
  solved 3D mechanism behavior is claimed yet.

## v0.4.0 - Export Handoff

- Add a planar export-handoff example that writes mechanism JSON, result JSON,
  trajectory CSV, and named-point JSON/CSV artifacts.
- Demonstrate explicit SI units, coordinate conventions, caller metadata, and
  a portable spring-damper descriptor for engineering-data consumers.
- Parse and validate every generated handoff artifact in tests.
- Move the examples package version to `0.4.0` and depend on
  `mbsd>=0.4,<0.5`.
- Expose the installed package version through `mbsd_examples.__version__`.
- Keep generated handoff artifacts under ignored `artifacts/` output.

## v0.3.0 - Synthesis Preview

Prepared release candidate for MBSD Core `v0.3.0`.

- Add three-precision-point four-bar synthesis example.
- Add rocker function fitting example.
- Refresh the gallery generator and PNG list with synthesis outputs.
- Add numerical regression assertions for example metrics.
- Bound the paired core dependency to the compatible `0.3.x` release line and
  keep CI pinned to `mbsd-core` `v0.3.0`.
- Document the examples repo as repo-first: clone and run from source rather
  than expecting the marker wheel to contain runnable examples and gallery
  assets.
- Keep synthesis scope narrow: no large optimization batches, notebooks, CAD,
  or 3D examples in this release.

## v0.2.0 - Expanded Examples

Prepared release candidate for MBSD Core `v0.2.0`.

- Add canonical four-bar linkage, scotch-yoke, driven-pendulum, and
  undamped mass-spring energy examples.
- Refresh the gallery generator and PNG list for the expanded examples.
- Use the new core validation helpers in the expanded examples.
- Make the examples repository buildable by adding a minimal
  `mbsd_examples` package marker.
- Pin CI to the paired `mbsd-core` `v0.2.0` release tag for release
  reproducibility.
- Keep larger media, notebooks, synthesis batches, CAD/render handoffs, and 3D
  examples out of this release.

## v0.1.0 - Initial Examples

Initial examples companion release for MBSD Core `v0.1.0`.

- Add runnable driven-slider, mass-spring-damper, and slider-crank examples.
- Add reproducible gallery-generation script.
- Add a small initial PNG gallery.
- Keep historical media, GIFs, notebooks, CAD/render assets, synthesis batches,
  and 3D examples out of the first examples release.
