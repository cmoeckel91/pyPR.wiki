The official documentation can be found in astropy-[webpage](http://docs.astropy.org/en/stable/io/fits/)


#
`from astropy.io import fits`<br/> 
`hdulist = fits.open('input.fits')`<br/> 


`hdulist.close()`

# Export a fits file 
`from astropy.io import fits`<br/>
`hdu_out = fits.PrimaryHDU(data)`<br/>
`pathout = pathdata + outputname + '.fits'`<br/>
`hdu_out.writeto(pathout, overwrite=True)`<br/>
`print('Model written to ', pathout)`<br/>

# Dealing with the header 
An overview of the header can be found on [Astroplate](https://www.plate-archive.org/wiki/index.php/FITS_header_format)