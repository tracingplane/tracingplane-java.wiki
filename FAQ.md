## <a name="dependencies"></a>What dependencies does the Tracing Plane have?

The Tracing Plane's Java dependencies are listed in the `dependencyManagement` section of the project's root `pom.xml` [here](https://github.com/tracingplane/tracingplane-java/blob/master/pom.xml); currently they are:<br>
`slf4j-api` and `slf4j-log4j12` version `1.7.10` ([MIT License](https://www.slf4j.org/license.html))<br>
`com.typesafe.config` version `1.2.1` ([Apache License 2.0](https://github.com/typesafehub/config/blob/master/LICENSE-2.0.txt))<br>
`com.google.guava` version `19.0` ([Apache License 2.0](https://github.com/google/guava/blob/master/COPYING))

These dependencies are included in any Tracing Plane distribution JARs.

## <a name="license"></a>How is the project Licensed?

The Tracing Plane is licensed under the [BSD 3-clause "New" or "Revised" License](https://github.com/tracingplane/tracingplane-java/blob/master/LICENSE).<br>
See [What dependencies does the Tracing Plane have?](#dependencies) for information on licenses for dependent libraries