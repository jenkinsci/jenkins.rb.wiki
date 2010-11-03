I wanted to understand/document the different approaches to how Jruby support would work for Hudson plugins. Not having a rich Java background and attempting to muddle through the HPI documentation, I'm trying to understand the approach that will be used.

Charles,
You said in the README for your HelloWorld repo that you wanted to avoid the Kraken memory issue with spinning up a new interpreter for plugin invocation. How does that get handled by the JVM now in Hudson for plugins? Does the startup cost simply get consumed in the container startup cost or is it something more "native"?

I'll be the first to admit that I'm not a JRuby expert (even though I think it's really the future of Ruby VMs). 

I see two options right now:
1 - eat the cost of interpreter spinup
2 - use something like JSR-223

If the Hudson folks could ship the appropriate jars or a set of instructions could be provided on how to add those to the hudson classpath, would that satisfy option 2?

I looked at the Groovy plugin and it actually takes the path of option 1 so maybe it isn't that big of a deal?

Anyway, just some random thoughts. My lack of Java internals is probably causing me to miss something obvious.