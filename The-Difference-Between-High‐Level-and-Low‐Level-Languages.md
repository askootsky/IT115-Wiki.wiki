<h1> The Difference Between High-Level and Low-Level Languages </h1>
by Keiffer Tan
<h2> Low Level Languages </h2>

<p> Low-level programming language is very close to writing actual machine instructions. The functions in the language map closely to the processor instructions, which means that there is very little or no abstraction of programming ideas. Low-level code is often cryptic in comparison to high-level languages, and it is more difficult to understand the programming due to its unreadability. </p>
<p>Advantages of low-level languages: </p>

* Allow a programmer to create optimized programs.

* When a computer system has limited resources (processing power and memory) low-level languages allow a programmer to more directly control how the resources are allocated.

<p>Disadvantages of low-level languages:</p>

* To write in low-level language, the programmer must have a deep understanding of the hardware used as it is more difficult to write in low-level languages.

* Programs written in low-level language are not portable in that they are specific to a particular instruction set.

* Low-level languages do not have the libraries of functions that can be imported and used by programmers that high-level languages have. The programmer has to write every process and function they need for the program.

<p>Uses for low-level languages:</p>

* Embedded systems are computer systems with a dedicated function. 
   * Embedded systems are restricted by their size and cannot have large processors that require extra components, so the programs must be efficient and make the best use of the available processing power and memory.
   * Some examples of embedded systems include: radios, car electronics, digital watches, microwaves, and washing machines.

* Device Drivers are programs that allow a computer to interact with peripheral devices.
   * Low-level languages allow precise control of a piece of hardware and that is why they are used for device drivers. A device driver written in a low-level language allows the CPU to communicate with the peripheral directly, receiving data and issuing commands quickly and efficiently.
   * Some examples of a peripheral device requiring a device driver: keyboard, mouse, speakers, printer, monitor, and microphone.


<h4> Machine Language </h4>
<p> As with all components within a computer, processors can only understand instructions given in binary. These binary instructions are called machine code.</p>
<p> Machine code is the only type of programming language that does not need to be translated before being run, because it is written in binary. All other programming languages must first be translated into machine code instructions before a processor can execute them. </p>

<h4> Assembly Language </h4> 
<p>Assembly languages allow programmers to write machine code using a set of ‘mnemonics’ that represent the binary equivalent in machine code.</p>
<p>In assembly language, the mnemonics are an English language representation of the operation the machine will perform when executed. </p>


<h2> High Level Languages </h2>

<p>High-level language is a user-friendly programming language that allow programmers to write programs with a lot of abstraction that are independent of the machine/computer. High-level language is much closer to the human language, using command words and syntax that reflects everyday language.<p/>

<p>Advantages of high-level languages:</p>

* It is portable, in that the program can be run with minimal alteration on different operating systems/computers.

* Since it very close to the human language and you don't need to learn the specific instruction sets and resources of the hardware/OS.

* Debugging and maintenance of high-level language is easier since if another person is performing the task, they can easily get a grasp on the programming.

* High-level languages have command words that make it easier to program different situations, and the programmer has access to an infinite library of pre-written functions that they can import. 

<p>Disadvantages of high-level languages:</p>

* It is less memory efficient because they require additional memory for functions and structures for code.

* It is less optimized than lower-level language since high-level language does not deal with the hardware-specific functions and details.

* High-level languages generally have slower execution time because they require more processing time to convert their code into machine code.

<p>Some common uses for high-level languages:</p>

* Web development
* Scientific Computing
* Data analysis
* Artificial Intelligence
* Video game development

#### Python

Python is an interpreted, object-oriented, high-level programming language with dynamic semantics. Its high-level built-in data structures, combined with dynamic typing and dynamic binding, make it very desirable for Rapid Application Development, as well as for use as a scripting or glue language to connect existing components together. Python’s simple, easy-to-learn syntax emphasizes readability, lowering the cost of program maintenance. Python supports modules and packages, which promotes program modularity and code reuse. The Python interpreter and extensive standard library are freely distributable and available in source or binary form for all major platforms.

#### C and C++

The C and C++ programming languages are under a middle-level language, in which they provide the least degree of abstraction to performance and efficiency for the least amount of money. The abstractions like macros, lambda functions, and classes allow programmers use use complex functionality in programming without writing more complex code.

C was created in order to create the UNIX operating system. C is also a portable language, which means that programs written in C can be compiled to run on different platforms and operating systems. This is possible because C compilers are available for many different architectures and operating systems.
C is the successor to the B language, which was first introduced in the early 1970s.
The American National Standard Institute formalized the language in 1988. (ANSI).
The UNIX operating system was entirely written in C. Today, C is the most popular and widely used System Programming Language.
The majority of cutting-edge software has been written in C. The most popular Linux operating system and RDBMS, MySQL, were written in C.

C++ was created by Bjarne Stroustrup in 1979 at Bell Labs in Murray Hill, New Jersey, as an enhancement to the C language. It was initially called C with Classes before being renamed C++ in 1983.C++ is a superset of C, which means that almost any legal C program is also a legal C++ program.
C++ supports object-oriented programming, allowing developers to create classes and objects, as well as define methods and properties for these objects. Templates: C++ templates enable developers to write generic code that can work with any data type, making reusable and flexible code easier to write.
STL (Standard Template Library): The STL provides a diverse set of data containers and algorithms, making it easier to write efficient and effective code.

#### Java

<p>Java is a high-level, object-oriented programming language that was originally developed by Sun Microsystems (now owned by Oracle Corporation) in the mid-1990s. It is designed to be platform-independent, which means that programs written in Java can run on any platform that supports a Java Virtual Machine (JVM). </p>

<p>Java is widely used for developing enterprise applications, web applications, and mobile applications. It provides a rich set of libraries and frameworks that make it easy to develop complex applications. Some of the key features of Java include automatic memory management, garbage collection, and exception handling.</p>

#### JavaScript

JavaScript is a dynamic computer programming language. It is lightweight and is most commonly used as part of web pages, where implementations allow client-side script to interact with the user and create dynamic pages. It is an interpreted programming language with object-oriented capabilities.

JavaScript was originally known as LiveScript, but Netscape changed its name to JavaScript, possibly due to the excitement generated by Java. JavaScript first appeared in Netscape 2.0 in 1995 as LiveScript. The language’s general-purpose core has been embedded in Netscape, Internet Explorer, and other web browsers.

#### Other Examples of high-level language:
* Ruby
* Perl
* PHP
* GO
* Rust
* FORTRAN


<hr>

### Sources

[Java T Point Source #1](https://www.javatpoint.com/what-is-a-low-level-language)

[Java T Point Source #2](https://www.javatpoint.com/classification-of-programming-languages)

[Geeks For Geeks](https://www.geeksforgeeks.org/difference-between-high-level-and-low-level-languages/)

[Isaac Computer Science](https://isaaccomputerscience.org/concepts/sys_proglang_low_level?examBoard=all&stage=all&topic=programming_languages)

[Prepbytes](https://www.prepbytes.com/blog/general/high-level-langauge/#:~:text=Disadvantages%20of%20High%2DLevel%20Language&text=Slower%20execution%3A%20High%2Dlevel%20languages,their%20code%20into%20machine%20code.)

<hr>

[Table of Contents](https://github.com/askootsky/IT115-Wiki/wiki/Table-Of-Contents)

[Home](https://github.com/askootsky/IT115-Wiki/wiki)