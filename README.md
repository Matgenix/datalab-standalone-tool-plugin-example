<div align="center"><i>datalab-standalone-tool-plugin-example</i></div>

<div align="center">
<a href="https://github.com/Matgenix/datalab-standalone-tool-plugin-example/actions/workflows/ci.yml"><img src="https://github.com/Matgenix/datalab-standalone-tool-plugin-example/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
<a href="https://github.com/Matgenix/datalab-standalone-tool-plugin-example/releases"><img src="https://badgen.net/github/release/Matgenix/datalab-standalone-tool-plugin-example?icon=github&color=blue" alt="Release"></a>
<a href="https://github.com/Matgenix/datalab-standalone-tool-plugin-example"><img src="https://badgen.net/github/license/Matgenix/datalab-standalone-tool-plugin-example?icon=license&color=purple" alt="License"></a>
<a href="https://Matgenix.github.io/datalab-standalone-tool-plugin-example/"><img src="https://github.com/Matgenix/datalab-standalone-tool-plugin-example/actions/workflows/docs.yml/badge.svg" alt="Documentation"></a>
</div>

# Hello standalone

Hello standalone demonstrates the datalab browser handoff. It greets the
signed-in user and shows any item refcodes passed by **Open selected**.
The [user guide](https://matgenix.github.io/datalab-standalone-tool-plugin-example/)
shows both ways to open the tool.

The project was generated with the
[datalab tool plugin template](https://github.com/Matgenix/datalab-tool-plugin-template).
It has a tool provider installed in the datalab API and a standalone Flask
service on its own origin. The service uses a tool access token for one
datalab API request and discards it after rendering the result.

## Documentation

- **Deployment administrators:** follow [INSTALL.md](INSTALL.md) for the exact
  package and installation steps.
- **Developers:** use [INSTALL.md](INSTALL.md#development-setup) for local setup
  and the [standalone tool tutorial](https://docs.datalab-org.io/en/latest/plugin-development/standalone-tool-plugin/)
  for browser authorization and service exchange.

Deployment administrators must review this plugin's source, dependencies,
built assets, maintainers, and release provenance before installation or
upgrade.

Releases are created from semantic version tags on
[GitHub](https://github.com/Matgenix/datalab-standalone-tool-plugin-example/releases).
