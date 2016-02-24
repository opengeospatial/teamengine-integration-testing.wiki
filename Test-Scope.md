JMeter is used to test TE. The following is being tested:

## KML

   - Implementation URL: https://developers.google.com/kml/documentation/KML_Samples.kml

   - The KML Jmeter script is executed by using the parameter i.e. implementation URL and revision. After execution the KML, it should fail at the Conformance Level 1 with 1 test fail.

  - The JMeter script is checking the assertion "KML should fail at the Conformance Level 1 with 1 test fail".
  - If this condition is true then result is displayed like this "Test completed as expected (FAILED)"

## GML

 - GML resource document: file:///your-path/ProtectedSites-1.xml

  - Similarly GML JMeter script is executed by using the parameter resource document and revision. After the execution the GML,it should failing with one test (ValidSurfaceOrientation).

  - The script will checking for the assertion "Test method valid Surface Orientation:Failed to create coordinate transformer"
  - If this assertion is true then result is displayed like "Test completed as expected (FAILED) "