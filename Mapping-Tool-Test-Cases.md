</hr>
***



**Test ID**: MAP-001

**Test name**: Run Mapping Tool with with valid  input and valid mapping file

**Precondition**:	-

**Steps**:  
* Open a command line. 
* Run Mapping Tool with a valid input and valid mapping file, for example: java -jar codemetropolis-toolchain-mapping-1.3.jar -i Modules\Java3Projects.graph -m mapping.xml"

**Expected Result**:
* The Mapping tool will be successfully executed with the following messages: 
* Mapping: Reading map file...
* Mapping: Reading map file done.
* Mapping: Reading graph file...
* Mapping: Reading graph file done.
* Mapping: Linking metrics to buildables...
* Mapping: Linking metrics to buildables done.
* Mapping: Generating input for placing...
* Mapping: Generating input for placing done.
* Output will be the default, mappingToPlacing.xml. 

</hr>
***



**Test ID**: MAP-002

**Test name**: Run Mapping Tool with valid  input and invalid mapping file

**Precondition**: -

**Steps**:
* Open a command line. 
* Run Mapping Tool with a valid input and invalid mapping file, for example: 
java -jar codemetropolis-toolchain-mapping-1.3.jar -i Modules\Java3Projects.graph -m 12345.xml

**Expected Result**: Mapping tool will display an error message: The system couldn't find the given mapping file. 
	
</hr>
***


**Test ID**: MAP-003

**Test name**: Run Mapping Tool with with invalid input and valid mapping file

**Precondition**: -

**Steps**:
* Open a command line. 
* Run Mapping Tool with an invalid input and valid mapping file, for example: java -jar codemetropolis-toolchain-mapping-1.3.jar -i Modules\Java333Projects.graph -m mapping.xml

**Expected Result**:
* Mapping: Reading map file...
* Mapping: Reading map file done.
* Mapping: Reading graph file...
* Exception in thread "main" columbus.ColumbusException: File Modules\Java333Projects.graph not found!