The go-consequences repository is intended to provide computational solutions for consequences calculations used to support natural resources analysis. The project is intended to be scalable to a national scale leveraging cloud computing.

There are three main components to the library:
* consequences.Receptor
* hazards.Hazard
* consequences.Result

This library allows a flexible combination of consequence receptors with hazards to create a result. 

# consequences.Receptor
A consequences receptor is an interface that fulfills the method Compute with an injected hazard and produces a consequences result. There are currently three implementations of consequences receptors, StructureDeterministic, StructureStochastic, and Crop. Any object that implements the Receptor interface can be used with the other interfaces in the library.

# hazards.Hazard
A hazard is an interface that describes damage driving parameters of a hazard. For instance, in flooding at structures the damage driving parameter is typically depth. A DepthHazard has been implemented to describe that specific hazard. Hazards must implement a method called Parameter which produces a HazardType. A HazardType is a byte flag describing all of the parameters that the hazard implements. This allows an easy set of queiries on the hazard to determine if it is capable of creating a consequence result at a consequence receptor. 

# consequences.Result
A consequence result is a struct that has a list of string that represent the names of the outputs provided by a compute on a consequences receptor for a given event. The struct also contains the results as a list of empty interface. This allows for a data table like structure that provides a fairly flexible implementation of outputs for a consequences receptor compute.

There are three other important elements in the library that facilitate the interaction of the above components.
* consequences.StreamProvider
* consequences.ResultsWriter
* hazards.HazardProvider

# conseuqences.StreamProvider
A stream provider is an interface that provides a way to iterate over a consequences.StreamProcessor func by consequence.Receptor. The StreamProvider provides a way to iterate over consequence.Receptors ByFips code or ByBBox. This allows for a query by standard FIPS code (state, county, census tract, census block, etc.) or by a rectangular query. 

# consequences.ResultsWriter
A consequences.ResultsWriter is an interface that implements the basic interface associated with IO.WriteCloser. 