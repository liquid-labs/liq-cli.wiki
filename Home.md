# liq-cli Bit Bucket of Ideas

We're using this wiki as a bit bucket of sorts. Not a dumping ground, exactly, but it's where ideas go which we don't want to forget about entirely, but which aren't really on the radar at the moment.

## Ecosystem

* Do a series of short screencasts about command groups and/or use cases. Smaller segments can roll up into longer topics.

## Enhancements

* Use tokei, if present, to diff count all the different kinds of lines changed between two versions on merge in 'catalyst work merge'.

## Optimizations

* We can replace many sub-shells with... grouped commands? like: `{ command1; command2; }`
* Look into [suggested tweak](https://unix.stackexchange.com/questions/284268/what-is-the-overhead-of-using-subshells) to '[pass variables by reference](http://fvue.nl/wiki/Bash:_Passing_variables_by_reference)'.
* liq help essentially defines a spec, and is printed by calling helper functions that have access to the CLI commands and option specs. So, it should be possible to transform that into a valid completion script that's generated as part of the build. Perhaps even simpler, generating valid HTML docs is partly just a formatting change. Consider moving the help spec to a conventionalized markdown document of some sort.