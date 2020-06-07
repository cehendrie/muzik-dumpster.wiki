
I based this packaging process off of the YouTube video "python packaging step 1" https://www.youtube.com/watch?v=NFpmPDIqQZw . The presenter walks through the steps of creating a trivial Python app and updating the app to be executable from the command line.

To start, I implemented the muzik-dumpster app as a simple cli application and was able to run it from the command line in a virtualenv using

$ python muzik-dumpster/musikdumpster.py -a -f tests/resource

This process of making changes and viewing the results worked fine and allowed me to "test" the app to the point where I was ready to create an executable to distribute to my other machines.

The video started off creating a library package that could be include in other applications before updating the app to be an executable. I'm going to skip right to the process for building the executable. To create the executable, a setup.py file is created in the root of the project. This file will be used to define the application's properties and configuration for building the executable.

https://github.com/cehendrie/muzik-dumpster/blob/master/setup.py

Hopefully, most of the properties defined in setup.py and their values are self explanatory (we can discuss the find_packages() helper later). The entry_points property is used to define the name of the executable and the location of the main method to run.

entry_points={'console_scripts': ['mdump=muzikdumpster.muzikdumpster:main']}

Once setup.py is created with the application's entry point, the application can be added to the local virtualenv to easy code changes and testing loop to continue with development.

$ sudo pip3 install -e .

Listing the Python packages will show the app exists the virtualenv name space.

$ pip3 list

> muzik-dumpster    1.0.0

And listing the location of the executable will show the app is the virtualenv.

$ which mdump

> /path/to/project/muzik-dumpster/.venv/bin/mdump

Now the application can be run from the command as an executable.

$ mdump -a -f tests/resource

The only caveat is the import statements need to be updated. This is a frustrating aspect of following this process (more from the the perspective that this seems like a bug). Either way, any refereences to application modules must be updated to use the . prefix in order for Python to "find" the modules. So, for example, in muzikdumpster.py (the main module in the application) the import statements to include the collection.py and fileobj.py in the main module require the . prefix.

from .collection import Collection
from .fileobj import FileObj

The downside to this change is the original way to run the application locally does not work.

$ python muzik-dumpster/musikdumpster.py -a -f tests/resource

This will now raise an error. The issue is minor since the app can now be run locally when changes are made using the executable mdump, it just grates me since that this change is required at all. Either Python can find the local module "collection.py" in the same directory as muzikdumpster or it can't. Ending rant now.

To package the app as a distributable executable, the following command is run (delete any "egg" information before generating the executable).

$ rm -rf muzik_dumpster.egg-info
$ python setup.py sdist

This will generate a tar file with the application's version in the file name in the newly created dist directory. The tar file can then be used to install the application in the global namespace.

$ cd
$ sudo pip3 install /path/to/project/muzik-dumpster/dist/muzik-dumpster-1.0.0.tar.gz

Going forward, when updates to the application are made and a new executable is required to incorporate the changes, update the setup.py "version", delete the egg information and generate a new tar file using the sdist parameter.




