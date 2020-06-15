This is a glossary for some related concepts organized by topics.

## Sample related
* `Batch`: A collection of actual samples and corresponding stress-strain curves. Which curve belongs to which 
* `Subbatch`: One single sample and the corresponding stress-strain curve belongs to one batch.
* `Truncation`: TenTackle allows users to truncate the stress-strain curve at a certain point and drop everything behind this point, which comes in handy when sometimes the data after a certain point is not useful (e.g. excess data recording due to sample break was not detected by the system). The `truncation` point is a percentage value which indicates where exactly should a curve should be truncated. 

## System
* Cache: Before you can start plotting and analyzing, you have to decide the collection of curves you will be working on (plot, analyze, etc.). You pick the curves, and TenTackle extracts curves data from .csv files, and save them to a temporary storage called "cache". All plotting and analysis action will be only be applied to the curves that have been cached.
* Import: The action of putting curves data into the cache is called import. Import can be done by the "open" command in interactive CLI mode, and the import dialog in GUI mode.
* JSON snapshot files: JSON snapshot files are files for keeping the status of cache at a certain time point. You can save your current status of cache to a snapshot file, and start from there the next time so you don't have to import everything from .csv files again.