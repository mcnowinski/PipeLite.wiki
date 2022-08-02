```
batch_process(datapaths, outfolder, darkfolder, flatfolder, biasfolder)
    Batch process HDR images.
    -Information for which darks,flats,biases is available here: https://wiki.uchicago.edu/display/2HA/220118
    -The datapaths must contain the 2 dynamic range files for every image, i.e bin1H and bin1L in the filenames
    Inputs:
        -datapaths (optional list str): list of paths to data files (default: datapath from input.py)
        -outfolder (optional str): path to output folder (default: outpath from input.py)
        -darkfolder (optional str): path to dark folder (default: darkpath from input.py)
        -flatfolder (optional str): path to flat folder (default: flatpath from input.py)
        -biasfolder (optional str): path to bias folder (default: biaspath from input.py)
    Outputs:
        Saves HDR images to output path.
```

```
run_pipeline(folder)
    Runs the pipeline with the hotpix and astrometry steps
    on all the files in the directory.

    Inputs:
        -folder (str): The folder containing the files to be processed. (Default: outpath from setup.py)
        Note: Only HDR images will be processed by the pipeline

    Outputs:
        Saves HPX and WCS files in the outpath.
```

```
drizzle(filter, infolder, outfolder):
    Drizzles all WCS images in the output folder with given filters
    inputs: 
        - filter (optional lst str): list of filter strings to be drizzled. Will combine all images containing each filter into a single image.
        If not specified, will combine all images in the input folder
        - infolder (str): path to folder containing images to stack (default: outpath set in setup.py)
        Note: Infolder is set to outpath by default so it can take the output of the previous steps
        - outfolder (str): path to output folder (default: outpath set in setup.py)
    outputs:
        - Saves drizzled images to outpath
    example:
        drizzle(filter=['g-band','i-band'], infolder = out, outfolder = out) drizzles all images containing the strings "g-band" and "i-band" into their respective files
```
