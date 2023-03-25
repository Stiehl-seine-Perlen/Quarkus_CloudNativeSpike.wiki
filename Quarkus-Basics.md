# How are Quarkus Applications executed?
Quarkus runs using 
* OpenJDK Hotspot
* GraalVM (based on Hotspot)

## What the hell is GraalVM?
GraalVM is (just like the _classic_ Java Virtual Machine) a runtime for Java applications. The main differences are:
* GraalVM is more lightweight than the JVM (and can therefore be shipped more easily inside containers)
* GraalVM supports ahead-of-time compilation while the JVM has to compile everything during runtime (just-in-time compilation). GraalVM therefore has better startup and runtime performance.
* GraalVM has a lower memory footprint that the JVM
* GraalVM supports additional programming languages

The Java Code both runtimes execute does not change, but GraalVM tries to do its job more elegantly and swifter than the _classic_ (and often called obese) JVM.