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
  
## 