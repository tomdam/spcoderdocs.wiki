<p>Log window is a feature of SPCoder that collects and shows all log messages from application. It is used by SPCoder to log important events such as errors, but also can be used by custom scripts using SPCoder log API.</p>
<p>This screenshot shows the <em>log</em> <em>window</em> with entries added by SPCoder when connecting to SharePoint site, and some entries added by custom script:</p>

```csharp
logger.logInfo("This is custom info message");
logger.logWarning("This is custom warning message");
logger.logError("This is custom error message");
```