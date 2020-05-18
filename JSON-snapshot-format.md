The JSON snapshot file contains minimal information for rebuilding the cache at a certain time point, however does not contains any information about the history stack.

Format of the JSON snapshot file (.json) is as follows:

    {
        ".csv/path/in/filesystem":[  // Absolute path to .csv path in filesystem
            [batch, subbatch, truncation],  // Info of a single curve
            [batch, subbatch, truncation],
            ...
        ],
        ...
    }

To make it human readable, snapshot is in JSON format and only contains references to .csv file instead of the actual data, thus should strictly be used be for local snapshots. For permanent and transferrable storage, `dump` function (will be implemented in future revisions) should be used instead of `snapshot` function. 