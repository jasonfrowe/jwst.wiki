# Summary

The tool **spgen** can be used to generate a 2D NIRISS image.  Currently orders n=1,2,3 are simulated.

## Usage

`specgen SpectraModel Oversampling`

`SpectaModel` is a simple two column ascii file with the following format,

`format(1X,F12.4,E12.9)`

This format was chosen to make the code compatible with [BTSettl models](https://phoenix.ens-lyon.fr/Grids/BT-Settl/).
Column 1 : wavelength in Angstroem
Column 2 : F_lam.  The code uses 10**(F_lam + DF) to convert to Ergs/sec/cm**2/A

`Oversampling` is an integer greater than zero.  

To control digital artifacts, the convolution step uses oversampling internally. The outputted 2D image is returned with native resolution (2048x512).  The speed of the code scales as Oversampling^2, large values can take a long-time to run.  Currently, 8x oversampling takes 3-days to execute.

Kernels with a matching oversampled resolution **must** exist.  For example, if you choose an oversampling of 4, then the directory Kernels4/ must exist and contain PSF models.  If not the code will exit with an error.  To generate proper PSFs use the provided [**genoskernel**](https://github.com/jasonfrowe/jwst/wiki/genoskernel:--resampling-PSF-tool) tool.  

Upon successful completion two FITS files, spgen.fits and spgen_c.fits are generated.  If these files already exist they will be overwritten.

**spgen.fits** Is a 2D image that contains an un-convolved spectra across all traces.
**spgen_c.fits ** Is a 2D image that has been convolved with a wavelength-dependent PSF.

The sizes of both images should be 2048x512
