Welcome to the gis_utils wiki!


WIP:
- [ ] function receives a sentinel2 folderpath and list of channel indices and returns list of paths to channel files
- [ ] function receives a sentinel2 folderpath and list of channel indices and destination path and moves those 
- [ ] `get_metadata_s2(folder_path: Path, ch_index: int = 0) -> dict`\
    function receives a sentinel2 folderpath and channel index and returns metadata of that channel
- [ ] `read_geom_as_array(geom_file, ref_file) -> np.array`

- [ ] `make_inf(raster_folder, channels, aoi_file=None)`
- [ ] `cut_by_aoi(raster_folder, channels, aoi_file)`




wanna make it more as a pipeline of functions

https://stackoverflow.com/questions/45434948/pipeline-of-functions-scala


FAQ:
copy data from one server to another:
 use scp