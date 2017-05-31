## What languages do you support?

The Tracing Plane is currently only implemented in Java.  This is not fundamental, it is just down to time and people power.

The Tracing Plane is *designed* to be platform agnostic, and for Baggage Contexts to be able to pass between different systems written in different languages.

If you are interested in deploying the Tracing Plane to a currently unsupported language, please contact us on the [tracing-plane Google Group](https://groups.google.com/forum/#!forum/tracing-plane)!

Note that to support Baggage Contexts for a language, it does not require support from the BDL compiler.  The Tracing Plane is designed to make it very easy to propagate baggage contexts; all BDL does is specify a data format for when you come to interpret or update data within a baggage context.

## <a name="dependencies"></a>What dependencies does the Tracing Plane have?

The Tracing Plane's Java dependencies are listed in the `dependencyManagement` section of the project's root `pom.xml` [here](https://github.com/tracingplane/tracingplane-java/blob/master/pom.xml); currently they are:

* `slf4j-api` and `slf4j-log4j12` version `1.7.10` ([MIT License](https://www.slf4j.org/license.html))
* `com.typesafe.config` version `1.2.1` ([Apache License 2.0](https://github.com/typesafehub/config/blob/master/LICENSE-2.0.txt))
* `com.google.guava` version `19.0` ([Apache License 2.0](https://github.com/google/guava/blob/master/COPYING))

These dependencies are included in the Tracing Plane distribution JARs.

## <a name="license"></a>How is the project Licensed?

The Tracing Plane is licensed under the [BSD 3-clause "New" or "Revised" License](https://github.com/tracingplane/tracingplane-java/blob/master/LICENSE).<br>
See [What dependencies does the Tracing Plane have?](#dependencies) for information on licenses for dependent libraries