# Linux runtime compatibility

The Azure DevOps build agents are Linux containers, and the service ships in a Linux Docker image.

- The Linux build and tests are the source of truth. A green Windows build proves nothing until Linux is green too.
- Production code, unit tests and service tests must behave the same on both.
- Develop and test on Windows if you like. You don't need a Linux build before pushing.
- Everything below passes silently on Windows and fails on the agent.

## Source file encoding

Save every `.cs` file as UTF-8, with a BOM when the team mixes Windows and Linux. `.editorconfig` enforces it for new files:

```ini
[*.cs]
charset = utf-8-bom
```

- Any other codepage breaks non-ASCII literals such as `€`, `–`, `×`, Greek or accented letters.
  - Saved as Windows-1252, they decode to `�` (U+FFFD) on Linux. The build fails, or an assertion compares the wrong value.
- In tests, compare with a shared constant or the production formatter's output, not a hand-typed literal.
- Where a literal is clearer, use a Unicode escape: `"\u20AC"` for `€`.

## Case-sensitive paths

- Match case exactly in file names, folder names, namespaces, embedded resource paths and `Include=` globs.
  - `TestData/Foo.png` is not `testdata/foo.png`.
- Name the root NuGet config `nuget.config`, all lowercase.
  - Linux silently ignores other spellings, such as `Nuget.config`. Restore then can't find private feeds.

## File paths

- Build paths with `Path.Combine` or `Path.DirectorySeparatorChar`, never a literal `\`.
- Copy test files with `CopyToOutputDirectory`, and load them from `AppContext.BaseDirectory`. Never use an absolute path.

## File system behaviour

- **Listing order** is not guaranteed and differs between platforms. Sort `Directory.GetFiles` results with
  `StringComparer.Ordinal` before comparing them.
- **Creation time** can't be set on its own on Linux: `File.SetCreationTimeUtc` changes the last write time too. Use
  `File.SetLastWriteTimeUtc`, and never assert on the creation time.
- **Open files** can be deleted on Linux but not on Windows. Dispose every stream before deleting, so cleanup works on
  both.
- **Invalid file name characters** differ: `Path.GetInvalidFileNameChars()` returns only `/` and the null character on
  Linux. Keep an explicit list when file names must be valid on Windows too.

## Line endings

- `Environment.NewLine` is `\n` on Linux and `\r\n` on Windows. Write a fixed line ending in generated files.
- Pin text baselines in `.gitattributes`:

```ini
**/Snapshots/** text=auto eol=lf
```

## Time zones

- Use IANA ids such as `Europe/Athens`, not Windows ids such as `GTB Standard Time`.
- Check that `tzdata` and ICU are in the image. Slim images may ship without them.
- Never rely on `TimeZoneInfo.Local`. It depends on the machine.

## Culture-dependent formatting

- Always pass an explicit `CultureInfo` to `ToString`, `string.Format` and parsing.
- Never rely on `CurrentCulture`. It depends on the machine.
- Pin the culture in tests, so the expected string is the same everywhere:

```csharp
var greek = CultureInfo.GetCultureInfo("el-GR");
Assert.Equal(expected, amount.ToString("C", greek));
```

- Culture data also differs between systems, such as the digit grouping or the space before a currency symbol.
  - When an exact match stays brittle, assert on the parts: the symbol, the decimal separator.

## Graphics, fonts and image snapshots

- `System.Drawing.Common` throws `PlatformNotSupportedException` on Linux. Use `SkiaSharp` or `SixLabors.ImageSharp`.
- Linux containers have no Windows fonts.
  - Bundle the font files in the repo, and copy them to the output of every project that renders, test projects included.
  - Load them by explicit path, never by system font name.
- Record image baselines on Linux. Text is drawn differently on Windows, so a Windows baseline never matches.
- Keep the pixel tolerance tight enough to catch real regressions.
- Compare decoded pixels, not file bytes. An encoder update changes the bytes of an image that looks the same.

For how to write snapshot tests see test-techniques.md.

## Containers in service tests

- Testcontainers needs a Docker daemon. The Linux agents provide one.
- Use Linux images for every container, so the same image runs locally and on the agent.
