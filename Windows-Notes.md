**NOTE**: This is currently a work-in-progress as I experiment with a Windows development setup. Any changes described here will occur in the `typed-doppio` branch.

**STATUS**: Builds properly! However, some tests fail, as they use `/tmp` to write temporary files.

The goal for Windows is to have a Visual Studio 2012 solution that allows new developers to immediately get up and going with minimal fuss.

The build command of the solution will simply execute the proper `Makefile` target using Cygwin. This prevents us from maintaining separate build systems.

However, there are a few issues that we need to overcome first.

## Dependencies
* [Node JS](http://nodejs.org/) (NOTE: We can automate Node installation in `setup.sh`)
* [Cygwin](http://www.cygwin.com/) (NOTE: We can automate package installation in `setup.sh`)
  * **Packages:** (in addition to the default)
    * Default packages
    * bash
    * binutils
    * coreutils
    * findutils
    * make
    * rsync
    * sed
    * tar
    * unzip
    * wget
* [Git for Windows](http://git-scm.com/download/win) (NOTE: Must be added to command prompt path. Bower requires this. We could do this automatically, [if we wanted...](http://stackoverflow.com/questions/8358265/how-to-update-path-variable-permanently-from-cmd-windows))
* JDK 6

## Build Differences

### Straddling the Cygwin/Windows Divide
In Windows, we run the `make` command from a Cygwin terminal. However, the following commands must be run from the command prompt, as they have no Cygwin builds:
* `node`
* `npm`
* Any `Node` module.

The following commands work from Cygwin, but not with absolute paths:
* `javac`
* `java`
* `javap`

The `Makefile` and `setup.sh` must wrap all commands to these utilities with `cmd /c` in the Cygwin environment (e.g. `cmd /c node [args...]`). We can still pipe output / get the exit code / etc. from the command run in this manner.

**Solution:** Add a level of indirection to calling these commands that performs the necessary environment checks.

### JDK Path
JDK/Java installations in Windows do not add the JDK tools to the `PATH`.

**Solution:** There's no hard requirement for us to use the absolute latest version of JDK 6 for the build process, so we use the first `%ProgramFiles%\Java\jdk1.6.*` or `%ProgramFiles(x86)%\Java\jdk1.6.*` directory we can find. I can make a helper batch script that figures this out.

### Windows Paths

Any commands run on the Windows side of things needs to use paths corresponding to Windows paths.

**Solution**: Add a level of indirection to paths that we pass to Node and Java-related commands by running them through `cygpath`.

### Symlinks

Cygwin symlinks do not map to NTFS symlinks. As a result, Node applications do not see the Cygwin symlinks as folders, as they operate on the Windows side of things.

**Solution**: Add a level of indirection to symlinking in the Makefile that invokes NTFS directory junctions in Cygwin.
