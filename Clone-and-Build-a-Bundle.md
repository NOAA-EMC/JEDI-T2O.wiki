This page lays out the generic steps to clone, build, and test a JEDI bundle. For specific instructions on modules, environment variables, etc. on NOAA HPC platforms see:
* [Hera](https://github.com/NOAA-EMC/JEDI-T2O/wiki/Building-on-Hera)
* [Orion](https://github.com/NOAA-EMC/JEDI-T2O/wiki/Building-on-Orion)

# Clone Bundle
Currently there are three supported bundles for EMC developers:
* `ufo-bundle`
* `fv3-bundle`
* `ioda-bundle`

For more information on what a bundle is, and the differences between these three see INSERT NEW PAGE LINK HERE LATER.

Once you have determined which bundle you wish to clone and build, first you need to clone it.
```
cd /path/to/JEDI/work
git clone https://github.com/jcsda-internal/fv3-bundle.git
```
Replace `/path/to/JEDI/work` with where you wish to clone the bundle to and `fv3-bundle` with the name of the bundle you wish to clone.

NOTE: This only clones the bundle, and does not clone all the repositories/components that make up the bundle. The additional cloning step will happen during the ecbuild step.

# Make build directory
Some people like to create the build directory inside the bundle, others like it to be next to it in the cloning directory, but it does not matter where the build directory is located relative to the bundle.

Create a build directory. In this example, we will put the build directory inside the bundle.
```
cd fv3-bundle
mkdir build
cd build
```

# Check your branches (if applicable)

# Run ecbuild

# Run make

# Run ctest