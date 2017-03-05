In order to download MODIS data, you can do that by importing `get_modis` from `modis_downloader.py`:
```python
    import datetime
    username = "blah"
    password = "blah"
    platform = "MOTA"
    product = "MCD15A3H.006" # Give product name AND collection
    tiles = "h17v03" # Or as a list of tiles
    output_dir = "./"
    start_date = datetime.datetime(2000, 1,1)
    get_modis_data(username, password, platform, product, tiles, 
                   output_dir, start_date,
                   end_date=None, n_threads=5)
```