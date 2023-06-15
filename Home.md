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
##