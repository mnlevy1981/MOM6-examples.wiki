## Setting up the Repository

As of February 2023, most of the `ocean_only` examples from `MOM6-examples` can be run via [`MOM_interface`](https://github.com/ESCOMP/MOM_interface)
(the interface between MOM6 and CESM).
Rather than setting up a local clone of `MOM6-examples`, we will now do this all in a CESM sandbox.

1. Clone the `cesm2_3_beta16+mom6_marbl` branch of CESM, which contains the branch of MOM6 with the MARBL driver:

```
git clone -b cesm2_3_beta16+mom6_marbl http://github.com/mnlevy1981/cesm.git cesm2_3_beta16+mom6_marbl
```

2. Use `manage_externals` to checkout FMS and MOM6:

```
cd cesm2_3_beta16+mom6_marbl
./manage_externals/checkout_externals -v share fms mom
```

3. Update `MOM_interface`, MOM6, and MARBL to use local branches:

```
cd components/mom/
git checkout MARBL_support
cd MOM6
git checkout mnlevy1981/add_MARBL
cd pkg/MARBL/
git checkout development
cd ../../../ # get back to components/mom
```

## Building MOM6-examples

I have tested these steps on Casper with the following modules:

```
ncarenv/23.10
intel-classic/2023.2.1
openmpi/4.1.6
netcdf/4.9.2
```

and on Derecho with

```
ncarenv/23.06
intel-classic/2023.0.0 # or intel/2023.0.0
cray-mpich/8.1.25
netcdf/4.9.2
```

At this point, there are issues with `intel` and `intel-oneapi` on casper that still need to be addressed.
I've successfully used `intel-classic` and `intel` on derecho, but not `intel-oneapi`.
I recommend building this on a compute node, but the `execcasper` step is optional
(just don't run `exit` if you build the model on a login node).

```
cd standalone/build
execcasper # or qinteractive on derecho
./build_examples-ncar.sh intel-casper # or intel-derecho
exit
```

Then go back to `components/mom/`:

```
cd ../../ # get back to components/mom
```

Note that `standalone/build` also contains `build_examples-darwin.sh`, which I've successfully used on macOS.
In that case, I used [`homebrew`](https://brew.sh/) to install `gcc` (which should also provide `gfortran`), `netcdf`, `netcdf-fortran`, and `open-mpi`.
It might provide a good template for building on generic Linux machines as well.

## Running an Example with MARBL Enabled

Use `execcasper` (on Derecho, use `qinteractive -q develop`, which will put you on a shared node on Derecho) to get back on the compute node and then `cd` to test directory:

```
execcasper # or qinteractive -q develop
cd standalone/examples/single_column_MARBL/BATS
```

Then to run, the command is

```
../../../build/intel-casper/MOM6/MOM6 # or intel-derecho
```

This should run a 5-year test simulation!
Alternatively, there are `submit_casper` and `submit_derecho` scripts in `standalone/examples/single_column_MARBL/` that you can launch from any of the subdirectories.

For example

```
$ cd standalone/examples/single_column_MARBL/BATS/
$ qsub ../submit_derecho
```

I'm using the [issue tracker](https://github.com/mnlevy1981/MOM6-examples/issues) to note what still needs to be done, and I suspect more will be added to the list as work continues.

***

#### Document Changelog

1. Nov 22nd, 2022: update to point to the `single_column/KPP_MARBL` test (and to note that this testcase runs successfully)
1. Feb 2nd, 2023: update to use CESM-based sandbox instead of `MOM6-examples` sandbox
1. March 31st, 2023: update to include instructions for building on casper
1. May 3rd, 2023: moved `single_column/KPP_MARBL` to `single_column_MARBL/BATS` (in preparation for adding additional columns)
1. May 22nd, 2023: mentioned the `submit_casper` and `submit_cheyenne` scripts
1. Dec 1st, 2023: Drop references to cheyenne, clean up instructions to account for `share` dependency of `FMS`
1. December 15th, 2023: I learned about the `develop` queue on derecho, which makes running on that machine feasible