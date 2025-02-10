**C**ommon **A**nalysis **F**iles are the high level representation of the truth and reconstructed data products of DUNE used for analysis. They contain one `StandardRecord` object per event (i.e. one neutrino interaction) with enough information to perform a variety of physics analyses. These files are the inputs to analysis frameworks like CAFAna or MaCh3.

The format description required to read the CAFs, i.e. the `StandardRecord` object, lives in the `duneanaobj` package. Any changes we want to implement in our CAFs involve modifying this `StandardRecord`.
## 0) AL9 --> SL7 container

At the moment, all DUNE GPVMs run AL9. Sadly, the required software to work with the CAFs is not compatible with this new OS. Therefore, the only way out is working inside a SL7 container. The easiest way to set this up is running the following line when you first login in an interactive node:
```
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell --shell=/bin/bash \
-B /cvmfs,/exp,/nashome,/pnfs/dune,/opt,/run/user,/etc/hostname,/etc/hosts,/etc/krb5.conf \
--ipc --pid /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest
```
I'd recommend saving this as a script in your home area, so you don't have to copy/type it every time.

Notice that, if you're working from a build node (the ones called `dunebuild` as opposed to `dunegpvm`) dCache can't be accessed from those (the paths that start with `/pnfs/`). To open a container in one of those machines, just remove `/pnfs/dune` from the previous command:
```
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell --shell=/bin/bash \
-B /cvmfs,/exp,/nashome,/opt,/run/user,/etc/hostname,/etc/hosts,/etc/krb5.conf \
--ipc --pid /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest
```
## 1) UPS custom builds

First and foremost, from the a DUNE GPVM (inside the SL7 container) run:
```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
```

Export the path of the directory where you want your custom UPS products to live in:
```
export MY_UPS_DIR=/exp/dune/app/users/<your_username>/ups
```
 
 The first time you are doing this you have to actually create the directory. You also need to make sure to copy the special hidden directory `.upsfiles` from the central DUNE area:
```
mkdir $MY_UPS_DIR
cp -a /cvmfs/dune.opensciencegrid.org/products/dune/.upsfiles $MY_UPS_DIR/
```

Then, you need to make this directory known to UPS by adding it to `$PRODUCTS`:
```
export PRODUCTS=$MY_UPS_DIR:$PRODUCTS
```

Having done this, the next time you list the available versions of any given UPS product doing:
```
ups list -aK+ <your_product>
```
you should see your custom versions towards the top of the list.

Whenever you want to access your custom UPS products in the future (after having done all the above), you just need to run:
```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
export MY_UPS_DIR=/exp/dune/app/users/<your_username>/ups
export PRODUCTS=$MY_UPS_DIR:$PRODUCTS
```
## 2) Building duneanaobj yourself

In most cases you'll only have to do this once, so your custom `duneanaobj` UPS product is available. However, if you make any changes to `duneanaobj` you'll have to build again.

First get the source code from GitHub:
```
DUNEANAOBJ_SOURCE=/path/to/destination
git clone https://github.com/DUNE/duneanaobj.git
```

Now, you need to modify the `_CMAKE_PROJECT_VERSION_STRING` so there is no confusion with the versions of the package already available in UPS. You can find this in the file `$DUNEANAOBJ_SOURCE/CMakeLists.txt`:
```
set(${PROJECT_NAME}_CMAKE_PROJECT_VERSION_STRING 03.04.00)
```
Change the current version number (in this case `03.04.00`) to anything else you want. I usually just write `test`.

Then, you need to choose a build area:
```
BUILD_AREA=/path/to/build/area
mkdir $BUILD_AREA
cd $BUILD_AREA
```

From the build are, you need to prepare the environment to build the package. For this just run the script:
```
. $DUNEANAOBJ_SOURCE/ups/setup_for_development -p
```
The two possible flags to use are `-p` for an optimised build and `-d` for a debug build. Make sure that when you run this command no errors are generated.

Finally, you can build the package as:
```
buildtool -I $MY_UPS_DIR -ivTl
```
The `-l` flag will produce a log file, so in case something goes wrong you don't have to scroll up your terminal output! If the build succeeded, it should print `stage build SUCCESS`.

You can make sure that everything worked fine you can run:
```
ups list -aK+ duneanaobj
```
In the list of versions you should see the one you just created (marked with the version you specified previously).
### duneanaobj for ND-GAr

As of now (01/23/2025), the latest version of the ND-GAr-specific duneanaobj branch hasn't made it to develop yet. The branch with the latest additions is `feature/ndgar_cafs_v2`. Make sure to check it out before you build the package.

From the `$DUNEANAOBJ_SOURCE` directory just do:
```
git checkout feature/ndgar_cafs_v2
```
Make sure to change to this branch before modifying the version string in `CMakeLists.txt`.

## 3) Setting up CAFAna

From a fresh terminal, you first need to make sure that the directory where you store your UPS products is appended to the `$PRODUCTS` path:
```
export MY_UPS_DIR=/exp/dune/app/users/<your_username>/ups
export PRODUCTS=$MY_UPS_DIR:$PRODUCTS
```

The first time you will have to clone CAFAna in your working area. It lives in the `lblpwgtools` repository for historical reasons. Make sure to checkout the `feature/ndgar_cafs` brach, which includes all the latest additions to read ND-GAr CAFs:
```
git clone -b feature/ndgar_cafs https://github.com/DUNE/lblpwgtools.git
export CAFANA_DIR=/exp/dune/app/users/<your_username>/lblpwgtools/CAFAna
```

Now you need to modify the `duneanaobj` version used in the CAFAna setup. You have to modify the following line in `$CAFANA_DIR/cmake/ups_env_setup.sh`:
```
setup duneanaobj vndgar_v3.0 -q e20:prof || exit 1
```
Simply change `vndgar_v3.0` to the version number you used to build `duneanaobj`.

At this point, you should be able to build CAFAna (and hopefully don't get any errors):
```
cd CAFAna
./standalone_configure_and_build.sh -r -u -j 4
```
If you need to rebuild CAFAna, pass the `-f` flag to force a clean built.

Once CAFAna has been built, you can simply set up the environment by running:
```
source $CAFANA_DIR/build/Linux/CAFAnaEnv.sh
```

In the future, whenever you want to work with CAFAna from an SL7 container you just need to run the following lines:
```
export MY_UPS_DIR=/exp/dune/app/users/<your_username>/ups
export PRODUCTS=$MY_UPS_DIR:$PRODUCTS

export CAFANA_ENV_SETUP=/exp/dune/app/users/<your_username>/lblpwgtools/CAFAna/build/Linux/CAFAnaEnv.sh
export CAFANA_DIR=/exp/dune/app/users/<your_username>/lblpwgtools/CAFAna

source $CAFANA_ENV_SETUP

cd $CAFANA_DIR
```
I'd recommend putting this in a setup script that you can run to get your environment ready.
