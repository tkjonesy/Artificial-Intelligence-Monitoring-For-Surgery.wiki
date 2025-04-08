The purpose of the `LogHandler` Class is to handle all the logging input from `OnnxRunner` and outputting to the logging panel. \
It contains the `FileSession` instance for the session to save each log to the file, the `JTextPane` from the frontend to render logs, and `InferenceLogQueue` that comes from `OnnxRunner`. \

## Log Processing

When a `LogHandler` instance is created, the `startLogProcessing()` is called even if a session is not active. However it will only pull logs from the `LogQueue` if a session is active.

