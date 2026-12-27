# Accelerated Rendering Backport

An unofficial client-side port of [Argon4W’s Accelerated Rendering](https://github.com/Argon4W/AcceleratedRendering) to **Minecraft 1.19.2 / Forge 43.4.0**.

[Download on CurseForge](https://www.curseforge.com/minecraft/mc-mods/accelerated-rendering-backport) · [Build configuration](build.gradle) · [MIT declaration](gradle.properties)

## Rendering path

The renderer caches model vertices and dispatches compute shaders for transformations. Follow [ComputeProgram](src/main/java/com/github/argon4w/acceleratedrendering/core/backends/programs/ComputeProgram.java) for GPU work and [MappedBufferPool](src/main/java/com/github/argon4w/acceleratedrendering/core/buffers/accelerated/pools/MappedBufferPool.java) for reusable buffers. The [IrisCullingProgramDispatcher](src/main/java/com/github/argon4w/acceleratedrendering/compat/iris/programs/culling/IrisCullingProgramDispatcher.java) is a useful entry point when shader and vanilla rendering disagree.

My work here is the Forge 1.19.2 backport and compatibility integration. The [2026-09-01 · 3d7b018](https://github.com/villager-dusk/Unoffical-AcceleratedRendering-Backport/commit/3d7b0186b04425ec1b29df2cc08179d18565e3ae) source import contains upstream code and port changes together. It cannot establish authorship of each optimization or a measured speedup.

## Run or build

1. Verify **OpenGL 4.6** support in the graphics driver. Put the matching CurseForge file in the client profile’s `mods/` folder. Leave it off dedicated servers.
2. Set `JAVA_HOME` to a local JDK 17. The Gradle 7.5 wrapper and CI use Java 17. If you use an IDE, select the same JDK for Gradle. From the repository root, use the commands for your shell and check the JVM line before building.

~~~powershell
.\gradlew.bat --version
.\gradlew.bat build
~~~

~~~sh
bash gradlew --version
bash gradlew build
~~~

3. Allow access to the Gradle distribution and configured Maven repositories. Look in `build/libs/` after success. These commands have not been validated on a clean machine.

## Reproduce a rendering issue

[Open an issue](https://github.com/villager-dusk/Unoffical-AcceleratedRendering-Backport/issues) with OS, GPU, driver, Java, Forge, Rubidium/Oculus versions and shader pack. Compare the same save, camera, entity count and resolution with acceleration on and off after warm-up. Include frame times and matching screenshots. Separate visual regressions from timing changes.

The build metadata and CurseForge declare MIT. This tree lacks a standalone license file. Preserve upstream attribution and discuss compatibility patches here first.

## 中文说明

Accelerated Rendering 1.19.2 Backport 是基于 Argon4W 原版 Accelerated Rendering 制作的非官方 Forge 1.19.2 移植与性能优化版本。
