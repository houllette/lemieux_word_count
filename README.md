# Lemieux Word Count

A two-module [Lemieux](https://github.com/houllette/lemieux) extension. It
adds a deterministic `word_count` tool and one configurable prompt note.
The tool counts whitespace-separated words locally. It opens no files
and makes no requests.

## Try it in lmx

Clone this repository and use the versions in `.tool-versions`.
The following builds a real Hex archive locally. No publication is needed.

```sh
mix deps.get --check-locked
mix test
MIX_ENV=prod mix bundle
MIX_ENV=prod mix hex.build
lmx extension add lemieux_word_count@0.1.0 --archive lemieux_word_count-0.1.0.tar
lmx extension doctor
lmx explain --no-project-mcp --no-delegate
```

Use a package-aware lmx for the last three commands. Review the source
before accepting the prompt. With lmx 1.4.0, use
`mix lmx.extension.build --name word_count` followed by
`lmx explain --extension word_count --no-project-mcp --no-delegate`.

For the packaged version, set a note in `~/.lmx/config.json` alongside
the selection the installer wrote.

```json
{
  "extension_options": {
    "lemieux_word_count": {"note": "Count the words in a draft before handing it off."}
  }
}
```

Use `lmx extension remove lemieux_word_count` to stop selecting it.
Once this version is published on Hex, the same add command works
without `--archive`.

## Embed it

Add `{:lemieux_word_count, github: "houllette/lemieux_word_count", branch: "main"}`
to a Mix project with Lemieux 1.4 or later. Commit the resolved lockfile.

```elixir
{:ok, harness} = Lemieux.Harness.assemble(Lemieux.Harness.new(), [
  {LemieuxWordCount, note: "Use word_count to check the length."}
])
```

[The implementation](lib/lemieux_word_count.ex) handles keyword options and
the lmx loader's JSON map. The scripted test runs a real agent turn offline.

## Prepare a release

The production build above stages a portable bundle under `lmx/otp-29`.
Build other supported OTP variants in clean environments and include the
matching subdirectories in a single archive. Review `mix hex.build --unpack`
and the checksum. Publish from a trusted machine with `MIX_ENV=prod mix hex.publish package`
only after checking the package name, version, license and contents. CI never
publishes. When adding dependencies, use the package-aware builder and
remove the 1.4 compatibility path in `mix.exs`.
