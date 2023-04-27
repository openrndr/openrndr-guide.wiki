These are the plans for improving the guide

# New table of contents
 - What is OPENRNDR?
   - Set up your first program
 - Kotlin language and tools
   - Kotlin language intro
   - Gradle
 - Program basics
 - Drawing
   - Circles, rectangles, lines
   - Images
   - Text
   - Shapes, contours
   - Performance considerations
   - Shade style
   - Clipping
   - ColorBuffers, Cubemaps, Array textures, Volume textures
   - Render targets
   - Async image loading
   - Concurrency and multi threading
 - Interaction
   - Events
   - Mouse and Keyboard
   - Clipboard
   - File Drops

   

# Gradle

- What is it? 
- What does it do?
- Why is it needed? 
- Are there alternatives?
- When using OPENRNDR, how much do I need to know about Gradle?
- What's the difference between compiling and building?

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