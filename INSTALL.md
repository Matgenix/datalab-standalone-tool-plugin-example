# Installation

This plugin runs trusted code in the datalab API process. Review the
selected release, dependencies, and built assets before installing it.

## Install in datalab

Add the plugin to the datalab checkout's root `plugins.toml`, preserving any
existing dependencies and source entries:

```toml
dependencies = ["datalab-hello-standalone-tool"]

[tool.uv.sources]
datalab-hello-standalone-tool = { git = "https://github.com/Matgenix/datalab-standalone-tool-plugin-example.git", rev = "<reviewed-tag-or-commit>" }
```

Install the configured plugins:

```shell
cd pydatalab
uv run invoke dev.install
```

### Configure the tool provider and standalone service

The provider runs in the datalab API. Start the standalone service separately.
Use `.env.example` as a reference for the settings below.

| Environment variable | datalab API | Standalone service |
|---|---|---|
| `DATALAB_HELLO_STANDALONE_PUBLIC_URL` | Tool public URL (origin only) | Same tool public URL |
| `DATALAB_HELLO_STANDALONE_CLIENT_SECRET` | Client secret | Same client secret |
| `DATALAB_HELLO_STANDALONE_DATALAB_BROWSER_API_URL` | — | Browser-facing datalab API URL |
| `DATALAB_HELLO_STANDALONE_DATALAB_API_URL` | — | Internal datalab API URL |
| `DATALAB_HELLO_STANDALONE_COOKIE_SECRET` | — | Required, distinct from the client secret |

Set both datalab API URLs before `/v0.1`, including any prefix such as `/api`.
They can be the same URL if reachable by both the browser and the service.
Generate two distinct high-entropy secrets of at least 32 characters. Keep them
outside the build context and source control. Rotate the shared client secret in
both processes together.

For a native datalab API, export the tool public URL and client secret before
starting it. For example, from `pydatalab/` in a local development setup:

```shell
set -a
. /path/to/tool-provider.env
set +a
uv run invoke dev.serve
```

For Docker, add the same two settings to an env file and reference it in your
Compose override:

```yaml
services:
  api:
    env_file:
      - /path/to/tool-provider.env
```

Use the override when you rebuild and recreate the API and webapp. After the
API starts, confirm that **Hello standalone** appears under **Tools**. If it is
missing, check the API startup logs for a provider configuration error.

The generic datalab
[plugin operations guide](https://docs.datalab-org.io/en/latest/plugins/#installing-and-maintaining-plugins)
is the source for Docker behavior, upgrades, rollback, removal, and tool ordering
or disabling.


## Run the standalone service

Put all five settings in the service's environment. To run it natively:

```shell
set -a
. /path/to/tool.env
set +a
uv sync --locked --extra service
uv run gunicorn --bind 127.0.0.1:8000 'datalab_hello_standalone_tool.service:create_app()'
```

Or run it in a container:

```shell
docker build -t datalab-standalone-tool-plugin-example:<reviewed-version> .
docker run --rm --env-file /path/to/tool.env -p 127.0.0.1:8000:8000 datalab-standalone-tool-plugin-example:<reviewed-version>
```

Do not replace the Dockerfile's specific `COPY` commands with `COPY .`. Doing so
could add local files, including secrets, to the image even if they are deleted
later.

Check `/healthz` on the service, then sign in to datalab as a normal user and
launch **Hello standalone**. Also check that **Open selected** appears for a
valid selection in the configured item tables.

For production, follow the datalab
[standalone service deployment guide](https://docs.datalab-org.io/en/latest/deployment/#plugin-provided-standalone-services)
for proxy, TLS, and logging requirements. This reference service requires HTTPS
outside loopback.

## Development setup

Install [uv](https://docs.astral.sh/uv/), then clone and check the project:

```shell
git clone https://github.com/Matgenix/datalab-standalone-tool-plugin-example.git
cd datalab-standalone-tool-plugin-example
uv sync --locked --all-extras --dev
uv run pytest
uv run pre-commit run --all-files
```

For local service testing, export loopback URLs and distinct secrets, then run
`uv run flask --app 'datalab_hello_standalone_tool.service:create_app()' run --port 8000`.
Start the datalab API separately to load the tool provider.

For integration testing, replace the Git source above with an editable path to
this checkout. Rerun `uv run invoke dev.install`, restart the datalab API,
and exercise the tool as a normal user.
