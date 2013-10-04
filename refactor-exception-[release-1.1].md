### refactor exception
Forkimchi 1.0 release,  UI can not show the detail error message, and the message is just in an English. 
such as if we create a VM failed, the UI just report "Template creation failed", no reason. This is not so friendly.
#### After refactor
* All backend exceptions need to decend from a common KimchiError class
* all exceptions must be passed a reason key.  Like the keys in i18n.html. 
* the rest api can return a reason key and reason data
* i18n.html will have translation strings for each possible reason key
* so when an exception happens in a rest api, the UI can translate the reason using the JS i18n scheme we have.
* we need to declare all reason keys in the backend exception.py
* gettext understands parameterized strings.  We should find out if we can make those work in our current scheme
* then gettext needs to do translate(reason_key % reason_data), such as _("Cannot find %s", data)

We need to think about how to implement this best.  
The error reason keys need to be defined in the backend, but they need to be translated in the frontend.  

At last the UI will show it as follow:
> "The operation failed because the Storage Pool 'notexist' is not active"

And when the user login UI should show it ad follow:
> "操作失败，因为存储池 'notexist' 没有激活"

We should be able to make CherryPy do the right thing when we raise a certain kind of KimchiError directly.  
Depending on the type of KimchiError you can set the http response code directly.

#### TODO (in backend):
##### messate_catalog
we will need a message catalog and then pass the error number or key when creating the exception.
messate_catalog may looks like this:
`msg_fmts = {
    'PoolInactive': "The operation failed because the Storage Pool '%s' is not active"
 }`
key should be a short string,it will make the code easier to understand
This reason key in the response body of an error page when it's json.
The key will allow the UI to provide a translated reason to the user.

where do we define  "The operation failed because the Storage Pool '%s' is not active" ?
We would like to avoid defining it twice.
There are ways to do it.
Have a make rule convert the strings from a python file in the backend to a js file (like i18n.js) in the UI code.
We should be able to make CherryPy do the right thing when we raise a certain kind of KimchiError directly.  
Depending on the type of KimchiError you can set the http response code directly.

##### refactor Exception in exception.py
All the exception classes will decended from KimchiError  
And in code we will also have errors like:  
`raise OperationFailed('PoolInactive', 'new-pool')`  
the first arg is the error message key, the second arg is the details:  
the PoolInactive msg looks like as we define in msg_fmts:  
"The operation failed because the Storage Pool '%s' is not active" % arg  

##### re-implement the error handler.
The cherrpy custom error page  handler like this: error_page_402(status, message, traceback, version)  
so we should re-implement the error handler.  
ref: [code: _cperror.py ](https://chromium.googlesource.com/chromium/tools/build/+/master/third_party/cherrypy/_cperror.py) and [cherrypy custom error handling](http://docs.cherrypy.org/dev/refman/_cperror.html#custom-error-handling)  
Maybe we can override the HTTPError.  
We should be able to make CherryPy do the right thing when we raise a certain kind of KimchiError directly.  
Depending on the type of KimchiError you can set the http response code directly.  

And a stack trace if the server is running in dev mode  
##### revamp the Exception messages
There are about 100 messages need to be revamped  
now in Kimchi code: we are using e.get_error_message() for libvirt.  
This is not compatible with translated error.  
We may need to include that message in the stack trace but not in the top-level error message that is displayed to GUI users  
libvirt exceptions can return an error code instead.  
We can use that code in the translated message  
The translated message should like "Failed to deactivate storage pool 'foo' (libvirt error code xx)"  

##### TODO (in UI):