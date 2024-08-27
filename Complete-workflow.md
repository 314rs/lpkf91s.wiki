To use the LPKF 91S milling machine I found the following workflow to perform quite well.

1. create the PCB (e.g. in KiCad)
1. export the Gerber files of all the layers, outlines, etc.
1. generate g-code files with [FlatCAM](http://flatcam.org/) or alternatively [Line Grinder](https://ofitselfso.com/LineGrinder/LineGrinder.php).
    - FlatCAM does not create arcs but interpolates them with short line segments which leads to a kind of stuttering on the machine.
    - Line Grinder is more limited than FlatCAM. But Line Grinder supports arcs (tested) and potentially double sided PCBs (not tested yet). 
1. convert the g-code to HPGL using **hpgl2gcode**
1. send the HPGL to the milling machine using **hpgl2serial**

There is no nice solution to machine double sided PCBs yet.
