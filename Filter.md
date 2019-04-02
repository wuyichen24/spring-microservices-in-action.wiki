## Overview
- [**Filter Types**]()
- [**How to define a filter**]()

## Filter Types
- **Pre filter**
   - Invocation: Invoked before routing the request to the target service.
- **Post filter** 
   - Invocation: Invoked after the target service has been triggered and a response is being sent back to the client.
- **Route filter**
   - Invocation: 
- **Error filter**
   - Invocation


| Filter | Where/When will be triggered | Use |
| --- | --- | --- |
| Pre filter | Invoked before routing the request to the target service. |  |
| Post filter | Invoked after the target service has been triggered and a response is being sent back to the client. |  |
| Route filter | Invoked when the request is routing to the target service. |  |
| Error filter | Invoke when an error occurs during the execution of other filters. |  |