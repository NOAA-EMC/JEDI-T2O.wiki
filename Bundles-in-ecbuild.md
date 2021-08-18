# What is a bundle?
JEDI applications are organized into high-level bundles that conveniently gather together all the separate git repositories necessary for the JEDI applications to run. Often a bundle is associated with a particular model, in our case, FV3, but there are also others such as MPAS or WRF. There are also stripped down, generic bundles for testing and development of certain components.

The bundles themselves are largely empty in their respective repositories. All they do is serve as a place for the `CMakeLists.txt` file, which is used by `ecbuild` to determine which repositories are requested to be cloned and built. In fact, one can create their own `CMakeLists.txt` file and skip cloning a bundle entirely.

# A selection of current bundles and their components
## UFO-Bundle
The UFO-Bundle contains all of the repositories and files needed to run UFO unit tests. This does *not* include any model-specific code, and thus requires some set of interpolated generic model fields to be used as input to the H(x) and QC tests.

UFO-Bundle has the following repositories in it:
* JEDI-Cmake
* OOPS
* SABER
* GSW-Fortran
* CRTM
* IODA
* UFO

The following two are cloned if there is no local path defined to point to existing copies of IODA and UFO test data:
* IODA-Data
* UFO-Data

## IODA-Bundle

## FV3-Bundle