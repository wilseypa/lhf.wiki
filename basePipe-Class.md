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
The runPipe function executes the designed algorithm against the input data from the pipePacket object. This function carries out all required steps and returns the data stored into the pipePacket object for further processing.

In the basePipe class, the runPipeWrapper function actually makes the call to runPipe. The runPipeWrapper function handles timing and memory evaluation, along with several other setup and cleanup steps that are consistent over all pipes.

The simplest example of the runPipe function comes from the neighGraphPipe:

```
// runPipe -> Run the configured functions of this pipeline segment
pipePacket neighGraphPipe::runPipe(pipePacket inData){	
	
	//Iterate through each vector, inserting into simplex storage
	for(unsigned i = 0; i < inData.originalData.size(); i++){
		if(!inData.originalData[i].empty()){
			//insert data into the complex (SimplexArrayList, SimplexTree)
			inData.complex->insert(inData.originalData[i]);	
		}
	}

	return inData;
}
```

The runPipe function may also call methods within the class, the utilities functions, or from other libraries linked to LHF on compilation. The pipeline structure gives a quick way to build and run an algorithm in the LHF architecture.

## basePipe::outputData

The outputData function is used to track a pipeline's output during runtime. This function is only called when debug mode is enabled, in which case the data is written to the output folder and labeled with the name of the pipeline.

Depending on the transformation or algorithm a pipeline is performing, one or several data sets may need to be output for transparency into the pipeline function. If data is stored within the pipePacket, it can be accessed from the outputData function. However, transient data used in the pipeline needs to be stored into a class-object to persist for output in the 
outputData function.

An example of the outputData function for the distMatrixPipe is shown below:

```
// outputData -> used for tracking each stage of the pipeline's data output without runtime
void distMatrixPipe::outputData(pipePacket inData){
    std::ofstream file;
    file.open("output/" + pipeType + "_output.csv");
    
    for(auto a : inData.complex->distMatrix){
        for(auto d : a){
            file << d << ",";
        }
        file << "\n";
    }
    
    file.close();
    return;
}
```

Each pipeline segment should, at minimum, output the working data set for consistency between pipeline segments. The outputData function is not included in the timing of the pipe, so only output and statistical information should be evaluated during these points. 

