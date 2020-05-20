When TenTackle startups, it looks for a `config.json` in the same directory as the `main.py` to set up some basic parameters which are not changed during runtime. If the `config.json` is not found, TenTackle fallbacks to use embedded parameters in the code.

The format of `config.json` is as follows:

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
* Axis: settings for the X and Y axis in the stress-strain plot.
    * `y_unit`: *string*, the unit of Y axis
    * `y_scaling`: *float*, coefficient of scaling of Y axis, can be calculated by 1 U/1 MPa, in which U is the unit to be used. For example, if the unit of Y axis is `kPa`, then the X scaling should be `0.001`, which means the X value will be scaled up for 1000 times.
    * `x_unit`: *string*, the unit of X axis
    * `x_scaling`: *float*, coefficnent of scaling of X axis, can be calculated by 1 U/1 a.u., in which U is the unit to be used. For example, if the unit of X axis is `%`, then the X scaling should be `0.001`, which means the X value will be scaled up for 1000 times.
* Font: settings for fonts used in the stress-strain plot (CLI mode only)
    * `weight`: *string*, font weight, either `bold` or `regular`
    * `size`: *integer*, font size in `pt`
* Regression: parameters for Young's modulus calculation by linear regression.
    * `start`: *float*, a strain value in a.u.. Data point with the same stress will be used as starting point of the interval to be processed by linear regression.
    * `end`: *float*, a strain value in a.u.. Data point with the same stress will be used as ending point of the interval to be processed by linear regression. For example, when start is set to `0.001` and `0.01`, data points between strain interval [0.001 (0.1%), 0.001 (1%)] will be processed by linear regression, the slope will be the Young's modulus, and the intercept will be dropped.
