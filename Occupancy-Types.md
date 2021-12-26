Occupancy types are utilized to define the characteristics of a group of structures in a structure inventory. An example would be single family residential structures with one story and no basement. The default name for that class of structures is called "RES1-1SNB" or "Residential 1, one story no basement". Structures in this grouping are generally similar in their susceptibility to structure and content damages from natural hazards.

For any inventory there is likely a variety of occupancy types that describe the main groupings of structures for the structure inventory. The go-consequences library comes with a default set of approximately 40 occupancy types. The list of occupancy types are described by the struct **OccupancyTypesContainer**. This struct simply exists to provide a single struct to manage access to the map of occupancy types based on the names stored in the structure inventory. The high level organizational struct stores a map of string (the name of the occupancy type) and an **OccupancyTypeStochastic**. The occupancy type is stored as an OccupancyTypeStochastic to allow attributes of the occupancy type to be stored as distributions. From an OccupancyTypeStochastic an **OccupancyTypeDeterministic** can be generated based off of a random sample or off of the central tendencies of the distributions that represent the occupancy type.

An OccupancyTypeStochastic is described by the following attributes:
* A name
* A map of string and DamageFunctionFamilyStochastic

The string representation in the map is for a **_component_** of an occupancy type, this allows a variety of damage function families to be described for various components that compose an occupancy type. Examples are "structure", "contents", "car", or "other". 

A **DamageFunctionFamilyStochastic** contains a map of hazard.Parameter and a DamageFunctionStochastic. The hazard.Parameter represents a compound hazard for example, Depth and Salinity, or Depth Salinity and MediumWave, or only Depth. This allows a variety of damage functions to be stored (with uncertainty) for each component of an occupancy type.

A DamageFunctionStochastic stores:
* A source
* A damage driving parameter
* An UncertaintyPairedData

The source describes where the damage function comes from, (e.g. the USACE Economic Guidance Memorandum for Single Family Residential structures, or the FEMA coastal PFRA curves). The damage driving parameter signals the type representation on the x axis of the uncertainty paired data function, the y value is always a continuous distribution of percent damage. An example DamageFunctionStochastic is serialized below in JSON format, in this case the y distributions are defined by a trangular distribution and the damage driving parameter is erosion.

```
{
	"source": "NACCS Coastal Erosion Contents Curve bhrercn",
	"damagedriver": "erosion",
	"damagefunction": {
		"xvalues": [10, 20, 30, 40, 50, 60, 70, 80, 90, 100],
		"ydistributions": [{
			"type": "TriangularDistribution",
			"parameters": {
				"min": 0,
				"mostlikely": 0,
				"max": 0.5
			}
		}, {
			"type": "TriangularDistribution",
			"parameters": {
				"min": 0.5,
				"mostlikely": 1,
				"max": 2.25
			}
		}, {
			"type": "TriangularDistribution",
			"parameters": {
				"min": 0.5,
				"mostlikely": 1.75,
				"max": 4.5
			}
		}, {
			"type": "TriangularDistribution",
			"parameters": {
				"min": 0.5,
				"mostlikely": 4.7,
				"max": 5.5
			}
		}, {
			"type": "TriangularDistribution",
			"parameters": {
				"min": 0.75,
				"mostlikely": 4.8,
				"max": 6.5
			}
		}, {
			"type": "TriangularDistribution",
			"parameters": {
				"min": 0.75,
				"mostlikely": 5,
				"max": 8
			}
		}, {
			"type": "TriangularDistribution",
			"parameters": {
				"min": 0.75,
				"mostlikely": 7.25,
				"max": 9
			}
		}, {
			"type": "TriangularDistribution",
			"parameters": {
				"min": 1,
				"mostlikely": 7.85,
				"max": 10
			}
		}, {
			"type": "TriangularDistribution",
			"parameters": {
				"min": 2,
				"mostlikely": 8,
				"max": 11
			}
		}, {
			"type": "TriangularDistribution",
			"parameters": {
				"min": 3.5,
				"mostlikely": 8,
				"max": 11
			}
		}]
	}
}
```