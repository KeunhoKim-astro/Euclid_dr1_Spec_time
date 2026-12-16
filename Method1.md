### 1. Install and Import Required Python Packages

This cell sets up the Python environment for accessing and analyzing Euclid DR1 data through the ESA Euclid Archive and DataLabs.

For a new ESA DataLabs environment, install or update the required packages (`astroquery` and `pyvo`) using the installation commands provided in the code cell. **Restart the Jupyter kernel after installation** to ensure the updated packages are loaded correctly.

The cell then imports the necessary Python libraries for querying Euclid catalogs, accessing FITS files, handling astronomical coordinates and units, analyzing spectra, and visualizing data.

**Note:** Package installation is generally required only when setting up a new environment or updating dependencies.

```python
#####-=-=-=-With a new ESA datalabs, execute the following -=-=-=-=-=-=
!pip install astroquery pyvo astropy matplotlib
!pip install --upgrade astroquery
!{sys.executable} -m pip install --upgrade astroquery
!{sys.executable} -m pip install pyvo
#####----------------------------------------------------------------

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


### 3. Retrieve Euclid DR1 Spectrum File Information for a Selected Object

This cell queries the Euclid DR1 `dr1.spectra_source` catalog to retrieve spectrum file information for a galaxy identified by its `object_id`.

Specify the desired `object_id` to retrieve the corresponding file path (`datalabs_path`), file name (`file_name`), HDU index (`hdu_index`), and grism wavelength range (`lambda_range`).

The query is executed asynchronously through the ESA Euclid Archive. The results may include both red-grism (`RGS`) and blue-grism (`BGS`) spectra, if available for the selected object. These results will be used in the following cells to locate and access the corresponding FITS spectra.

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


### 4. Select the Grism and Access the Corresponding Spectrum File

This cell selects the desired Euclid grism spectrum for the previously specified object. Set `grism` to `"RGS"` for the red grism or `"BGS"` for the blue grism (for Deep fields).

Using the query results from the previous cell, the code identifies the corresponding FITS file path (`datalabs_path` and `file_name`) and HDU index (`hdu_index`), which specifies the location of the object's spectrum within the FITS file.

The selected FITS file is then opened using Astropy, and its full file path is displayed for reference.

```python
# Select grism: "RGS" (red) or "BGS" (blue)
grism = "RGS"

# Select the corresponding spectrum
source4_info = res[res["lambda_range"] == grism]

# Get file path and HDU index
source4_filepath = (
    source4_info["datalabs_path"][0]
    + "/"
    + source4_info["file_name"][0]
)

hdu_index = int(source4_info["hdu_index"][0])

# Open FITS file
hdul = fits.open(source4_filepath)

# Display information
print(f"File path: {source4_filepath}")
```


### 5. Identify the Spectrum HDU and Extract Its Identifier

This cell identifies the Header/Data Unit (HDU) containing the selected object's spectrum within the FITS file.

Using the `hdu_index` retrieved from the previous query, the code displays the object ID, selected grism, HDU index, and HDU name.

The numerical identifier preceding `_COMBINED1D_SIGNAL` in the HDU name is then extracted and stored as `hdu_number`. This identifier is used in subsequent cells to locate the corresponding individual dither spectra and retrieve their observation metadata.

```python
hdu_index = int(source4_info["hdu_index"][0])

with fits.open(source4_filepath) as hdul:
    print(f"Object ID: {object_id}")
    print(f"Grism: {grism}")
    print(f"HDU index: {hdu_index}")
    print(f"HDU name: {hdul[hdu_index].name}")
    hdu_number = int(hdul[hdu_index].name.split("_")[0])
    print(hdu_number)
```
