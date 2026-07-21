# Blender 3.6.23 Intel HD 4000 crash investigation

This repository documents a reproducible Blender 3.6.23 crash on Intel HD Graphics 4000 under Windows 10.

## Official Blender issue

The investigation has been submitted to Blender's official tracker as
[`blender/blender#161728`](https://projects.blender.org/blender/blender/issues/161728).

## Intel graphics community record

The legacy Windows driver/compiler behavior is also documented in the Intel
Graphics Community:
[`Intel HD 4000 driver 10.18.10.5161 GLSL symbol miscompile crashes Blender 3.6.23`](https://community.intel.com/t5/Graphics/Intel-HD-4000-driver-10-18-10-5161-GLSL-symbol-miscompile/m-p/1754452).

## Environment

- Blender 3.6.23 Windows x64
- Blender commit: `e467db79ca8c`
- GPU: Intel HD Graphics 4000
- Intel graphics driver: `10.18.10.5161`

## Failure

Blender reaches the 3D viewport, fails to compile a motion-path point shader, and subsequently crashes with `EXCEPTION_ACCESS_VIOLATION` while accessing the unavailable shader interface.

The problematic generated GLSL expression was:

```glsl
(flag & MOTIONPATH_VERT_KEY) != 0u
```

On this legacy Intel Windows GLSL compiler, `MOTIONPATH_VERT_KEY` was incorrectly treated as a Boolean in this expression.

Blender's built-in `--debug-gpu-force-workarounds` option did not resolve the failure.

## Confirmed compatibility experiment

A separate copy of the Blender executable was tested with the embedded expression changed to the equivalent literal form:

```glsl
(flag & 2u) != 0u
```

The original Blender executable was preserved unchanged.

### Validation

The compatibility copy:

- remained responsive for more than seven minutes;
- loaded the real user configuration;
- loaded the enabled add-on;
- returned the default scene through the local bridge;
- generated a real 1128 × 574 viewport capture;
- produced no shader error;
- produced no crash report.

## Executable hashes

Original Blender executable:

```text
FC104BCAE000C8EDAD75BBC7B55EE6137929F6FD1BE4501EF3E28C6E3BC8986C
```

Validated compatibility copy:

```text
0453446AC78AF10EBAE11161443473E5C9CE07F7C10D416C2685587AAFC2A7C9
```

## Important

This repository does **not** redistribute Blender binaries. It records the investigation, reproduction details, and verified result so Blender developers can assess whether the symbolic macro expression should be avoided or guarded on affected legacy Intel drivers.

See [`ISSUE_REPORT.md`](ISSUE_REPORT.md) for a tracker-ready report.
