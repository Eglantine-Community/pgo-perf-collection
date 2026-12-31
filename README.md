# Eglantine PGO profiles

This collection stores LLVM instrumentation profiles for profile-guided optimization (PGO) of Eglantine. Each game has its own folder, using the same program IDs and scene names as the [benchmark save bank](https://github.com/Eglantine-Community/docs/tree/master/benchmark-saves).

## Find a profile

1. Open [profiles](profiles/) and choose the game's 16-character uppercase hexadecimal program ID.
2. Under `scenes/`, select the location or route used for training.
3. Choose the Clang version and Eglantine source revision closest to your build. An optional suffix distinguishes recordings from different configurations, such as `radv`.

For example, [Ocarina of Time in Hyrule Field](profiles/0400486024DEC000/scenes/hyrule-field/) contains files such as

```text
profiles/
  0400486024DEC000/
    scenes/
      hyrule-field/
        clang-23.1.8-0c7e09895a.profdata
```

The revision in the filename identifies the emulator source used to record the profile. It is independent of the game version and the collection commit. Profiles can cover a subset of the emulator. Check compiler diagnostics for missing or mismatched functions before relying on a recording.

## Contribute

Use `profiles/<PROGRAM_ID>/scenes/<scene>/clang-<version>-<source-sha>[-<variant>].profdata`. Use lowercase, hyphen-separated scene names and at least ten characters of the source commit. Add a distinct variant when needed to preserve existing recordings.

For one recording that covers several scenes in the same game, put it in `scenes/mixed/` and name the scenes in the variant. For example, use `clang-23.1.8-540bfd38c4-hyrule-field-kakariko-village-radv.profdata`. Keep each recording in one place.

Merge only compatible training runs. Use matching LLVM tools and check the finished file before uploading.

```sh
llvm-profdata merge -o profile.profdata training-*.profraw
llvm-profdata show profile.profdata
```

Inspect the profile for private paths and identifiers. Prefer repository-relative source names. If you normalize paths after training, verify that function hashes and counters are preserved.

Only add validated `.profdata` files under `profiles/`. Keep benchmark results, charts, logs, raw profiles, binaries, caches, saves and game files out of this repository.
