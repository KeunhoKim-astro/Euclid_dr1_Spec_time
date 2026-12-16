### 1. Install and Import Required Python Packages

This cell sets up the Python environment for accessing and analyzing Euclid DR1 data through the ESA Euclid Archive and DataLabs.

For a new ESA DataLabs environment, install or update the required packages (`astroquery` and `pyvo`) using the installation commands provided in the code cell. **Restart the Jupyter kernel after installation** to ensure the updated packages are loaded correctly.

The cell then imports the necessary Python libraries for querying Euclid catalogs, accessing FITS files, handling astronomical coordinates and units, analyzing spectra, and visualizing data.

**Note:** Package installation is generally required only when setting up a new environment or updating dependencies.

```python
#####-=-=-=-With a new ESA datalabs, execute the following -=-=-=-=-=-=
# !pip install astroquery pyvo astropy matplotlib
# !pip install --upgrade astroquery
# !{sys.executable} -m pip install --upgrade astroquery
# !{sys.executable} -m pip install pyvo
#####-=-=-=-With a new ESA datalabs, execute the following -=-=-=-=-=-=

import sys
# 1. Force-upgrade astroquery specifically within your notebook's kernel
####EXECUTE this line !{sys.executable} -m pip install --upgrade astroquery

# 2. Make sure pyvo is installed, as it is a critical dependency for ESA modules
####EXECUTE this line !{sys.executable} -m pip install pyvo
##And then RESTART the Kernel!!
from astroquery.esa.euclid.core import EuclidClass
from astropy.coordinates import SkyCoord
from astropy.table import Table
from astropy.io import fits
from astropy.wcs import WCS
from astropy.visualization import ZScaleInterval, ImageNormalize
import astropy.units as u
import matplotlib.pyplot as plt
import numpy as np
import getpass, os, time

#from astroquery.esa.euclid import Euclid
import pandas as pd
from astropy.table import Table, join, unique


# importing necessary packages
import os
import numpy as np
import astropy.units as u
from astropy.io import fits
from astropy.table import QTable
import specutils
from astroquery.esa.euclid.core import Euclid
import time

%matplotlib inline
import matplotlib.pyplot as plt
from astropy.visualization import astropy_mpl_style
plt.style.use(astropy_mpl_style)
```


### 2. Log In to the Euclid Archive

This cell initializes a connection to the Euclid Archive using the `IDR` environment and authenticates the user with their Euclid account credentials.

Enter your Euclid username and password when prompted. The password is entered securely using `getpass`, which prevents it from being displayed in the notebook.

Successful authentication allows access to the Euclid DR1 data products available to your account.

```python
#=-=-=-=-=-=-=-=-=-=-=Logging to access dr1=-=-=-=-=-=-=-=-=-=
Euclid = EuclidClass(environment='IDR')
username = input("Euclid username: ")
password = getpass.getpass("Password: ")
Euclid.login(user=username, password=password)
```


## 3. Retrieve the tile index and associated information for a given object_id

```python
object_id = 2753991741663392196

query = f"""
SELECT
    dr1spe.datalabs_path,
    dr1spe.file_name,
    dr1spe.hdu_index,
    dr1spe.lambda_range
FROM dr1.spectra_source AS dr1spe
WHERE dr1spe.source_id = {object_id}
"""

job = Euclid.launch_job_async(query)
res = job.get_results()
res
```


## 4. The last component of datalabs_path contains the tile_index, which is needed to retrieve the reference time associated with the tile. Let's extract it.

```python
tile_index = int(res["datalabs_path"][0].split("/")[-1])

print(f"Tile index: {tile_index}")
```


## 5. Save all tile index information from dr1.mer_final_catalogue

```python
query = """
SELECT
    tile_index_list,
    reference_observation_date_time,
    first_observation_date_time,
    last_observation_date_time
FROM dr1.mer_final_catalogue
"""

job = Euclid.launch_job_async(query)

if job is not None:
    mer_final_info = job.get_results()

    print("Total retrieved rows:", len(mer_final_info))
    display(mer_final_info)
```


## 6. Retrieve the observation date and time, including the first and last observation times.

```python
matched = mer_final_info[
    mer_final_info["tile_index_list"] == tile_index
]

print(f"Tile index: {tile_index}")
print(f"Number of matches: {len(matched)}")

display(matched)
```
