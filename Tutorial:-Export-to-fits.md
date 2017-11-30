# Export a fits file 
`from astropy.io import fits`<br/>
`hdu_out = fits.PrimaryHDU(Jupiter.model)`<br/>
`outfile = 'output' + '.fits'`<br/>
`hdu_out.writeto(outfile, overwrite=True)`<br/>
`print('Model written to ', outfile)`<br/>