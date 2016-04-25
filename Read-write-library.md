**INCAR_Write.m**    
INCAR vasp input write  

**KPOINTS_Write.m**    
KPOINTS vasp input write  

**OSZICAR_READ.m**    
OSZICAR vasp output read  

**OUTCAR_Vib_Freq_Vec_Read.m**    
OUTCAR vibrational frequency/vector read  
 
**POSCAR_Write.m**  
POSCAR vasp input write (compatible with CONTCAR)  

**POTCAR_Write.m**  
POTCAR vasp input write  

**QSUB_Write.m**  
batch submission file write for squidward  

**VASP_Config_Read.m**  
POSCAR/XDATCAR vasp output read  

**VASP_NEBoutput_to_XTD.m**  
Read NEB output and write animation file (xtd)  

**VASP_vib_read.m**  
overarching function for convert vibrational freq calculations to materials studio animation file and print frequencies  

**VASPoutput_to_XSD_XTD.m**  
overarching function that converts CONTCAR/POSCAR/XDATCAR to materials studio file  

**XSD_Read_grep.m**  
read materials studio file. use grep function  

**XSD_Read_html.m**  
read materials studio file. use html reading function that MATLAB has. Significantly slower than one using grep, but more reliable for reading other infos that grep does not read as object is outputted.  
XSD_to_VASPinput.m: overarching function that converts xsd to vasp input.  

**XSD_Write.m**  
write XSD material studio file using html function in matlab  

**XTD_Write.m**  
write XTD material studio animiation file using html function in matlab  

**XYZ_Read.m**  
read xyz file.  

**XYZ_Write.m**  
write xyz file.  