On this wiki we will document certain technical issues with Spack builds and how they were resolved.

## Manually force cdo to depend on mpi and netcdf-fortran

**Problem:** The cdo (Climate data operators) build was failing because it could not find the MPI library installation.

**Solution:** Add these lines of code to the file `$SPACK_ROOT/var/spack/repos/builtin/packages/cdo/package.py` script.  This will force cdo to look for mpi and netcdf-fortran packages.   

```python
    #
    # Also need to tell CDO do depend on the MPI library
    # if HDF5 is selected (Bob Yantosca, 04 May 2023)
    depends_on("mpi", when="+hdf5")
    depends_on("netcdf-fortran", when="+netcdf")
    #
```

## Error: Could not find perl in /usr/bin/bin

**Problem:** The `parallel` (GNU parallel library) package fails because it is looking for `/usr/bin/bin/perl` instead of `/usr/bin/perl`.  

**Solution:** Comment out these lines of code from `$SPACK_ROOT/var/spack/repos/builtin/packages/parallel/package.py`. 

```python
#    @run_before("install")
#    def filter_sbang(self):
#        """Run before install so that the standard Spack sbang install hook
#        can fix up the path to the perl binary.
#        """
#        perl = self.spec["perl"].command
#        print(f"----- bmy debug ---- {perl}")
#        kwargs = {"ignore_absent": False, "backup": False, "string": False}
#
#        with working_dir("src"):
#            match = "^#!/usr/bin/env perl|^#!/usr/bin/perl.*"
#            substitute = "#!{perl}".format(perl=perl)
#            files = ["parallel", "niceload", "parcat", "sql"]
#            filter_file(match, substitute, *files, **kwargs)
```
The error is caused by Spack trying to manually edit the "shebang line" (i.e., the line at the top of the script starting with `#!`) from either `#!/usr/bin/env perl` or `#!/usr/bin/perl` to something else in some scripts that are used to build the `parallel` package.  Evidently, this is necessary when you are using a version of `perl` that is built by Spack. 

In the `spack-env/*/packages.yaml` files, we specify that we wish to use `/usr/bin/perl` executable that is already on Cannon instead of a Spack-built `perl`.  Thus, there is no need to edit the "shebang line" in scripts that are needed to build the `parallel` package. 
Commenting out the `filter_sbang` function in `packages.py` fixes this error.