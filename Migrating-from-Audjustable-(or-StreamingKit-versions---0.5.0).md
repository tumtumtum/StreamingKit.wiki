* STKStreamingKit 0.2.0 and above now uses the AudioUnits API rather than the AudioQueue API. This should increase performance and flexibility but has not been fully tested with all audio formats yet.
* All header files now have the _STK_ prefix.
* All classes, protocols, enums and enum values now have the _STK_ prefix.
* All references to HTTP in class and delegate names are now _HTTP_ in all-caps rather than _Http_ to be inline with Apple naming standards.
* The default DataSource for HTTP is now STKAutoRecoveringHTTPDataSource.
* The audioPlayer:didEncounterError: event is now called unexpectedError:
* The audioPlayer:stateChanged: event is now audioPlayer:stateChanged:previousState
* Change your Podfile to reference _StreamingKit_ rather than _Audjustable_