Here there is a list of known issues, with the hope that they will be helpful. 
Please report any issue using the [GitHub platform](https://github.com/alesssia/YAMP/issues).

* the `--prefix` option can't contain a `#`. If you use it, the pipeline will terminate early with no error message (Thanks to [Will Rowe](https://github.com/will-rowe) for pointing it out [here](https://github.com/alesssia/YAMP/issues/6)) 
* if you are using the `sequencing_artifacts.fa` resources we made available through [Zenodo](https://zenodo.org/record/1068229#.Wh7a3rTQqL4), and a BBmap version higher than 37.52, please be aware that the `contam_15` sequence contains a `P` char that your version of BBmap would not be able to process. To solve the issue you can either
	 1. downgrade BBmap, 
	 2. substitute the `sequencing_artifacts.fa` file you found in the Zenodo archive with that made available with your (newest) BBmap version (you can find it in the BBmap archive, downloadable [here](https://sourceforge.net/projects/bbmap/)),
	 3. edit the `sequencing_artifacts.fa` file using the BBmap command `fixjunk` (or remove the offending `P`)
	 
  Thanks again to [Will Rowe](https://github.com/will-rowe) for pointing it out [here](https://github.com/alesssia/YAMP/issues/6)) 
