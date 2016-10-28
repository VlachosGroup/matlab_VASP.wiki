This package take advantage of object, mol_data, that is compatible with python ASE atom objects. Here are the fields and explanations:

| property | description |
| --- | --- |
|positions |(natoms, 3 coordinate) array that contains positions | 
| chemical_symbols | (natoms)  cell that contains chemical symbols |  
| unique_elements | lists unique elements |
| freeze | (natoms) logical array that specifies whether atom is frozen or not | 
| cell | ( 3vector, 3coordinates) array of basis vector lattice: string showing how positions are written. 'direct' for fractional coordinate, 'Cartesian' for absolute |
| coordinate positions | (image#, natoms, 3 coordinate) array that contains positions for various images. Used for XDATCAR/NEB output reading and vibrational vector visualiation |  
| connectivity | (natoms, natoms) array of connectivity matrix based on the bonds shown in materials studio xsd file |