## First Steps | Linux ##

1. **Clone Repository** 

   First we need to clone the repository, and pull in the submodules 
   ```
   git clone https://github.com/pmlrsg/GISportal.git GISportal
   cd GISportal
   ```

2. **Install Dependencies**

    The following dependencies will need to be installed by your package manager (for example, yum). Some of the names may be different depending on your system, we use Fedora. Some may already be installed.
    ```
    yum install nodejs  npm  redis  ruby  gdal  libjpeg-turbo  freetype-devel  libpng-devel  hdf5-devel  \
        netcdf-devel  python-devel  python-pip  python-pillow-devel  python-requests  python-pandas  python-jinja2
    ```

    **A note about numpy**: Depending on your host OS and how up to date your package manager sources are you may need to update your version of numpy. For example, Centos7 currently has version 1.7.1, and Fedora 21 offers 1.8.2, however, there was a change to the way that masked arrays are handled that was introduced in version 1.8.3. You can check which version you have by running the following in Python:
    ```
    import numpy
    numpy.version.version
    print(numpy)
    ```
    This will give you the version number and the installation location. If you have **version number < 1.8.3** you will need to delete the folder where it is installed and install via `pip` which has a more recent version:
    ```
    pip install numpy
    ```
    We also need to install all the required libraries. This can be done in a few ways, the easiest using **pip**. This will probably need sudo permissions.
    ```
    pip install bokeh owslib shapely netCDF4 
    ```


3. **Build JavaScript/CSS**  

    **Install SASS**

    To compile the CSS for the project we use SASS. This relies on a ruby gem called sass.

    ```
    sudo gem install sass
    ```

    For production, JavaScript and CSS should be minifed; the application is configured to offer compressed files unless you tell it to use `dev` mode. The build mechanism uses Grunt, which first needs to be installed. 

    Make sure you have Grunt CLI tools
    ```
    npm install -g grunt-cli
    ```
    Install the Node.js application modules
    ```
    npm install
    ````
    To build in **production** mode; this uses minified javascript and CSS
    ```
    grunt
    ```
    To build in **development** mode; this uses uncompressed javascript and CSS that can easily be debugged
    ```
    grunt dev
    ```

4. **Start Redis**

    The application uses Redis to store information when the collaboration features are being used. This needs to be running in order for the application to start
    ```
    systemctl enable redis
    systemctl start redis
    ```

5. **Run the application**

    At this point you should have everything you need to start the application
    ```
    node app.js
    ```
    You can check the application is running by going to `http://localhost:6789/` This will give you basic functionality and the ability to add new WMS layers, but if you want to use the application's collaboration features and/or allow users to upload and save geometry files you will need to setup a configuration file...

6. **Creating a configuration file**
    
    The application configuration files are created in `config` and the easiest way to create one is to use the [install script](https://github.com/pmlrsg/GISportal/wiki/Installation-Script); run:
    ``` 
    ./install.sh
    ```
    and following the prompts to create a config file. The resulting config file will be created in `config/site_settings/<domain>/config.js` - you should keep a backup of this file. Have a look in `config_examples/config.js` for additional optional configuration options that can be used to change the behviour of your version. 

7. **On-going maintenance**

    During normal use of the application users can upload shape files, CSV files and various geometry files to identify their region of interest. Eventually, these are stored in `/config/site_settings/<domain>/user_<email_address>` but whilst they are being uploaded and converted they are stored in `uploads`. If the conversion to GeoJSON fails for any reason then the uploaded file is not deleted; you may want to periodcally delete everything from this folder.

    If a user requests a plot the resulting plot files are stored in `html/plots`; this folder can grow to be very large and you may want to periodically delete things from this directory too. During the plot creation a netCDF file is created in `/tmp` to holde the data for the requested area; these should be deleted regularly too. 

    You could add a crontab entry to cover each of these tasks:
    ```
    0 2 * * * find /path/to/GISporal/uploads/ -mtime +1 exec rm -rf {} \;
    0 2 * * * find /path/to/GISporal/html/plots -mtime +1 exec rm -rf {} \;
    0 2 * * * find /tmp -name "*.nc" -mtime +1 exec rm -rf {} \;
    ```
