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
