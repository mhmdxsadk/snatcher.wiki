# Development

The Go package `internal/download` owns jobs and invokes yt-dlp through a
Runner interface. HTTP handlers live in `internal/api`. This boundary allows a
future standalone worker without tying the downloader to HTTP.

Install Go, yt-dlp, FFmpeg and Node.js, then set `SNATCHER_API_KEY` before running `go run ./cmd/snatcher`.

```sh
go test -race ./...
go vet ./...
SNATCHER_INTEGRATION=1 go test ./internal/download -run TestYTDLPIntegration -v
```

The integration test generates local media with FFmpeg, downloads it through
yt-dlp, and verifies MP3 extraction without depending on an external site.
See [yt-dlp](https://github.com/yt-dlp/yt-dlp) for supported extractors.

The GitHub Actions workflow runs tests, vet, and a container smoke test before
building amd64 and arm64 images. Dependency upgrades should be tested with real
media; passing health checks does not prove that an upstream site accepts downloads.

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
