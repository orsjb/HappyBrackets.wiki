# Structure

The git repo contains two IntelliJ projects. HappyBrackets is the core project, managed by Gradle. The IntelliJ Plugin project simply adds the functionality of an IntelliJ plugin. HappyBrackets has a number of jar dependencies managed through Gradle, including the Beads project (github.com/orsjb/beads) which is in active development along with this project. The IntelliJ plugin project depends directly on the HappyBrackets project, via an IntelliJ config.

General working process:
Gradle manages all dependencies and all build tasks
Gradle builds a single Jar file called HB.jar which includes ALL Java including dependent libraries
We should all have commit privileges for Beads, HappyBrackets and IntelliJ Plugin. These three projects have dependencies Beads>HappyBrackets>IntelliJ Plugin. I think there may be minor tweaks to Beads just to get HB working properly, so we should all be able to made mods when needed.