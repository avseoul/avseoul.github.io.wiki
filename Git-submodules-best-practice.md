`$ git submodule add SUBMODULE_URL PATH/TO/DST`
`$ git submodule update --init --recursive`

`git config --global status.submoduleSummary true` <- set up a submodule-aware status

`$ git submodule update --remote --recursive` <- sync up with the remote

[Stack Overflow - Why is my Git Submodule HEAD detached from master?](https://stackoverflow.com/a/55570998)
> --merge

> This option is only valid for the update command. Merge the commit recorded in the superproject into the current branch of the submodule. If this option is given, the submodule's HEAD will not be detached.

> --rebase

> Rebase the current branch onto the commit recorded in the superproject. If this option is given, the submodule's HEAD will not be detached.

`$ git submodule update --remote --merge (or --rebase)`