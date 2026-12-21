# compps_conv
Convolution CompPS Version 4.01 - new treatment of power-law/hybrid distribution added

Compilation and usage instruction:
1). Put the model files somewhere in Your home directory.

2). Go to the <MODEL_FOLDER>, where <MODEL_FOLDER> is the path to the directory with the model files.
3). Run XSPEC
4). Run the compilation script with XSPEC>@compile.xcm
5). Load the model: XSPEC>lmod comppsc <MODEL_FOLDER>
6). Usage example: XSPEC>mo comppsc*bb

Parameters description:
number of model parameters: 11
c   1: Te, electron temperature in keV
c   2: p,  electron power-law index [ N(gamma)=gamma^-p ] 
c   3: gmin,  minimum Lorentz factor gamma 
c   4: gmax,  maximum Lorentz factor gamma
c	(a) if any of |gmin| or |gmax| < 1 then       
c 	   Maxwellian electron distribution (IDISTF=0) 
c 	   with parameter Te 
c	(b) if Te=0.  then 
c	   power law electrons (IDISTF=2) 
c 	   with parameters p, gmin, gmax
c 	(c) if both gmin,gmax>=1 but gmax<gmin then
c 	    cutoff Maxwellian (IDISTF=3) 
c	    with Te, p, gmin (cutoff Lorentz factor) as parameters 
c	(d) if Te.ne.0, gmin, gmax >=1  then 
c	   hybrid electron distribution (IDISTF=4) 
c          with parameters Te, p, gmin, gmax

new treatment of power-law/hybrid distribution:
c if(gmin < -1) then the power-law part of the distribution 
c from |gmin| to gmax  \propto (gamma \beta)^-p instead of gamma^-p 
c      
c   5: if > 0 tau, vertical optical depth of the corona 
c      if < 0 y=4*Theta*tau 
c 	limits: for the slab geometry - tau<1 
c 		if say tau~2 increase MAXTAU to 50
c		for sphere tau<3 
c   6: geom,  IGEOM=INT(geom) 
c      IGEOM=0 approximate treatment of radiative transfer using 
c	escape probability for a sphere (very fast method) 
c      IGEOM=1 slab; IGEOM=2 cylinder; IGEOM=3 hemisphere; IGEOM=4,5 sphere
c      input photons at the bottom of the slab, cylinder, hemisphere 
c	or center of the sphere 
c      (or from the central plane of the slab if cov_fact ne 1) 
c 
c      if IGEOM<0 then geometry defined by ABS(IGEOM) and 
c      sources of incident photons are isotropic and homogeneous 
c	IGEOM=-5 - sphere with the source of photons distributed 
c	according to the eigen function of the diffusion equation
c	f(tau')=sim(pi*tau'/tau)/(pi*tau'/tau) 
c	where tau' varies between 0 and tau. 
c
c   7: H/R for cylinder geometry only
c   8: cosIncl, cosine of inclination angle 
c      (if < 0 then only black body) 
c   9: cov_fac, covering factor of cold clouds 
c               if IGEOM=\pm 4,5 then cov_fac is dummy
