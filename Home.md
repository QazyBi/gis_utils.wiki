Welcome to the gis_utils wiki!


WIP:
- [ ] function receives a sentinel2 folderpath and list of channel indices and returns list of paths to channel files
- [ ] function receives a sentinel2 folderpath and list of channel indices and destination path and moves those 
- [ ] `get_metadata_s2(folder_path: Path, ch_index: int = 0) -> dict`\
    function receives a sentinel2 folderpath and channel index and returns metadata of that channel
- [ ] `read_geom_as_array(geom_file, ref_file) -> np.array`

- [ ] `make_inf(raster_folder, channels, aoi_file=None)`
- [ ] `cut_by_aoi(raster_folder, channels, aoi_file)`
- [x] `download_from_minio` threaded downloading
- [ ] integration of `lovely_tensors` to the pipeline. Tensor statistics will be logged, printed channel info, histograms, percentiles etc. (https://pypi.org/project/lovely-tensors/0.1.6/)





wanna make it more as a pipeline of functions

https://stackoverflow.com/questions/45434948/pipeline-of-functions-scala


Side-project-idea:
telegram bot to copy files to servers. Use case: often people send data via telegram and I want to either make an inference or do some processing, but I need to download that data and transfer it to my server. Sometimes I have bad internet connection, thus it would be better if data was travelling from telegram to the server without me downloading it. This can be achieved via telegram bot which is hosted in one of the servers and does data management.

- bot should also warn if there are not enough places
- bot can save files into multiple servers
- bot can download data from s3 links to specified servers

*additional functionality
- bot can preprocess the data by given preprocessing pipeline specification using .yaml file
  - maybe it can even store those .yaml files as templates
  - also it can make a preview of the output files
  - ...


FAQ:
copy data from one server to another:
 use scp