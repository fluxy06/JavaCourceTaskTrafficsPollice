# Traffic Police | JavaFX coursework prototype

An earlier Java desktop coursework implementation for working with vehicle and owner records.

## Scope

- JavaFX form controls and FXML-based UI setup.
- JDBC access to PostgreSQL.
- Record input and display logic in `src/Main.java`.

## Development

Open the source in a Java IDE with JavaFX and PostgreSQL JDBC dependencies. Configure a local test database rather than using connection values from the original coursework environment. This snapshot does not include a portable build configuration.

## Database configuration

Before running, supply `DB_URL` (JDBC PostgreSQL URL), `DB_USER` and `DB_PASSWORD` in the Java process environment, e.g. through your IDE run configuration. Do not commit or log database credentials.
