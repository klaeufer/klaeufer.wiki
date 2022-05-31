## Motivation

- Unified, stable, declarative package management 
- Replaces Homebrew and sdkman.io
- Optional rootless operation

## TODO

- How to pin packages: https://nixos.wiki/wiki/FAQ/Pinning_Nixpkgs
- Compare home-manager and chezmoi for dot-file management
- Evaluate https://github.com/Mic92/nix-update
- Evaluate tools recommended in https://news.ycombinator.com/item?id=23253533

## Standard install (requires root)

Follow [these instructions](https://nixos.org/download.html).

## Rootless install on Raspberry Pi 3B (aarch64) and other Linux environments

These instructions seem to work:

- https://github.com/nix-community/nix-user-chroot

This seems to be a good choice for Intel devcloud.

After the installation, one can enter the Nix environment (required after every login):

```
~/bin/nix-user-chroot-bin* ~/.nix bash -l
```

## Using Nix imperatively like apt (not recommended)

Make sure the `nixpkgs` channel is configured:

```
$ nix-channel --list
nixpkgs https://nixos.org/channels/nixpkgs-unstable
```

Now one can search for, install, and uninstall packages.

Search:

```
$ nix-env -qaA nixpkgs.inxi
inxi-3.3.04-1
```

(One can also search at https://search.nixos.org/packages.)

Install:

```
$ nix-env -iA nixpkgs.inxi
```

Show installed packages (similar to `brew leaves` but blazingly fast):

```
$ nix-env -q
```

*NOTE: Because all packages are self-contained closures, one needs to install manually all packages one wants to use. 
E.g., installing pipenv will not pull in python3.*

Upgrade:

```
$ nix-env --upgrade
```

*NOTE: Currently, this will upgrade python 3.9 to 3.11.0a7. Need to figure out how to pin packages to stable versions.*

## Package naming conventions

Some packages, e.g., Python-related ones, are grouped:

```
$ nix-env -qaA nixpkgs.python39Packages.pip
python3.9-pip-22.0.4
```

Some packages are named slightly differently in Nix compared to Homebrew:

```
error: attribute 'awk' in selection path 'nixpkgs.awk' not found
       Did you mean one of ack, ark, atk, awf or aws?
error: attribute 'docbook-xsl' in selection path 'nixpkgs.docbook-xsl' not found
       Did you mean one of docbook_xsl or docbook5_xsl?
error: attribute 'gnu-sed' in selection path 'nixpkgs.gnu-sed' not found
       Did you mean one of gnused or unused?
error: attribute 'gpatch' in selection path 'nixpkgs.gpatch' not found
       Did you mean one of patch, catch, gnupatch, gpac or path?
error: attribute 'jinja2-cli' in selection path 'nixpkgs.jinja2-cli' not found
error: attribute 'jpeg' in selection path 'nixpkgs.jpeg' not found
       Did you mean one of epeg, peg, ape, apg or bpkg?
error: attribute 'json-c' in selection path 'nixpkgs.json-c' not found
       Did you mean one of json_c or sonic?
...
```

## Using Nix declaratively with home-manager (recommended)

Perform a *standalone* home-manager installation following [these instructions](https://nix-community.github.io/home-manager).
This will take some time (various minutes or more).

Then edit the resulting `~/.config/nixpkgs/home.nix` and add all desired packages below the `home.homeDirectory` entry like so:

```
  home.packages = [
    pkgs.emacs
    pkgs.htop
    pkgs.tree
    pkgs.python39Packages.pip
    pkgs.python39
    ...
  ]
```

To perform or update the environment corresponding to this configuration, especially the listed packages:

```
$ nix-channel --update
$ home-manager switch
```


## References

- [cheat sheet](https://nixos.wiki/wiki/Cheatsheet)
- [opinionated tutorial](https://nix.dev)
