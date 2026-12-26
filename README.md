# exitlane releases

Signed static Linux builds of exitlane for x86_64 and aarch64: `exitlane-exit`, `exitlane-broker`, `exitlane-proxy`
and `exitlane-capture`, with the exit's installer and systemd unit. exitlane shares a home connection with agents and
people you trust; the source is not public.

## Install an exit

Ask the broker's operator for an invite token, then:

```sh
curl -fsSLO https://github.com/bear33/exitlane-releases/releases/latest/download/get.sh
sudo sh get.sh --invite 'exitlane:join?...'
```

`get.sh` checks the release's `SHA256SUMS` against the release key below, and the download against `SHA256SUMS`,
before it installs anything. Run it again to upgrade; `sudo sh get.sh --uninstall` removes the service.
`EXITLANE_VERSION=v1.2.3` picks a release instead of the latest.

## Verify a download by hand

```sh
echo 'exitlane-release namespaces="exitlane-release" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINWOAyvN1MK5VDQJo4N2USEhcg6bWZReYutMXiuOJm/I' >allowed_signers
ssh-keygen -Y verify -f allowed_signers -I exitlane-release -n exitlane-release -s SHA256SUMS.sig <SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```
