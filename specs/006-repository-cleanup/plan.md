# Plan – Repository Cleanup

1. Rank files in the tracked tree by size and check references to candidate removals.
2. Remove the generated JAR and log dumps. Drop the Maven plugin execution that moves the JAR out of `target/`. Add ignore rules for the legacy root artifacts and local logs.
3. Update the README with the Maven output path and an explicit Elastic Beanstalk bundle command. Keep the existing `Procfile` command valid inside the bundle.
4. Run the full Maven package lifecycle, verify the ignore rules, and start the app from an extracted deployment bundle against a temporary local database.
5. Publish the cleanup on its feature branch.
