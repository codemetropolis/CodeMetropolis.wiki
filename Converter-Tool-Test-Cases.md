
***

**Test ID**: CON-001

**Test name**:	Run Converter Tool with valid input file

**Precondition**:	Input graph file is available. 

**Steps**:
* Open a command line. 
* Run Converter Tool with a valid input, for example: java -jar converter.jar -i Modules\Modules.graph

**Expected Result**:
* The Converter tool will be successfully executed with the following messages:     
⋅⋅ Converter: Converting input to CDF format...    
⋅⋅ Converter: Converting input to CDF format done.      
⋅⋅ Converter: Printing CDF document...     
⋅⋅ Converter: Printing CDF document done.   

***

**Test ID**: CON-002

**Test name**:	Run Converter Tool with invalid input file

**Precondition**:	Input graph file is available. 

**Steps**:
* Open a command line. 
* Run Converter Tool with an invalid input file, for example: java -jar converter.jar -i g:\Modules\Modules.graph

**Expected Result**: Converter tool will display an error message: Error: An error has occurred while converting to CDF format. For more information please check the log file.

***
	
**Test ID**:	CON-003

**Test name**:	Run Converter Tool with valid input and with help

**Precondition**:	Input graph file is available. 

**Steps**:
* Open a command line. 
* Run Converter Tool with a valid input and with -h parameter, for example: java -jar converter.jar -i Modules\Modules.graph -h

**Expected Result**:
* CodeMetropolis CDF Converter (c) University of Szeged, Department of Software Engineering
* Usage: `java -jar converter.jar -i <input> -o [<outputFile>]`

***
	
**Test ID**:	CON-004

**Test name**:	Run Converter Tool with valid input and with valid output

**Precondition**:	Input graph file is available. 

**Steps**:
* Open a command line. 
* Run Converter Tool with a valid input and with valid -o parameter, for example: java -jar converter.jar -i Modules\Modules.graph -o Modules\Converter_output.xml

**Expected Result**:
* The Converter tool will be successfully executed with the following messages:    
⋅⋅ Converter: Converting input to CDF format...    
⋅⋅ Converter: Converting input to CDF format done.    
⋅⋅ Converter: Printing CDF document...   
⋅⋅ Converter: Printing CDF document done.      
* The output XML will be generated to the given path with the given name.     
	
***

**Test ID**:	CON-005

**Test name**:	Run Converter Tool with valid input file, and with invalid output

**Precondition**:	Input graph file is available. 

**Steps**:
* Open a command line. 
* Run Converter Tool with a valid input and with invalid -o parameter, for example: java -jar converter.jar -i Modules\Modules.graph -o g:\Modules\Converter_output.xml

**Expected Result**:	The Converter tool will display an error message: Error: An error has occurred while converting to CDF format. For more information please check the log file.

***
	
**Test ID:**	CON-006

**Test name**:	Run Converter Tool with empty input value. 

**Precondition**:	Input graph file is available. 

**Steps**:
* Open a command line. 
* Run Converter Tool with an empty input, for example: java -jar converter.jar -i

**Expected Result**:
* The tool will display an error message:       
⋅⋅ Error: Incorrect command line arguments.         
⋅⋅ Usage: `java -jar converter.jar -i <input> -o [<outputFile>]`           
	
***
	
**Test ID**:	CON-007

**Test name**:	Run Converter Tool with valid input and with empty output.  

**Precondition**:	Input graph file is available.   

**Steps**:  
* Open a command line.   
* Run Converter Tool with a valid input and with empty output, for example: java -jar converter.jar -i Modules\Mapping_output.xml -o  

**Expected Result**:
* The tool will display an error message:        
⋅⋅ Error: Incorrect command line arguments.       
⋅⋅ Usage: `java -jar converter.jar -i <input> -o [<outputFile>]`        
