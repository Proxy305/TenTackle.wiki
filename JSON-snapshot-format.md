The JSON snapshot file contains minimal information for rebuilding the cache at a certain time point, however does not contains any information about the history stack.

Format of the JSON snapshot file (.json) is as follows:

    {
        ".csv/path/in/filesystem":[
            [batch, subbatch, truncation],  // Info of a single curve
            [batch, subbatch, truncation],
            ...
        ],
        ...
    }