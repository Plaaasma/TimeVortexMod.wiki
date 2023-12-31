These are functions you can call using the computercraft peripherals api.

enableThrottle(String redundant) returns -> String     This function doesn't take any specific arguments, you can input anything you want as long as it's a string and the throttle will be enabled.

setCoords(String coords) returns -> String     This function takes a string in the format of "123 69 -420" and sets the coordinates accordingly, it will return a string that says "false" if you didn't format it correctly.

setDimension(String dimension_name) returns -> String     This function takes the lowercase id of a dimension and sets it accordingly for example the overworld is "overworld" and the end is "the_end" you can find a list of the dimension names by typing "/execute in " and looking at the recommended options. Simply use everything after the colon. The returned string just tells you what you set it to.