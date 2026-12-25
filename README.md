# Kusen skills

[Claude Code](https://code.claude.com) skills used to build [Kusen](https://github.com/muhammadnizami/kusen). They are packaged as a plugin, so every session works the same way.

| Skill | Use it to |
|---|---|
| `write-fsd` | Write or change a chapter of the functional specification |
| `run-audit` | Have a separate session compare specification, code and tests with each other |
| `run-qa` | Have another separate session test an item before it is merged |
| `publish-evidence` | Turn a test run into a report people can read, and publish it |

Install in Claude Code:

```
/plugin marketplace add muhammadnizami/kusen-skills
/plugin install kusen@kusen
```

A skill is added only after the job has been done by hand, so each one describes something that worked. The skills refer to Kusen's own repositories, but the approach should carry over to other projects.

Licensed under [MIT](LICENSE).
