Run the commands below from the repository root. Go checks require Go 1.27.1
or newer; container builds require a running Docker daemon.

## Publish the image

[The GitHub Actions workflow](https://github.com/mhmdxsadk/snatcher/blob/main/.github/workflows/image.yml) runs tests, checks a
running container, and builds both architectures. Pull requests only validate;
pushes to `main` publish `latest` and a commit tag. Tags such as `v1.0.0` publish
`1.0.0` and a commit tag. You can also run the workflow manually.

Publishing uses GitHub's built-in `GITHUB_TOKEN`; no registry password or
Snatcher API key needs to be added to GitHub secrets. After the first publish,
set the package's visibility to **Public** in its GitHub package settings if you
want pulls without authentication. Repository visibility alone does not make a
new container package public. See [GitHub's container registry documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).

## Build locally

Check the Go code:

```sh
go test -race ./...
go vet ./...
```

Build the container (the Go compiler is provided by the build image):

```sh
docker build -t snatcher:local .
```

To use that image with the Compose example, change its `image` value to
`snatcher:local` before starting Compose.
The image runs as a non-root user and supports a read-only filesystem. Only
the compiled executable and CA certificates are included; `.env` and other
local files are excluded from the build context.

To run directly without Docker, export `COBALT` and `API_KEY`, then run:

```sh
go run ./cmd/snatcher
```

[.env.example](https://github.com/mhmdxsadk/snatcher/blob/main/.env.example)
documents standalone environment settings; the executable does not load it
automatically. See [[Configuration]] for defaults and [[Deployment]] for the
Compose setup.
