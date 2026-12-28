# Spec 006 – Repository Cleanup

Keep generated artifacts and diagnostic logs out of source control. A checkout contains the source and configuration needed to build, test, and package the application.

## Requirements

- Remove the tracked application JAR and the two Elastic Beanstalk log dumps.
- Keep Maven build output in `target/` and ignore local copies of the old artifacts and log files.
- Document how to run the generated JAR and build an Elastic Beanstalk bundle with the existing `Procfile`.
- Preserve Git history and the current application behavior.

## Acceptance

A clean checkout passes the Maven build and produces a runnable application JAR under `target/`. The Elastic Beanstalk ZIP contains the JAR and `Procfile` at its root. Building the project creates no tracked changes.
