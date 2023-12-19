# Background
The go-consequences repository is a computational engine, more like a library than something that should be run. Generally, a library would call go-consequences to compute a result. Users have requested a simple way to run go-consequences. The main.go file was rewritten to run from a simple config file to enable easier running of the library for testing purposes.

## Approach
The code was containerized. To make the container work, the user will need to mount a local directory to the container when it runs. That will allow the user to inject a depth grid, and also to gain access to the output when go-consequences writes it. Two things need to be done, data needs to be organized locally, and the user needs to plan what the path inside the go-consequences container will be at compute time. An easy path inside of the container is just /data.

## Local resources
1. Build a local directory that contains the depth grid you want to run in WGS84 (EPSG:4326)
2. Create a config.json file that defines the anticipated directory path
3. Define the output result file in the anticipated directory path

### Config file
A config file should look something like this. 

In this example the structure provider type is the NSIAPI, alternative sources are geopackage (GPKG) and shapefile (SHP). The other two sources require additional fields. Additionally the user can provide an externally sourced occupancy type file. 

A config file needs a hazard provider, currently the depth parameter is the only parameter supported, but a path to the tif (in the mounted directory) needs to be defined. The local file needs to live in the local file in the same relative directory as config.

The config also needs a results writer defined, in this case the type is json, but geopackage or shp are also options. The file name needs to be provided in the same directory as the config and json file. This file will get created by go-consequences when the container gets run.

```json
{
    "structure_provider_info": {
        "structure_provider_type": "NSIAPI"
    },
    "hazard_provider_info": {
        "hazards": [
            {
                "hazard_parameter_type": "depth",
                "hazard_provider_file_path": "/data/clipped_sample.tif"
            }
        ]
    },
    "results_writer_info": {
        "results_writer_type": "JSON",
        "output_file_path": "/data/results2.json"
    }
}
```

## Running the container
Assuming the user has the docker daemon on their machine. Open a commandline interface. The assumption is that you have a local directory with the config and depth grid in it. in the case below it is C:\Temp\go-consequences. That is being mounted in the container to /data (which should agree with the contents of the json config file above). Then define the container name as williamlehman/go-consequences:v0.0.1, run the command ./main and provide the single argument that points to the config file (e.g. /data/config.json).
Run this command:
```
docker run --mount type=bind,source="C:\Temp\go-consequences",target=/data williamlehman/go-consequences:v0.0.1 ./main "/data/config.json"
```