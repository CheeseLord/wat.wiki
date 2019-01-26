## Linting

### Install

You need a "sufficiently recent" version of `nodejs`. TODO: how to tell?

If the version in your package repo is not recent enough, then install from nodejs.org. Following is how Greg did it (Linux Mint 18.1 Serena):

* Go to https://nodejs.org/en/download/
* Download the x64 Linux Binaries (LTS)
* If you don't already have a `~/.local/`, then create that directory.
* Merge the contents of `bin/` `include/` `lib/` and `share/` into the corresponding directories in `~/.local`. Hopefully there shouldn't be any name collisions here.
  * If any of those directories doesn't already exist, you can just copy the whole directory from the nodejs archive into `~/.local`
* I already have `~/.local/bin` on my PATH. If you don't, then you'll need to add it as well. Add the following to `~/.profile`:
  ```
  export PATH="$HOME/.local/bin:$PATH"
  ```
* Verify that `which npm` points to `~/.local/bin/npm`.

### Set up linter for your checkout of the repo

* cd into the root of your checkout
* `npm install`

### Run the linter

* cd into the root of your checkout
* `npm run lint`