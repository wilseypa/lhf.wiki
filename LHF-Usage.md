# LHF Command-Line Usage

    ./LHF -m fast --inputFile testData.csv

    ./LHF --pipeline distMatrix.distMatrix.distMatrix -i testData.csv -o output.csv


# LHF Argument List



 | Argument  | Shorthand | Description | Default | EX
 | ------------- | ------------- | ------------- | ------------- | ------------- |
 |  "--mode" | "-m" | Mode to run LHF in (fast, slidingwindow, upscaling, etc.) | default |
 |  "--dimensions" | "-d" | Max dimensions to run at | 3 |
 |  "--iterations" | "-r" | Number of preprocessor iterations | 1 |
 |  "--pipeline" | "-p" | Pipeline configuration, if not using a mode | None |
 |  "--inputFile" | "-i" | File to read into pipeline | None |
 |  "--outputFile" | "-o" | File to output to | None |
 |  "--epsilon" | "-e" | Epsilon value for simplicial complexes| 5 |
 |  "--lambda" | "-l" | Lambda value (decay factor) for DenStream | .25 |
 |  "--debug" | "-x" | Debug mode | 0 | 
 |  "--complexType" | "-c" | Simplicial complex constructed | simplexTree |
 |  "--clusters" | "-k" | Number of preprocessing clusters | 5 |
 |  "--preprocessor" | "-pre" | Preprocessing Method | None |
 |  "--upscale" | "-u" | Use upscaling with preprocessing | None |
 |  "--twist" | "-t" | Use twist and clear method | 1 |
 |  "--collapse" | "-z" | Elementary collapse the simplicial complex | 0 |