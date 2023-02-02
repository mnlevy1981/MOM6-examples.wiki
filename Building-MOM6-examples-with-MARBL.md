## Setting up the Repository

As of February 2023, most of the `ocean_only` examples from `MOM6-examples` can be run via [`MOM_interface`](https://github.com/ESCOMP/MOM_interface)
(the interface between MOM6 and CESM).
Rather than setting up a local clone of `MOM6-examples`, we will now do this all in a CESM sandbox.

1. Clone the `cesm2_3_alpha12b+mom6_marbl` branch of CESM, which contains the branch of MOM6 with the MARBL driver:

```
git clone -b cesm2_3_alpha12b+mom6_marbl http://github.com/mnlevy1981/cesm.git cesm2_3_alpha12b+mom6_marbl
```

2. Use `manage_externals` to checkout FMS and MOM6:

```
cd cesm2_3_alpha12b+mom6_marbl
./manage_externals/checkout_externals -v fms mom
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

I have tested these steps on cheyenne with the following modules:

```
ncarenv/1.3
ncarcompilers/0.5.0
intel/19.0.5
mpt/2.22
netcdf/4.7.3
```

I think this will work with any of the `intel` and `mpt` combinations available on the machine.
I don't think this works on Casper, where `mpt` does not seem to be available.

```
cd standalone/build
qcmd -- ./build_examples-cheyenne.sh
cd ../../ # get back to components/mom
```

Note that `standalone/build` also contains `build_examples-darwin.sh`, which I've successfully used on macOS.
In that case, I used [`homebrew`](https://brew.sh/) to install `gcc` (which should also provide `gfortran`), `netcdf`, `netcdf-fortran`, and `open-mpi`.
It might provide a good template for building on generic Linux machines as well.

## Running an Example with MARBL Enabled

For cheyenne, I've been using the `qinteractive` command, which uses the `share` queue to request a single core of a single node (which is all we need for the single column example).
Once on the compute node:

```
cd standalone/examples/single_column/KPP_MARBL/
mpiexec_mpt dplace -s 1 ../../../build/intel/MOM6/MOM6
```
(For running on macOS, use `mpirun -n 1 ../../../build/intel/MOM6/MOM6`.)
This should run a 5-year test simulation!
I'm using the [issue tracker](https://github.com/mnlevy1981/MOM6-examples/issues) to note what still needs to be done, and I suspect more will be added to the list as work continues.

***

#### Document Changelog

1. Nov 22nd, 2022: update to point to the `single_column/KPP_MARBL` test (and to note that this testcase runs successfully)
1. Feb 2nd, 2023: update to use CESM-based sandbox instead of `MOM6-examples` sandbox