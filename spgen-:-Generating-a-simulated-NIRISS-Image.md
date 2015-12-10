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
To control digital artifacts, the convolution step uses oversampling internally. The outputted 2D image is returned with native resolution (2048x512).

Kernels with a matching oversampled resolution **must** exist.  For example, if you choose an oversampling of 4, then the directory Kernels4/ must exist and contain PSF models.  If not the code will exit with an error.  To generate proper PSFs use the provided **genoskernel** tool.  

Upon successful completion two FITS files are generated,

**spgen.fits** Is a 2D image  

