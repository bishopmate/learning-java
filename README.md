# learning-java

Java practice programs covering basics, OOP, multithreading, and inversion of control.

## Setup

- **Dev container (recommended):** open in VS Code and run **Dev Containers: Reopen in Container**, or `devcontainer up --workspace-folder .`
- **Locally:** install JDK 21+ and ensure `javac`/`java` are on your PATH.

## Running a program

From the repo root, compile and run any file with a `main` method:

```bash
# Files without a package declaration
javac readingInput/Main.java
java -cp readingInput Main

# Files with a package declaration — compile from the source root
javac oops/inheritance/Main.java
java -cp . inheritance.Main
```

Compiled `.class` files are gitignored; delete them anytime with `find . -name "*.class" -delete`.
