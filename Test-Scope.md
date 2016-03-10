JMeter is used to test TE. The following is being tested:

## KML

  
  - The JMeter script is checking the assertion:
      - KML, it should fail at the Conformance Level 1 with 1 test fail.
  - If this condition is true then result is displayed like this "Test completed as expected (FAILED)"
  - Implementation URL: https://developers.google.com/kml/documentation/KML_Samples.kml

## GML

 - GML resource document: file:///your-path/ProtectedSites-1.xml
 - The script will checking for the assertion "Test method valid Surface Orientation:Failed to create coordinate transformer"
  - If this assertion is true then result is displayed like "Test completed as expected (FAILED)"

- In integration testing we are also testing the GML32 REST API for the GET and POST method.
  

***

- **We have create the JMeter script for the following standards:**

  * CSW20
  * SOS10
  * WMS13
  * WFS20 
<br/><br />
      -The script will test whether these standards are passed or failed, as per the it's result it will show the status in final result. If test executed successfully then result is (Test run finishes successfully : SUCCESS) and if test is failed then result is(Test run finishes successfully : FAILED).

[NOTE] Steps for execution are [here] (https://github.com/opengeospatial/teamengine-integration-testing/blob/MAC-supported-script/README.md)
