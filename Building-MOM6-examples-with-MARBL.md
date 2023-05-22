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

And on casper with:

```
ncarenv/1.3
intel/18.0.5
ncarcompilers/0.5.0
openmpi/3.1.4
netcdf/4.7.3
```

I think this will work with any of the `intel` and `mpt` combinations available on cheyenne and of the `intel` / `openmpi` or `intel` / `impi` combinations available on casper.

```
cd standalone/build
```

On cheyenne, I've been using

```
qcmd -- ./build_examples-cheyenne.sh
```

to build. For casper, I've done it interactively -- getting a single core with `execcasper` and then running

```
./build_examples-cheyenne.sh
```

On casper, you'll need to run `exit` to release the compute node.
Then on either machine,

```
cd ../../ # get back to components/mom
```

Note that `standalone/build` also contains `build_examples-darwin.sh`, which I've successfully used on macOS.
In that case, I used [`homebrew`](https://brew.sh/) to install `gcc` (which should also provide `gfortran`), `netcdf`, `netcdf-fortran`, and `open-mpi`.
It might provide a good template for building on generic Linux machines as well.

## Running an Example with MARBL Enabled

For cheyenne, I've been using the `qinteractive` command, which uses the `share` queue to request a single core of a single node (which is all we need for the single column example).
For casper, `execcasper` does the same thing.
Once on the compute node:

```
cd standalone/examples/single_column_MARBL/BATS
```

Then to run, on `cheyenne` the command is

```
mpiexec_mpt dplace -s 1 ../../../build/intel/MOM6/MOM6
```

and for Casper or Mac OS, use

```
mpirun -n 1 ../../../build/intel/MOM6/MOM6
```

This should run a 5-year test simulation!
Alternatively, there are `submit_casper` and `submit_cheyenne` scripts in `standalone/examples/single_column_MARBL/` that you can launch from any of the subdirectories.
For example

```
$ cd standalone/examples/single_column_MARBL/BATS/
$ qsub ../submit_casper
```

I'm using the [issue tracker](https://github.com/mnlevy1981/MOM6-examples/issues) to note what still needs to be done, and I suspect more will be added to the list as work continues.

***

#### Document Changelog

1. Nov 22nd, 2022: update to point to the `single_column/KPP_MARBL` test (and to note that this testcase runs successfully)
1. Feb 2nd, 2023: update to use CESM-based sandbox instead of `MOM6-examples` sandbox
1. March 31st, 2023: update to include instructions for building on casper
1. May 3rd, 2023: moved `single_column/KPP_MARBL` to `single_column_MARBL/BATS` (in preparation for adding additional columns)
1. May 22nd, 2023: mentioned the `submit_casper` and `submit_cheyenne` scripts