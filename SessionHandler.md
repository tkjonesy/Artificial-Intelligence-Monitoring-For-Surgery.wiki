The `SessionHandler` Class is responsible for orchestrating the start and end of a session. A session starts when the user clicks the "Start Session" button from the frontend and ends when they click "End Session" \
The `SessionHandler` instance has a variable `isActive` to determine if a session is active. If a session is active, this activates the following processes
- Adding logs to the logging panel in frontend
- Start the frame recording
- Start the log saving to file
- Begin processing detections

When a `SessionHandler` ends, it stops the `FileSession` from recording any further video or saving logs. It will also queue the generation of AAR then mini-aar. 