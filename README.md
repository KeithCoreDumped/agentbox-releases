# agentbox releases

Prebuilt `agentbox` CLI binaries. Source is private; see the release notes for each version.

Install or update (Linux / macOS, amd64 / arm64):

```sh
curl -fsSL https://github.com/KeithCoreDumped/agentbox-releases/releases/latest/download/install.sh | sh
```

Behind a proxy:

```sh
curl -fsSL -x http://127.0.0.1:7890 https://github.com/KeithCoreDumped/agentbox-releases/releases/latest/download/install.sh | sh -s -- --proxy http://127.0.0.1:7890
```

Offline: download `agentbox_<os>_<arch>.tar.gz`, `SHA256SUMS` and `install.sh` from a release into one directory, then run `sh install.sh --archive agentbox_<os>_<arch>.tar.gz`.

Version `vE.R.P` is bound to managed environment `eE-rR`. A new major version is a new compat epoch: run `agentbox image pull` and `agentbox upgrade --all --rebuild`.
