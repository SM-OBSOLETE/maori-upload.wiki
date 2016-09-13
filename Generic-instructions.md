## Software

* msConvertGUI (Proteowizard release 3.0.6938)
* imzmlConverter v.1.1.0

## Notes

* The method described below is only suitable for **rectangular** images (see [imzmlConverter documentation](http://www.cs.bham.ac.uk/~ibs/imzMLConverter/) for non-rectangular). 
* msConvert command line tool is also available, see msConvert documentation to perform equivalent steps.

## Steps

1. Open **msConvertGUI**
<br/>![](images/msconvert-gui.png)
2. Add file(s)
  1. `Browse` → `Select files` → `OK`
  2. `Add`
3. Use the following settings:
  * Output format: mzML
  * Binary encoding precision: 32-bit (optional, 64 bit also fine)
  * Compression: none
  * Filters: select `Peak Picking` from the drop-down, check the `Prefer Vendor` box, then click `Add`
4. Click `Start`
5. If you have multiple `.raw` files each containing a single row, repeat steps 2–4 for each of them.
5. Launch **imzmlConverter** (from `run.bat` file)
<br/>![](images/imzmlconverter-gui.png)
6. Click `Add` and select all the created mzML files
7. Select the correct file organisation, `Image per file` (single `.raw`) or `Row per file` (each `.raw` contains a single row)
8. Input image dimensions (numbers of pixels in *x* and *y* directions)
9. Add additional metadata using tabs at the top
10. Press `Convert` button and select the destination file.


