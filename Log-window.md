<p>Log window is a feature of SPCoder that collects and shows all log messages from application. It is used by SPCoder to log important events such as errors, but also can be used by custom scripts using SPCoder log API.</p>
<p>This screenshot shows the <em>log</em> <em>window</em> with entries added by SPCoder when connecting to SharePoint site, and some entries added by custom script:</p>
<pre>
logger.logInfo(&quot;This is custom info message&quot;);
logger.logWarning(&quot;This is custom warning message&quot;);
logger.logError(&quot;This is custom error message&quot;)
</pre>