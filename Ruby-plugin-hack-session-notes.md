## Thursday, May 5th 2011

In attendance: Charles

### Accomplishments

* Started building the ruby model library.
* hook into attr_reader to collect which properties

## Challenges / Next Steps

#### @cowboyd

* how to query/set which properties there are in a model from Java
* store properties more efficiently
* reloading

## Thursday, March 31st 2011

## Thursday, April 7th 2011

Charles,  Michael, Bob, Ivan and Daniël in attendance.

### Accomplishments

* Explained basic concepts and vision for how authoring plugins should work.
* Discussed possible strategies for automatically generating the ruby proxies.
* As the guinea pig, got Michael Neale up and running with his custom build of stapler, custom build of jenkins and the ruby plugin loaded. Yay!

## Challenges / Next Steps

* @michaelneale to jot down notes on how to get started building the plugin.
* @cowboyd to archive the jenkins.rb history so that it doesn't take forever to clone from github.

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
