# The Movie DB

## TMDB API key

This app calls The Movie Database. Keep a real API key out of git.

Set the key in either place:

1. `local.properties` in the project root (gitignored):

```
TMDB_API_KEY=your_key_here
```

2. The `TMDB_API_KEY` environment variable.

If both are set, `local.properties` is used. If neither is set, the build uses an empty string so the project still configures.
