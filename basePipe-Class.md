# basePipe Class

Pipelines in LHF are usually auto-configured based on the mode argument provided at runtime. This mode can be overridden to allow for custom pipelines to be created and tested based on user need beyond the provided modes.

Every pipeline inherits the basePipe class which defines the standard input and output methods to execute and retrieve data from the pipe. See the pipePacket page for definition of the data passed into and retrieved from each pipe function.

***
# Virtual Functions

The basePipe class defines several virtual functions to be overridden by a designed pipe class.

```
virtual bool configPipe(std::map<std::string, std::string>);
virtual pipePacket runPipe(pipePacket);
virtual void outputData(pipePacket);
```

## basePipe::configPipe
A created pipeline that inherits the basePipe class must have a configPipe function to grab relevant configurations from the std::map object passed. This may include the dimensions, maxEpsilon, whether to use special arguments, or other controlling parameters needed for the pipeline.

To find an argument that is not required, use:
```
auto pipe = configMap.find("debug");
if(pipe != configMap.end())
    debug = std::atoi(configMap["debug"].c_str());
```

To find a required argument, use:
```
pipe = configMap.find("epsilon");
if(pipe != configMap.end())
    maxEpsilon = std::atof(configMap["epsilon"].c_str());
else return false;
```

Returning false indicates the configuration was unsuccessful and will not allow the pipe function to be executed.

## basePipe::runPipe

(TODO)

## basePipe::outputData

(TODO)


