# Practice list (temporary, for testing)

The public list of packages for [PineCone: The EverGreen Programming Language](https://github.com/EverGreen-PineCone/PineCone). Everything here is public.

**[Browse all packages](PACKAGES.md)**

    ppm search                     # what there is
    ppm install <package>          # no account needed
    ppm login                      # to publish: sign in with GitHub, once
    ppm publish                    # in the folder of your package

`ppm publish` opens an issue here that names your package. Automatic checks run on it, and if they pass the package is added at once. Nobody looks at the code first. The login can send packages in for you, but it can't change any of your own projects.

- The name belongs to whoever published it first. Names that differ only in capitals or `- _ .` count as the same name.
- A version can't be replaced. To fix a mistake, publish a new one.
- `package.json` needs a `name`, `version`, `license` and an entry file. No programs or scripts inside, 10 MB at most.
- Being on this list does not mean that a package is safe or good. It is its author's code, under its author's licence.

Found a harmful package? Open an issue here.

Files: `packages/<name>/owners.json`, `packages/<name>/<version>.json`, `packages/<name>/<name>-<version>.tar.gz`. `index.json` and `PACKAGES.md` are written by `tools/build_index.py`.
