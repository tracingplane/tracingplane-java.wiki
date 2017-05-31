The default Tracing Plane distribution includes all optional components and static APIs


	<dependency>
		<groupId>brown.tracingplane</groupId>
		<artifactId>tracingplane</artifactId>
		<version>1.0</version>
	</dependency>

Some parts of the Tracing Plane are customizable.

### Transit Layer

The Transit Layer is optional.  The default distribution includes the transit layer, and configures it to use a thread-local storage implementation.  The implementation is controlled through configuration, or it can be removed entirely by omitting the transit layer dependency, which is the following:

	<dependency>
		<groupId>brown.tracingplane</groupId>
		<artifactId>transitlayer</artifactId>
		<version>1.0</version>
	</dependency>

If the transit layer **is** included as a dependency, the `baggage.transit` configuration key controls the implementation used by the transit layer static API, by default:

    baggage.transit = "brown.tracingplane.impl.ThreadLocalTransitLayerFactory"

It can be disabled by setting:

    baggage.transit = "brown.tracingplane.impl.NoOpTransitLayerFactory"

### BaggageContext implementation

The Tracing Plane actually includes several BaggageContext implementations.  The default distribution uses the full-featured BDL BaggageContext:

	<dependency>
		<groupId>brown.tracingplane</groupId>
		<artifactId>bdl-baggagecontext</artifactId>
		<version>1.0</version>
	</dependency>

This dependency is necessary if you're using BDL.  However, if you are only propagating BaggageContexts, and do not use BDL, you can switch to a lightweight atom-only context:

	<dependency>
		<groupId>brown.tracingplane</groupId>
		<artifactId>atomlayer-baggagecontext</artifactId>
		<version>1.0</version>
	</dependency>

Typical usage of the Tracing Plane is to configure a process-wide baggage context provider and invoke its methods using a static API:

	<dependency>
		<groupId>brown.tracingplane</groupId>
		<artifactId>baggagecontext-staticapi</artifactId>
		<version>1.0</version>
	</dependency>

This is included in the default Tracing Plane distributions.  If the static API **is** used, the `baggage.provider` configuration key controls the implementation used, by default:

    baggage.provider = "brown.tracingplane.impl.BDLContextProviderFactory"

To set it to the atom-only Baggage Context:

    baggage.provider = "brown.tracingplane.impl.AtomContextProviderFactory"

To disable it entirely, and use empty Baggage Contexts:

    baggage.provider = "brown.tracingplane.impl.NoOpBaggageContextProviderFactory"