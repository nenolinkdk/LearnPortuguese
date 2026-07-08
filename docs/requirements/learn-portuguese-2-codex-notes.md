# Learn Portuguese 2 Codex Notes

## Scope Guardrails

This documentation pass only adds project docs and README links.

Do not change:

- App logic
- Android source code
- JSON lesson data
- OAuth configuration
- Database schema
- Build settings

## Existing Project Direction

Learn Portuguese is a small native Android app for Danish beginners learning Portuguese. The existing app presents one phrase at a time with:

- Portuguese phrase text
- Danish translation
- Beginner grammar note
- Small glossary
- Previous/Next navigation
- Android TextToSpeech pronunciation button
- Visible AI-use disclosure

Learn Portuguese 2 should preserve this interaction model and extend it with new level 2 content.

## Implementation Notes For Future Codex Work

- Prefer reusing the current Android structure before introducing new frameworks.
- Keep phrase and lesson content data-driven.
- If JSON loading is not yet implemented, add it as a focused feature before adding a large content set.
- Keep TTS lazy: initialize it only after the user presses the pronunciation button.
- Use `pt-PT` as the preferred Portuguese locale, with graceful fallback.
- Keep Danish explanations short and beginner-friendly.
- Do not claim a successful Android build unless Gradle or Android Studio validation has actually run.

## Documentation Status

The level 2 requirements are documented in:

```text
docs/requirements/learn-portuguese-2-requirements.md
```

The test log is documented in:

```text
docs/testing/testlog.md
```
