The JSON snapshot file contains minimal information for rebuilding the cache at a certain time point, and does **NOT** contain any information about the history stack.

With human readability in mind, snapshot is in JSON format and only contains references to .csv file instead of the actual data, thus should strictly be used be for local snapshots. For permanent and transferrable storage, `dump` function (will be implemented in future revisions) should be used instead of `snapshot` function. 

# JSON snapshot format v2

    {
        "assets": {     // 
            ".csv/path/in/filesystem":[  // Absolute path to .csv path in filesystem
                [batch, subbatch, truncation],  // Info of a single curve
                [batch, subbatch, truncation],
                ...
            ],
            ...,
        }
        "config": {    // Configuration, same format as that of config.json
        },
        "metadata":{
            "notes": "Lorem ipsum",    // A user defined plain text note
        },
        "version": 2    // JSON snapshot format version
    }

To contain extra data (config, metadata etc), the hierarchy of original JSON snapshot format is now adjusted to allow better expandability. Description for curves is now moved into `assets`, which breaks interchangeability with the legacy format. This is addressed by the addition of a `version` key, which have a value of 2 and can only have a value of 2. Mechanism for processing snapshot files with the legacy format will be retained, and any file without the `version` key will be processed by the legacy mechanism.

# JSON snapshot format (legacy)

Format of the JSON snapshot file (.json) is as follows:

    {
        ".csv/path/in/filesystem":[  // Absolute path to .csv path in filesystem
            [batch, subbatch, truncation],  // Info of a single curve
            [batch, subbatch, truncation],
            ...
        ],
        ...
    }


