When TenTackle startups, it looks for a `config.json` in the same directory as the `main.py` to set up some basic parameters which are not changed during runtime. If the `config.json` is not found, TenTackle fallbacks to use embedded parameters in the code.

The format of `config.json` is at follows:

    {
        "axis":{
            "y_unit": "MPa",
            "y_scaling": 1,
            "x_unit": "%",
            "x_scaling": 0.01
        },
        "font":{
            "weight" : "bold",
            "size"   : 12
        },
        "regression":{
            "start": 0.001,
            "end": 0.01
        }

    }

Reference:
* Axis:
    * `y_unit`: string, the unit of Y axis