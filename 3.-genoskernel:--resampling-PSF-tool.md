# Summary

The tool **genoskernel** can be used to resample the provided stock PSFs.  If you are using the directory structure provided the stock PSFs are found in the directory data/Kernels10.  To use this tool as directed all work and commands should be run from the *data* directory.  These are 10x oversampled with a size of 640x640.  The code **spgen** uses pre-made PSFs for convolution for a specified oversampling.  For example, to create a simulated image with 4x oversampling, a set of 4x oversampled PSFs must already be present.  To make new PSFs the tool **genoskernel** is provided.  The directory Kernels10 must already exist and contain the stock Kernels with 10x oversampling.

To use **genoskernel** you need to need to first make a directory with the naming convention,

  `KernelsN`

where N is the value of oversampling to use and must be an integer and greater than zero.  For example, to generate a set of PSFs with 4x oversampling we would type,

  `mkdir Kernels4` 

The commandline usage for the **genoskernel** tool is

  `genoskernel N`

where N is the value of the oversampling to use.  Thus, to make a set of 4x oversampled PSFs you would type,

  `../bin/genoskernel 4`

The code will then begin to resample the PSFs using a Cubic-Spline and saving the output as a FITS file for each wavelength in the KernelsN directory. 

# Algorithm Details

**genoskernel** uses routines splie2 and splin2 from Numerical Recipes to perform a 2D spline.  This allows easy flexibility for making the output PSFs of arbitrary size.  

FITS files are generated using ftpprd from CFITSIO.  Thus, the pixel values are stored as double precision.   

 