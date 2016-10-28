Scripts in Main folder contains several frequently used function that uses the library scripts:

| file (*.m) | description |
| --- | --- |
| XSD_to_VASPinput_opt_vib.m | convert xsd to vasp input including geometric optimizationa and vibrational frequency calculation  |
| xyz_to_VASP.m | convert xyz file to POSCAR/CONTCAR file |  
| VASP_to_XSD_XTD.m | convert VASP output (CONTCAR/POSCAR/XDATCAR) to materials studio file (XSD)  |
| VASP_analyze_vib.m | read vibrational frequency calculation and print frequencies, and visualize vibrations using animation |
| switch_hcp_fcc.m | switches fcc/hcp sites for the adsorbate |
| remove_energy_from_name.m | VASP_to_XSD_XTD.m function is capable of putting total energy at the end of xsd file name. This script remove those energy at the end of the file name. |  
| read_Eng.m | reads OSZICARs in the specified folder and print energies. |  
| Metal_transumute.m | change element and basis vector of metal bulk cell |
| get_name.m | find all xsd files in the specified folder. |
| Create_VASP_LC_optimization.m | create lattice constant optimization calculations for VASP |
| categorize_JA_list_4_vib.m | creates two separate jobarray job list files for one with under 16 adsorbate atoms that is capable of running under 8 hours limit on farber (so you can use high-throughput standby queue) and over 16 adsorbate atoms to others. |
