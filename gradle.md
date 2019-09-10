This documentation is about core concepts about **Gradle**.

## main commands:

`gradle tasks`

Ask gradle what tasks are available.

`gradle build`

This task compiles, tests, and assembles the code into a JAR file. After a build usually you’ll find several directories, including these three notable folders:

- classes. The project’s compiled .class files.
- reports. Reports produced by the build (such as test reports).
- libs. Assembled project libraries (usually JAR and/or WAR files).

 `gradle bootRun`

Run a Spring Boot Java application.
