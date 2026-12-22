# compps_conv
Convolution CompPS Version 4.01 - new treatment of power-law/hybrid distribution added

### Original code:
https://heasarc.gsfc.nasa.gov/docs/software/xspec/manual/node188.html by Poutanen & Svensson (1996)
	
### New treatment of power-law/hybrid distribution:
Juri Poutanen (2023)

### Implementation of convolution version:
Michal Szanecki (2023)

## Compilation and usage instruction:

1). Put the model files somewhere in Your home directory

2). Go to the <code><MODEL_FOLDER></code>, where <code><MODEL_FOLDER></code> is the path to the directory with the model files

3). Run <code>XSPEC</code>

4). Run the compilation script with: <code>XSPEC>@compile.xcm</code>

5). Load the model: <code>XSPEC>lmod comppsc <MODEL_FOLDER></code>
  
6). Usage example: <code>XSPEC>mo comppsc*bb</code>

## Parameters' description:

*number of model parameters: 11*

1: <code>Te</code>, electron temperature in keV
	 
2: <code>p</code>,  electron power-law index <code>N(gamma)=gamma^-p</code> or <code>N(beta)=(gamma*beta)^-p</code> (new treatment)
   
3: <code>gmin</code>,  minimum Lorentz factor gamma 

4: <code>gmax</code>,  maximum Lorentz factor gamma
* <small>if any of <code>|gmin|</code> or <code>|gmax|<1</code> then Maxwellian electron distribution with parameter <code>Te</code></small>
* if <code>Te=0</code> then power law electrons with parameters <code>p</code>, <code>gmin</code>, <code>gmax</code>
* if both <code>gmin</code>,<code>gmax>=1</code> but <code>gmax<gmin</code> then cutoff Maxwellian with <code>Te</code>, <code>p</code>, <code>gmin</code> (cutoff Lorentz factor) as parameters
* if <code>Te!=0</code>, <code>gmin</code>, <code>gmax>=1</code> then hybrid electron distribution with parameters <code>Te</code>, <code>p</code>, <code>gmin</code>, <code>gmax</code>
* **New treatment of power-law/hybrid distribution**: if <code>gmin<-1</code> then the power-law part of the distribution from <code>|gmin|</code> to <code>gmax</code> <code>~ (gamma*beta)^-p$</code> instead of <code>gamma^-p </code>

5: <code>tau-y</code>
* <code>if > 0</code>: tau, vertical optical depth of the corona 
* <code>if < 0</code>: <code>y=4\*Theta\*tau</code>

6: <code>geom</code>
* <code>geom=0</code>: approximate treatment of radiative transfer using escape probability for a sphere (very fast method)
* <code>geom=1</code>: slab
* <code>geom=2</code>: cylinder
* <code>geom=3</code>: hemisphere
* <code>geom=4,5</code>: sphere input photons at the bottom of the slab, cylinder, hemisphere or center of the sphere (or from the central plane of the slab if <code>cov_fact != 1</code>)
* if <code>geom<0</code> then geometry defined by <code>|geom|</code> and sources of incident photons are isotropic and homogeneous
* <code>geom=-5</code> - sphere with the source of photons distributed according to the eigen function of the diffusion equation <code>f(tau')=sin(pi\*tau'\*tau)/(pi\*tau'\*tau)</code> where <code>tau'</code> varies between 0 and <code>tau</code>. 

7: <code>H/R</code> for cylinder geometry only

8: <code>cosIncl</code>, cosine of inclination angle (<code>if < 0</code> then only seed photons traversing the medium) 

9: <code>cov_fac</code>, covering factor of cold clouds; <code>if geom=+/- 4,5</code> then <code>cov_fac</code> is dummy

10: cosmological Redshift

11: <code>f_sc</code>, covering fraction
* if <code>f_sc</code> between 0 and 1: returning <code>(1-f_sc)\*seed+f_sc\*comptonized</code> => 0: only seed photons; 1: comptonized photons (including direct seed photons passing through the corona)
* if <code>f_sc<0</code>: pure comptonized photons (seed photons traversing the medium excluded): returning <code>|f_sc|\*comptonized</code>

