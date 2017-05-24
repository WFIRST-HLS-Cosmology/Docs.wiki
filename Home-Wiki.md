***
__This wiki aims at hosting miscellaneous items for team use only. It can be telecon documents, notes, products, etc. Please edit as you see fit.__
***

# CANDELS Catalog transformed to the LSST and WFIRST color system with LSST cut applied (__Peter Capak, Shoubaneh Hemmati__).

## [WFIRST+LSST simulated photometry catalog based on CANDELS](https://www.dropbox.com/s/nsjnu5yerjdacue/Simulated_WFIRST%2BLSST_photometry_catalog_CANDELSbased.fits?dl=0).

#### (To be updated) The catalog includes photometry estimates in LSST(u,g,r,i,z), WFIRST(Y,J,H,F184W) and k band (AB magnitudes) as well as photometric redshifts, FWHM of F160W (pixel, 1 pixel = 0.06 arcsec), and F160W AB magnitude from the CANDELS catalogs. All five CANDELS fields (GOODS-S, GOODS-N, EGS, UDS and COSMOS) are used here which cover ~0.2 deg-sq. CANDELS photometric catalogs are published in GOODS-S, COSMOS, UDS and EGS and will be published in GOODS-N (therefor not available to the public yet). In cases where the photometry in a WFIRST or LSST filter could not be measured using the neighboring filters in the CANDELS due to non detections, magnitude is set to 99.0 and limiting magnitude in the closest band is recorded as the error. 

See below the mapping of galaxy color-redshift relation. The Self Organizing Map (SOM) is trained using the 8 colors from LSST and WFIRST simulated photometric catalog (link above) and color-coded here by median photometric redshift at each cell on the left panel and high confidence spectroscopic redshift on the right (from CANDELS, 3D-HST and MOSDEF).   
![SOM colored by Redshift](https://github.com/xoubish/Plots/blob/master/wfirst_SOM_redshift_all.png)

The same exercise is done to find the optimum redshift calibration in EUCLID (Masters et al. 2015). The plots below show that while around 20% of the WFIRST lensing sample would not be covered by EUCLID criteria only about 4% of the WFIRST+LSST SOM is not covered by the EUCLID colors. 
![](https://github.com/xoubish/Plots/blob/master/histogram_wfirst_notEuclid.png)
![](https://github.com/xoubish/Plots/blob/master/SOM_WFIRST_EUCLID.png)

## We will have simulations based on the SPHEREx model and emission line measurements for OII, OIII, Halpha, Hbeta from COSMOS.