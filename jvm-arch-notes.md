## My understanding of the JVM architecture
-------------------------------------------

### The Architecture of Java Virtual Machine:


![The internal architecture of Java Virtual Machine](http://www.artima.com/insidejvm/ed2/images/fig5-1.gif)

### Runtime data areas shared among all threads:

![Runtime data areas shared among all threads](http://www.artima.com/insidejvm/ed2/images/fig5-2.gif)

The Java virtual machine has no registers to hold intermediate data values. The instruction set uses the Java stack for storage of intermediate data values. This approach was taken by Java's designers to keep the Java virtual machine's instruction set compact and to facilitate implementation on architectures with few or irregular general purpose registers. In addition, the stack-based architecture of the Java virtual machine's instruction set facilitates the code optimisation work done by just-in-time and dynamic compilers that operate at run-time in some virtual machine implementations.


![Runtime data areas exclusive to each threads](http://www.artima.com/insidejvm/ed2/images/fig5-3.gif)

