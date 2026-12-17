# Spring AI Adoptions

A hands-on project for building a pet adoption assistant in Java.

## Current progress

The Spring Initializr project is in [adoptions/](adoptions/). It contains the Spring Boot entry point, a context test, and the dependencies for the tutorial. The assistant and database connection are still to come.

## Getting started

Install JDK 25. In IntelliJ IDEA, open [adoptions/pom.xml](adoptions/pom.xml) as a Maven project.

To check the Java and Maven versions from PowerShell, start at the repository root and run the included Maven Wrapper.

```powershell
cd adoptions
.\mvnw.cmd --version
```

Check that Maven reports Java 25. This command checks the build tools without starting Spring Boot. The application and its context test will need a configured data source.

## What the tutorial covers

- Use Spring AI’s chat client to talk to a model running locally through Ollama.
- Retrieve relevant adoption information from PostgreSQL with pgvector.
- Connect the assistant to external tools through the Model Context Protocol (MCP).
- Coordinate multiple steps in an agent graph.
