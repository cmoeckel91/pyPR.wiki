The official documentation can be found in astropy-[webpage](http://docs.astropy.org/en/stable/io/fits/)

#
`from astropy.io import fits`<br/> 
`hdulist = fits.open('input.fits')`<br/> 

# Export a fits file 
`from astropy.io import fits`<br/>
`hdu_out = fits.PrimaryHDU(data)`<br/>
`pathout = 'outputname' + '.fits'`<br/>
`hdu_out.writeto(outfile, overwrite=True)`<br/>
`print('Model written to ', pathou)`<br/>