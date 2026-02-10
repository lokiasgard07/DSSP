How to get a DSSP image of a protein:

This is for the GROMACS 2019 version that contains the do_dssp

gmx do_dssp -f step5_center.xtc -s step5.tpr -o dssp.xpm -sc dssp.xvg -ssdump dssp.dat -n index.ndx -dt 0.1 -tu ns -xvg xmgrace

It will generate the XPM file, and that will convert into eps file:

To convert XPM to EPS, first make the m2p file for your convenience, which I have uploaded, and after that, give the command line below:

gmx xpm2ps -f dssp.xpm -o dssp.eps -di dssp.m2p -size 500
