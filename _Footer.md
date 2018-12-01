# Possible performance issues with the system
## Data Formatting

FlaskRESTPlus provides the fields module and the marshal_with() decorator which have fields that should not be specified in order. By default, fields order is not preserved as this has a performance drop effect. If one requires fields order
preservation, they can pass an ordered=True parameter to some classes or function to force order preservation.
