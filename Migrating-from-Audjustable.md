* All header files now have the _STK_ prefix.
* All classes and protocols now have the _STK_ prefix.
* All references to HTTP in class and delegate names are now _HTTP_ in all-caps rather than _Http_ to be inline with Apple naming standards.
* Change your Podfile to reference _StreamingKit_ rather than _Audjustable_
* Seeking the currently playing track now clears the upcoming queue so you will need to requeue items (don't use the StreamingKit STKAudioPlayer for playlist management). 