Actions to realign full_mouse_cerebellum with BSB

particle placement in subvolumes: high pruning - let’s decide how to deal with it
NotImplementedError: Voxelization error: could not find the right amount of voxels. Try N +1
first solution: 
https://github.com/dbbs-lab/bsb/issues/226
added UBC connectome:
glomUBC and connection from multiple gloms (check the use of tags)
connections to and from UBC
updated PC parallel array algorithm (Silvia)
updated mossy_glom algorithm (with mossy as cells with position)
check parallel reconstruction


Analysis tools:
update an existing hdf5 scaffold
plotting
analysing connections and positions


Open improvements:
separating hemispheres (when there are) during connectivity (we could use tags?)
fiber bending is very slow: could we do some look-up-table approach for it?
