# Advanced Configurations

### Big Data Upload

To upload Picture greater then ??? KB use the following configuration in the web.config.
Then files up to 2 GB are possible.
This is set by default.

```
<bindings>
            <webHttpBinding>
                <binding name="basicAuthBinding" maxBufferPoolSize="2147483647" maxReceivedMessageSize="2147483647" maxBufferSize="2147483647" transferMode="Streamed">
                    <readerQuotas maxDepth="2147483647" maxStringContentLength="2147483647" maxArrayLength="2147483647" maxBytesPerRead="2147483647" maxNameTableCharCount="2147483647" />
                    <security mode="Transport">
                        <transport clientCredentialType="Windows"/>
                    </security>
                </binding>
            </webHttpBinding>
        </bindings>
```
### Binary Attributes
If you specify FileName:YOURNAME in the UsageKeyword Attribute of a Binary Binding or Attribute then the Binary File will be downloadable in Summaries and Approvals.

### Big Filter Requests

To use really long filters the max URL size has to be updated in web.config in the system.web section add the following. This is set by default.
```
<httpRuntime maxQueryStringLength="32768" maxUrlLength="65536"/>
```

### Advanced View

Currently advanced view is enabled for all Users which are in the default Administrators Set.

### Timeline Button

Currently the timeline button is enabled for all Users which are in the default Administrators Set.

### Identity Director Statistics

Currently Identity Director statistics are enabled for all Users which are in the default Administrators Set.

### Create Object

If objects are created the minimum rights are Create and Read (at least for DisplayName, ObjectID, ObjectType). Otherwise ID will show 404 after create.