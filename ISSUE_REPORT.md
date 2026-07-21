# Tracker-ready bug report

Submitted to Blender's official tracker as
[`blender/blender#161728`](https://projects.blender.org/blender/blender/issues/161728).

The driver/compiler finding is also published in the Intel Graphics Community:
[`Intel HD 4000 driver 10.18.10.5161 GLSL symbol miscompile crashes Blender 3.6.23`](https://community.intel.com/t5/Graphics/Intel-HD-4000-driver-10-18-10-5161-GLSL-symbol-miscompile/m-p/1754452).

## Title

Blender 3.6.23 crashes on Intel HD 4000 after motion-path GLSL compile failure

## Blender version

Blender 3.6.23, Windows x64, build commit `e467db79ca8c`.

## System

- Windows 10 x64
- Intel HD Graphics 4000
- Intel driver `10.18.10.5161`

## Description

Blender reaches the 3D viewport, fails to compile the motion-path point shader, and then crashes with `EXCEPTION_ACCESS_VIOLATION` while accessing the missing shader interface.

The failing generated GLSL expression is:

```glsl
(flag & MOTIONPATH_VERT_KEY) != 0u
```

The legacy Intel Windows GLSL compiler appears to interpret `MOTIONPATH_VERT_KEY` as a Boolean in this expression. The shader compilation fails, after which Blender accesses the unavailable built-in shader block/interface and crashes.

Blender's `--debug-gpu-force-workarounds` mode does not prevent the same failure.

## Reproduction observations

1. Start Blender 3.6.23 on the affected Intel HD 4000 system.
2. Continue past the unsupported/limited-GPU warning.
3. Enter or expose the normal 3D viewport.
4. The motion-path shader compilation fails.
5. Blender subsequently terminates with `EXCEPTION_ACCESS_VIOLATION`.

The issue is not caused by the tested add-on or by ordinary scalar preference differences.

## Compatibility experiment

For diagnosis only, a separate executable copy was made in which the embedded expression was changed to the equivalent literal form:

```glsl
(flag & 2u) != 0u
```

The original executable remained untouched.

With that one-expression compatibility change, the same Blender 3.6.23 build:

- remained responsive for more than seven minutes;
- loaded the actual user configuration and enabled add-on;
- returned the default scene through the local bridge;
- generated a genuine 1128 × 574 viewport capture;
- emitted no shader errors;
- generated no crash report.

## Expected result

Blender should either compile the motion-path shader successfully on this driver or fail gracefully without dereferencing an unavailable shader interface.

## Actual result

Shader compilation fails and Blender crashes.

## Suggested areas to inspect

- Generation of the motion-path point shader condition using `MOTIONPATH_VERT_KEY`.
- Whether using the numeric constant or an explicitly typed unsigned constant avoids the legacy compiler bug.
- Error handling after built-in shader compilation fails, especially before `GPU_shader_get_builtin_block` accesses the shader interface.
- A targeted legacy Intel workaround, if support for this Blender branch is still applicable.

## Hashes used during validation

Original:

```text
FC104BCAE000C8EDAD75BBC7B55EE6137929F6FD1BE4501EF3E28C6E3BC8986C
```

Compatibility copy:

```text
0453446AC78AF10EBAE11161443473E5C9CE07F7C10D416C2685587AAFC2A7C9
```
