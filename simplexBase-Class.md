# simplexBase Class

The simplexBase Class serves as both the storage for the simplicial complex of LHF and methods to manipulate the complex after insertion of point cloud data. Every simplicial complex in LHF inherits the simplexBase class and overrides several virtual functions to be used interchangeably between complex types. Pipe functions use the virtual functions defined by the simplexBase class to call these methods for each type of complex.

Currently 3 types of simplicial complexes exist within LHF: SimplexArrayList, SimplexTree, and IndSimplexTree. SimplexArrayList stores the simplicial complex lists of d-dimensional simplices for PH computation. SimplexTree and IndSimplexTree both store the complex in a tree-like data structure relating simplices of different dimensions for faster PH computation. IndSimplexTree also adds an indexed list of pointers to leading terms in the simplicial complex for even faster retrieval of related simplices.


***
# Virtual Functions

The simplexBase class defines several virtual functions to be overridden by a designed simplicial complex class.

```
virtual double getSize();
virtual bool insertIterative(std::vector<double>&, std::vector<std::vector<double>>&);
virtual void deleteIterative(int);
virtual void insert(std::vector<double>&);
virtual bool find(std::vector<unsigned>);
virtual bool find(std::set<unsigned>);
virtual int simplexCount();
virtual int vertexCount();
virtual std::vector<std::vector<unsigned>> getDimEdges(int,double);
virtual std::vector<std::vector<std::pair<std::set<unsigned>, double>>> getAllEdges(double);
virtual std::vector<std::vector<graphEntry>> getIndexEdges(double);
virtual void expandDimensions(int);
virtual void reduceComplex();
virtual bool streamEvaluator(std::vector<double>, std::vector<std::vector<double>>);
virtual std::vector<std::pair<double, std::vector<unsigned>>> getd0Pairs();
```

## preprocessor::configPreprocessor
A created pipeline that inherits the preprocessor class must have a configPreprocessor function to grab relevant configurations from the std::map object passed. This may include the dimensions, clusters to generate, iterations, whether to use special arguments, or other controlling parameters needed for the preprocessor.

To find an argument that is not required, use:
```
auto pipe = configMap.find("debug");
if(pipe != configMap.end())
    debug = std::atoi(configMap["debug"].c_str());
```

To find a required argument, use:
```
pipe = configMap.find("clusters");
if(pipe != configMap.end())
    maxEpsilon = std::atof(configMap["clusters"].c_str());
else return false;
```

Returning false indicates the configuration was unsuccessful and will not allow the preprocessor function to be executed.

## preprocessor::runPreprocessor 
The runPreprocessor function executes the designed algorithm against the input data from the pipePacket object. This function carries out all required steps and returns the data stored into the pipePacket object for further processing.

In the preprocessor class, the runPreprocessorWrapper function actually makes the call to runPreprocessor. The runPreprocessorWrapper function handles timing and memory evaluation, along with several other setup and cleanup steps that are consistent over all pipes.

The runPreprocessor function may also call methods within the class, the utilities functions, or from other libraries linked to LHF on compilation. The preprocessor structure gives a quick way to build and run a preprocessor in the LHF architecture.

## basePipe::outputData

The outputData function is used to track a preprocessor's output during runtime. This function is only called when debug mode is enabled, in which case the data is written to the output folder and labeled with the name of the preprocessor.

Depending on the transformation or algorithm a pipeline is performing, one or several data sets may need to be output for transparency into the preprocessor function. If data is stored within the pipePacket, it can be accessed from the outputData function. However, transient data used in the preprocessor needs to be stored into a class-object to persist for output in the 
outputData function.

Each preprocessor should, at minimum, output the working data set for consistency between pipelined segments. The outputData function is not included in the timing of the preprocessor, so only output and statistical information should be evaluated during these points. 

