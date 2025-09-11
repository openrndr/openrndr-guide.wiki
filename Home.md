These are the plans for improving the guide

# New table of contents
 - What is OPENRNDR?
   - [x] ~Should I use OPENRNDR?~
   - [x] Set up your first program
 - Kotlin language and tools
   - [x] Kotlin language intro
   - [x] [Gradle](https://guide.openrndr.org/kotlinLanguageAndTools/gradle.html)
 - [x] Program basics
 - Drawing
   - [x] Circles, rectangles, lines
   - [x] Images
   - [x] Text
   - [x] Shapes and contours (prev. Complex shapes)
   - Performance considerations
   - Shade style
   - [x] Clipping
   - Video (move from Videos)
   - [x] ColorBuffers
     - Cubemaps, Array textures, Volume textures
     - Integer color buffers
   - [x] Render targets
   - [x] Async image loading
   - [x] Concurrency and multi threading
   - Compute shaders
   - Low-level drawing (move from advanced topics)
 - Interaction
   - [x] Events
   - [x] Mouse and Keyboard
   - [x] Clipboard
   - [x] File Drops
   - ~User interfaces~
 - [x] Extensions
   - [x] Built-in extensions
     - [x] Screenshots
     - [x] ScreenRecorder
   - [x] Writing extensions
 - [x] Debugging
   - Debugging strategies
   - Logging
   - Debugging GPU 
 - [x] ORX
   - List of ORX modules
 - Examples and use cases
   - [x] Live coding
   - Become a hyper productive designer through iterative workflows
   - Interactive poster generator 
   - Visual synthesizer using midi controllers
   - Plotter art (using CompositionDrawer) - Started
   - Video creation
   - Data visualization using CSV
   - Visualize news headlines using HTML scraping
 - Best practices
   - Reusing code
   - Composing programs with multiple components


# Kotlin basics

- var / val
- conditional
  - if()
  - when()
- loops
  - repeat()
  - for()
- collections
  - lists, map, forEach, filter, minBy, maxBy
  - maps
  - sets
- nullability
- classes, data class
- destructuring
- functions, extension functions, lambda, inline, op. overloading

See 
- https://kotlinlang.org/docs/home.html
- https://play.kotlinlang.org/

# orx section

There is some duplication between the orx sections of the guide and the orx readme's. The guide sections can have code blocks that execute and produce screenshots and videos. The readme's don't do that. We can have some kind of script to copy from one source to the other (guide -> orx repo, or orx repo -> guide).

# Missing / incomplete topics

- Compute shaders: mention SSBO: https://github.com/openrndr/openrndr/blob/master/openrndr-demos/src/main/kotlin/DemoSSBO01.kt

# Add new 0.4.5 features

- [Contour adjuster](https://openrndr.discourse.group/t/modifying-contours-with-contouradjuster/645)
- ComputeStyle. Look at [demos](https://github.com/openrndr/orx/pull/354) in orx.
- kotlinx.serialization. See https://openrndr.discourse.group/t/using-kotlinx-serialization-instead-of-gson/725
- 3D mesh generators and 3D section in general is quite incomplete, no screenshots.
- sound playback (minim)
- fft
- orx-axidraw, https://openrndr.discourse.group/t/openrndr-pen-plotting-tricks-axidraw-etc/208/15
- fcurve
- screenshot resolution
- processing shape generator
- gradients
- 3D hobby