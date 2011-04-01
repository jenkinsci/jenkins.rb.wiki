
## Thursday, March 31st 2011

### Accomplishments

* We were able to invoke the erb templating engine from within Jenkins to render templates with embedded java objects.
* we were also able to invoke Jenkins taglib functions from within ERB
* An interesting Side-Note, ERB can be used to template /any/ java object, and not just ruby objects
* register any time of Ruby extension (not just Descriptors)

### Challenges / Next Steps

* control where stapler will look for templates that isn't just based on java class resource path since ruby object don't have that.
* figure out how to allow ERB templates to access the native ruby object and not the java wrapper, but still have all non ruby code access the wrapper
* come up with a comprehensive strategy for wrapping, unwrapping objects?
