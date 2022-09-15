## Setting up the Repository

Running with MARBL requires setting up `MOM6-examples` with a specific version on MOM6, and also ensuring that MARBL is available for the build.

1. Clone my `MARBL_examples` branch of `MOM6-examples`:

   ```
   git clone -b MARBL_examples https://github.com/mnlevy1981/MOM6-examples.git
   ```

1. Check out all the submodules required (this will include the correct versions of MOM6 and FMS2)

   ```
   cd MOM6-examples
   git submodule update --init --recursive
   ```

1. Clone MARBL in a specific subdirectory of MOM6

   ```
   cd src/MOM6/pkg/
   git clone -b development https://github.com/marbl-ecosys/MARBL.git
   cd ../../..
   ```

At this point, `MOM6-examples` is ready to be built.

## Building MOM6-examples

I have tested these steps on cheyenne with the following modules:

```
ncarenv/1.3
ncarcompilers/0.5.0
intel/19.0.5
mpt/2.22
netcdf/4.7.3
```

I think this will work with any of the `intel` and `mpt` combinations available on the machine.
I will try building on Casper as well, and will update this document with a list of modules when that works as well.

1. Build FMS

   ```
   mkdir -p build/intel/shared/repro
   cd build/intel/shared/repro
   ../../../../src/mkmf/bin/list_paths ../../../../src/FMS2
   ../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/cheyenne-intel.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
   qcmd -- make NETCDF=3 REPRO=1 libfms.a -j
   cd ../../../..
   ```

1. Build MOM6

   ```
   mkdir -p build/intel/ocean_only/repro
   cd build/intel/ocean_only/repro
   ../../../../src/mkmf/bin/list_paths -l ./ ../../../../src/MOM6/{config_src/infra/FMS2,config_src/memory/dynamic_symmetric,config_src/drivers/solo_driver,config_src/external/{GFDL_ocean_BGC,database_comms,stochastic_physics,ODA_hooks,drifters},src/{*,*/*},pkg/MARBL/src}/
   ../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/cheyenne-intel.mk -o '-I../../shared/repro' -p MOM6 -l '-L../../shared/repro -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names
   qcmd -- make NETCDF=3 REPRO=1 MOM6 -j
   cd ../../../..
   ```

## Running an Example with MARBL Enabled

For cheyenne, I've been using the `qinteractive` command, which uses the `share` queue to request a single core of a single node (which is all we need for the single column example). The casper equivalent would be `execcasper`. Once on the compute node:

```
cd ocean_only/single_column/KPP
mkdir -p RESTART
mpiexec_mpt dplace -s 1 ../../../build/intel/ocean_only/repro/MOM6
```

This will lead to the following fatal error:

```
FATAL: tracer_Z_init: Missing value of PO4 found in an ocean point at   30.25 N    0.25 E in /glade/work/mlevy/cesm_inputdata/ecosys_jan_IC_omip_MOM_tx0.66v1_c211008.nc
```

but at least the model is running! I'm using the [issue tracker](https://github.com/mnlevy1981/MOM6-examples/issues) to note what still needs to be done, and I suspect more will be added to the list as work continues.