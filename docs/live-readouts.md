# Live endpoint rotations

The existing three-block experiment now draws two coloured numeric readouts:
upper minus corner, and right minus corner, in signed turns. Dragging the
corner changes both; dragging an outer block changes its attached diagnostic.
One positive full turn of the corner gives −1 and −1. Unwrapped history is
retained, so two turns do not collapse to zero because the final cube
orientation repeats.

These are commanded relative rotations about the shared block axis. They do
not measure rotation about the ribbon tangent. No geometric twist, writhe,
linking number or genus is inferred from these open bands.

The implementation preserves the compositional ICK geometry source, narrow
C ABI, source-to-assembly ICK frontend, NDK assembly/link boundary, package ID
and registered development signer. The readout consumer explicitly uses
binary32, matching the application's angle ABI. Idriç's existing binary64
host specification is not packaged as an Android executable.

`_/check-live-readouts.grease` requires the qualified ICK compiler and already
provisioned EGL/GLES headers. It executes signed fixtures, common-rotation
invariance, retained turns, invalid input and formatting checks, then draws
the actual application renderer in a real host EGL context. The pixel test
checks the sign and first digit on both ribbons for positive and negative
full turns driven through corner capture. It reverses each drag outside the
original hit region and verifies the readout returns to its initial pixels.
It also checks unchanged diagnostics under a common turn, rejected invalid
scene replacement, renderer recreation, and resize.
The existing 343-state geometry/reference comparison remains enabled.

The hosted checks build the source-pinned native D Grease fixture runtime
through the shared ai-ci action. Its scope is running Seifert's host readout,
dependency provisioning, and palette checks. The action reports its observed
source, compiler, runtime and loader identities. The host suite uses pinned
ICK to compile the C fixtures and draws through the host GLES implementation.

Version code 3 / version name 0.3 preserves the package update identity.
Signed ARMv7/AArch64 packaging and physical installation/gesture/lifecycle
acceptance are separate boundaries; no phone result is inferred from the
host image or pixel checks.
