# compps_conv
Convolution CompPS Version 4.01 - new treatment of power-law/hybrid distribution added

Original code:

	https://heasarc.gsfc.nasa.gov/docs/software/xspec/manual/node188.html
	
	by Poutanen & Svensson 1996
	
New treatment of power-law/hybrid distribution:

    Juri Poutanen

Implementation of convolution version:

	Michal Szanecki

Compilation and usage instruction:

1). Put the model files somewhere in Your home directory.

2). Go to the <MODEL_FOLDER>, where <MODEL_FOLDER> is the path to the directory with the model files.

3). Run XSPEC

4). Run the compilation script with XSPEC>@compile.xcm

5). Load the model: XSPEC>lmod comppsc <MODEL_FOLDER>
  
6). Usage example: XSPEC>mo comppsc*bb

Parameters description:

number of model parameters: 11

   1: Te, electron temperature in keV
	 
   2: p,  electron power-law index [ N(gamma)=gamma^-p ] 

   3: gmin,  minimum Lorentz factor gamma 

   4: gmax,  maximum Lorentz factor gamma
	 
	 (a) if any of |gmin| or |gmax| < 1 then Maxwellian electron distribution (IDISTF=0) with parameter Te
	 
	 (b) if Te=0.  then power law electrons (IDISTF=2) with parameters p, gmin, gmax
	 
	 (c) if both gmin,gmax>=1 but gmax<gmin then cutoff Maxwellian (IDISTF=3) with Te, p, gmin (cutoff Lorentz factor) as parameters 
	 
	 (d) if Te.ne.0, gmin, gmax >=1  then hybrid electron distribution (IDISTF=4) with parameters Te, p, gmin, gmax
	 
	 (e) New treatment of power-law/hybrid distribution: if(gmin < -1) then the power-law part of the distribution from |gmin| to gmax  \propto (gamma \beta)^-p instead of gamma^-p 

   5:  tau-y
	 
	 if > 0 tau, vertical optical depth of the corona 
	 
	 if < 0 y=4*Theta*tau 
	 
	 limits: for the slab geometry - tau<1 
	 
	 if say tau~2 increase MAXTAU to 50; for sphere tau<3 

   6: geom,  IGEOM=INT(geom) 
	 
	 IGEOM=0 approximate treatment of radiative transfer using escape probability for a sphere (very fast method) 
	 
	 IGEOM=1 slab; 
	 
	 IGEOM=2 cylinder; 
	 
	 IGEOM=3 hemisphere; 
	 
	 IGEOM=4,5 sphere input photons at the bottom of the slab, cylinder, hemisphere or center of the sphere (or from the central plane of the slab if cov_fact ne 1) 
	 
	 if IGEOM<0 then geometry defined by ABS(IGEOM) and sources of incident photons are isotropic and homogeneous 
	 
	 IGEOM=-5 - sphere with the source of photons distributed according to the eigen function of the diffusion equation f(tau')=sim(pi*tau'/tau)/(pi*tau'/tau) where tau' varies between 0 and tau. 
	 
  7: H/R for cylinder geometry only

  8: cosIncl, cosine of inclination angle 
	
     (if < 0 then only black body) 
		 
  9: cov_fac, covering factor of cold clouds; if IGEOM=\pm 4,5 then cov_fac is dummy
  
  10: cosmological Redshift
  
  11: f_sc - covering fraction:
  	
	0: only seed photons; 
	
	1: only comptonized photons.

