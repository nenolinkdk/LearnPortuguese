# Learn Portuguese 2 Requirements

## Purpose

Learn Portuguese 2 is the next level of the Android app Learn Portuguese. It should build on Learn Portuguese 1 and reuse the same structure, navigation, and pronunciation behavior wherever possible.

The main themes are:

- Conjugation and use of `ser` and `estar`
- Conjugation and use of `ter`
- More everyday dialogs
- Numbers from 20 to 100
- Shopping, supermarket, cafe, restaurant, and transport situations
- Expanded Portuguese vocabulary with Danish translations

Working title: **Learn Portuguese 2**

Possible later brand name: **Nenoling Portuguese 2**

## Audience

The app is for Danish-speaking beginners who already know the basics from level 1. The user should be able to practice short Portuguese phrases, read Danish translations, and hear Portuguese pronunciation through Android TextToSpeech.

## Reuse From Learn Portuguese 1

Reuse as much existing app code as possible:

- Screen structure
- Lesson and dialog navigation
- Previous/Next logic
- Pronunciation/TextToSpeech button
- JSON loading, if present
- Progress or points, if present
- Layout and basic visual design

Primary expected changes:

- App name and visible title
- JSON content
- Level and lesson names
- Icon or splash assets, if wanted later
- Any visible level 2 indicator

## Content Structure

Content should live in JSON so the app can be expanded without changing program logic.

Target structure:

- 10 lessons
- Up to 20 dialogs per lesson
- One or more short Portuguese phrases per dialog
- Danish translation for each phrase
- Optional grammar note for each phrase
- Optional vocabulary for each dialog or lesson

## Lesson Plan

| Lesson | Title | Themes |
| --- | --- | --- |
| 1 | Repetition og korte samtaler | Greetings, how are you, name, country, and language |
| 2 | At være: ser | Nationality, work, identity, and family |
| 3 | At være: estar | Mood, place, temporary situations, cafe, home, and town |
| 4 | At have: ter | Things you have, time, money, questions, and answers |
| 5 | Tal 20-100 | Prices, age, phone numbers, and clock time |
| 6 | I butik | I would like, what does it cost, do you have, payment |
| 7 | Supermarked | Food items, quantities, bag, receipt, card, and cash |
| 8 | Cafe og restaurant | Ordering, bill, water, coffee, food, and polite phrases |
| 9 | Hverdag og transport | Bus, train, taxi, directions, times, and appointments |
| 10 | Mini-dialoger og repetition | Mixed situations using `ser`, `estar`, and `ter` |

## Grammar Themes

### `ser`

`ser` is used for more permanent identity, characteristics, nationality, and roles.

Examples:

- `Eu sou dinamarquês.` - Jeg er dansker.
- `Ela é professora.` - Hun er lærer.
- `Nós somos amigos.` - Vi er venner.

### `estar`

`estar` is used for temporary state, location, and situation.

Examples:

- `Eu estou bem.` - Jeg har det godt.
- `Ele está em casa.` - Han er hjemme.
- `Estamos no cafe.` - Vi er på cafeen.

### `ter`

`ter` is used to express having something.

Forms to train:

- `eu tenho`
- `tu tens`
- `ele/ela tem`
- `nós temos`
- `vocês têm`
- `eles/elas têm`

Examples:

- `Eu tenho um cafe.` - Jeg har en kaffe.
- `Ela tem uma pergunta.` - Hun har et spørgsmål.
- `Nós temos tempo.` - Vi har tid.
- `Você tem dinheiro?` - Har du penge?

## JSON Contract

The JSON content should support at least this structure:

```json
{
  "level": 2,
  "title": "Learn Portuguese 2",
  "lessons": [
    {
      "id": "lesson_01",
      "title": "Repetition og korte samtaler",
      "dialogs": [
        {
          "id": "dialog_01",
          "title": "How are you?",
          "phrases": [
            {
              "pt": "Eu estou bem.",
              "da": "Jeg har det godt.",
              "note": "estar bruges om en midlertidig tilstand"
            },
            {
              "pt": "Eu sou dinamarquês.",
              "da": "Jeg er dansker.",
              "note": "ser bruges om identitet"
            }
          ],
          "vocabulary": [
            {
              "pt": "bem",
              "da": "godt"
            },
            {
              "pt": "dinamarquês",
              "da": "dansker"
            }
          ]
        }
      ]
    }
  ]
}
```

## Functional Requirements

| ID | Requirement | Acceptance Criteria |
| --- | --- | --- |
| F-01 | The app shall show lessons or lesson progression. | The user can reach all 10 lessons. |
| F-02 | The app shall show dialogs for the selected lesson. | The user can see the dialog title and phrases. |
| F-03 | The app shall show Portuguese text. | The Portuguese phrase is visible on screen. |
| F-04 | The app shall show Danish translation. | The translation is shown with or below the Portuguese phrase. |
| F-05 | The app shall play Portuguese pronunciation using TTS. | The user can press a pronunciation button and hear the current Portuguese phrase. |
| F-06 | TTS shall only initialize when the user presses the pronunciation button. | The app does not start TTS during app startup. |
| F-07 | The app shall support Previous/Next navigation between phrases. | The user can move backward and forward within a dialog. |
| F-08 | The app shall support navigation between dialogs. | After a dialog is complete, the user can continue to the next dialog. |
| F-09 | The app shall show vocabulary. | Dialog or lesson vocabulary is visible in the UI. |
| F-10 | The app shall handle dialogs with one phrase. | Single-phrase dialogs do not break navigation. |
| F-11 | The app shall handle dialogs with multiple phrases. | The user can navigate through all phrases in the dialog. |
| F-12 | The app shall load content from JSON. | New lessons can be added in JSON without changing app logic. |

## Non-Functional Requirements

| ID | Requirement | Acceptance Criteria |
| --- | --- | --- |
| NF-01 | The app shall be simple to use. | A new user can start the first lesson without extra explanation. |
| NF-02 | The app shall start quickly. | The app does not load heavy external services at startup. |
| NF-03 | The app shall work offline. | The lesson content is locally available in the app. |
| NF-04 | TTS may depend on Android system voice data. | The app does not crash if Portuguese voice data is unavailable. |
| NF-05 | The app shall be easy to expand. | More JSON files or levels can be added later. |
| NF-06 | The app shall be suitable for a later Play Store version. | The app uses stable Android patterns and avoids unnecessary permissions. |

## Data Rules

- Portuguese text belongs in `pt`.
- Danish translation belongs in `da`.
- Grammar notes belong in `note`.
- Vocabulary belongs in `vocabulary`.
- All `id` fields should be stable and unique within the level.
- Dialogs should be short enough for mobile display.
- Phrases should be suitable for TTS and avoid unnecessary abbreviations.

## Suggested Android Implementation

Add a level 2 JSON file, for example:

```text
app/src/main/assets/learn_portuguese_2.json
```

If Learn Portuguese 1 already has a JSON loader, reuse that loader. If the current app has hardcoded content, move content into JSON as part of the level 2 work.

TTS should prefer Portuguese from Portugal:

```text
pt-PT
```

The app should handle fallback if the device only has other Portuguese TTS data installed.

## Release Test Requirements

Before release, verify:

- The app starts without errors.
- All 10 lessons can be opened.
- The first and last dialog in each lesson can be shown.
- Previous/Next works at the first, middle, and last phrase.
- Single-phrase dialogs work.
- Multi-phrase dialogs work.
- The TTS button plays the current Portuguese phrase.
- The app does not crash if Portuguese TTS is unavailable.
- JSON with missing `note` is handled without crash.
- JSON with empty `vocabulary` is handled without crash.

## First Development Task

Recommended first implementation task:

1. Reuse the Learn Portuguese 1 project.
2. Create `learn_portuguese_2.json`.
3. Update the visible app title to `Learn Portuguese 2`.
4. Adapt the existing loader for level 2, if necessary.
5. Verify navigation, TTS, and display with 2-3 dialogs.
6. Expand JSON content to all 10 lessons.
