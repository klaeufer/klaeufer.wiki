## Rootless install on Raspberry Pi 3B (aarch64) and other Linux environments:

These instructions seem to work:

- https://github.com/nix-community/nix-user-chroot

## Entering the Nix environment

```
./bin/nix-user-chroot-bin* ~/.nix bash -l
```

## Searching for and installing packages

Make sure the `nixpkgs` channel is configured:

```
$ nix-channel --list
nixpkgs https://nixos.org/channels/nixpkgs-unstable
```

Search:

```
$ nix-env -qaA nixpkgs.inxi
inxi-3.3.04-1
```

Install:

```
$ nix-env -iA nixpkgs.inxi
```