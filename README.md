This repository holds the shared Renovate presets for freeCodeCamp repositories.

- `default.json`: the preset that a repository extends. It extends `main.json`.
- `main.json`: the base settings.
- `automerge.json`: an opt-in preset for auto-merge.
- `schedule-weekend.json`: an opt-in preset that runs updates on weekends.
- `renovate.json`: the Renovate config of this repository.

When we onboard a new repository with `renovate` it will use the default config
(`default.json`) that essentially ships some sane defaults from `main.json`.

By default, once the repo has been onboarded, the renovate config looks like
this:

```js
{
  "extends": ["github>freecodecamp/renovate-config"]
}
```

If you would like to override the defaults, then use something like the below:

1. To use weekend runs, add `github>freecodecamp/renovate-config:schedule-weekend` to `extends`:

   ```js
   {
    "extends": [
      "github>freecodecamp/renovate-config:schedule-weekend",
      ...
      ],
    ...
   }
   ```

2. OR start from scratch:

   ```js
   {
   "extends": [
     "config:recommended",
     ...
     ],
   ...
   }
   ```
