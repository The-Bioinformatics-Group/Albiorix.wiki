# Introduction [Work in progress]
Moving data to Albiorix in a secure way and storing it safely are important tasks that any user of the system should have at least some basic knowledge of. This post will discuss the following three subjects: 

* Downloading data from a remote server
* Safe storage of data
* Safely working with the data

### Download and safe storage
* On Albiorix, [create a SGE script](https://github.com/The-Bioinformatics-Group/albiorix/wiki/Running-an-analysis-on-Albiorix) with a `rsync` command that fetches the remote data and stores it in a place designated for longtime storage of data (e.g. `/nobackup/data4/DATA`). Good examples of how to run the "rsync" program can be found [here.](http://www.tecmint.com/rsync-local-remote-file-synchronization-commands/).
* Make sure the data is uncorrupted with the help of the md5 checksum files provided with the data.
* Write a `README.md` file that describes the data (when it was downloaded, where it was downloaded from, which project they belong to, which species they come from etc.)
* Compress the files if needed, with the `gzip` command.

