# The requirements of Shall

This is the specification of [Shall](https://github.com/hgn/shall), an open standard for
requirements in a world where AI does the building. It is written with Shall itself: with the help
of `shall`, you can build a `shall`.

There is no long document behind it. The standard consists of more than 500 single requirements.
Each one says one thing that has to hold, has a permanent ID, and records who changed it, when and
why. If a program, a test or a text says something else, this repository is right.

New to Shall? Then read its [README](https://github.com/hgn/shall) first.

## Read it

Install `shall`, for example [shall-go](https://github.com/hgn/shall-go), and get a copy:

```
$ shall clone https://github.com/hgn/shall-requirements.git
$ cd shall-requirements
```

| Command | What you see |
|---|---|
| `shall list --labels hlr` | The goals. Start here, there are only about 20 |
| `shall list --group links` | Everything about one topic, `shall group` lists the topics |
| `shall show <id> --log` | One requirement with its reason and history |
| `shall graph > graph.html` | A map of all requirements and how they build on each other |

Every goal is made more concrete by other requirements, down to single options, file formats and
JSON Schemas. So you can always go from a detail back to the reason for it.

## Build your own shall

Any language is fine, and you do not have to ask anybody. This is what worked for us with an AI
agent:

1. Start with an empty repository and add this one and the [test
   cases](https://github.com/hgn/shall-tests) as Git submodules. That fixes the state you build.
2. Let the agent run `shall prime` in the requirements, and tell it that nothing else counts. It
   must not look at another implementation, or it copies the mistakes as well.
3. In code and tests, the agent refers to the requirements by ID and version.
4. If something is missing or unclear, it writes down a question instead of guessing.
5. When the test cases pass, move to a newer state. `shall outdated` names the places in the code
   that need another look.

[shall-go](https://github.com/hgn/shall-go) was built this way. If you build another one, please
tell us, we would like to link it.

## Something is missing or wrong?

Please [open an issue](https://github.com/hgn/shall-requirements/issues) with the ID of the
requirement. This helps even if you are not sure. If two people understand the same requirement in
different ways, the requirement is at fault.

The requirements are only changed with `shall`, never by editing the files or by merging a pull
request on GitHub. Otherwise the history of the requirements would not be complete.

## Status

There is no stable version yet, and requirements still change. Record the commit you build on.

## License

Public domain ([CC0 1.0](LICENSE)). Do whatever you want with it, nobody has to be named.
