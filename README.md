# Task Authority releases

Task Authority is self-hosted identity and a kill switch for AI agents, built to run inside isolated networks. Every task gets its own certificate authority and every agent a short-lived X.509 certificate, and a Gateway in front of your services checks each call. More at [task-authority.pages.dev](https://task-authority.pages.dev).

This repository holds the release downloads only. The source is private.

## Download

Get the archive for your platform from the [latest release](https://github.com/sangdelmenon/agent-task-identity-releases/releases/latest). There are builds for Linux and macOS on amd64 and arm64. Each archive holds `task-authority` (with the dashboard built in), `gateway` and `loadtest`, plus the README, the license and a `docs` folder.

Check the download against the release's `SHA256SUMS`:

```sh
sha256sum -c SHA256SUMS --ignore-missing        # Linux
shasum -a 256 -c SHA256SUMS --ignore-missing    # macOS
```

The binaries aren't signed by Apple. On macOS, run `xattr -dr com.apple.quarantine .` in the unpacked folder, or Gatekeeper refuses to start them.

## Try it

```sh
./task-authority -demo -insecure-no-auth
```

Open http://127.0.0.1:8080 to watch simulated agents call through the Gateway, get suspended and be revoked. Authentication is off in this mode, so use it on a laptop only. `docs/onboarding.md` in the archive goes on from there to a standalone Gateway and what production needs.

## License

MIT. See [LICENSE](LICENSE).
