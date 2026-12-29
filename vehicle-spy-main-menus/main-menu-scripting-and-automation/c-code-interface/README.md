# C Code Interface

### Overview

The C Code Interface is a way to write C code that interacts with the communication protocols Vehicle Spy works with. The main advantage of using C code with Vehicle Spy as opposed to straight C code is that your code can access of the all the features of Vehicle Spy. Some examples of features you can access are message decoding, message reception, database decoding, display of signals and buffer capturing. The C Code Interface supports both event based and procedural step-by-step type C coding.

### Using the C Code Interface in Vehicle Spy

The C Code Interface is available from the [Scripting and Automation](../) menu in Vehicle Spy. This will open the C Code Interface view. The view has two tabs: **Setup**, with a list of C code projects, and **Output**. Vehicle Spy supports multiple C code projects at once so you can add and remove projects to the list. The **Output** tab will display text written with a "Printf" command in the C code project. It opens when Vehicle Spy starts. You can also open the C code project by clicking the "Open Project in Visual Studio" button, or its folder by clicking the "Folder" button. When Vehicle Spy starts - all C code projects enabled (with a check box) will run. Running C code projects needs a Professional license or higher.

The **Status** column shows **Built** when the project has a DLL that Vehicle Spy can load, and **Loaded** while the project is running.

Select **Save DLLs to vs3** to save the built DLLs of the enabled projects in the setup file. The setup can then run on a computer that does not have the projects. Use a Release build when you share a setup like this.

The **Output** tab keeps the last 100 lines. To keep more, up to 10,000, change **Output Log Size** under **C Code Interface** in Tools -> Options -> Spy Networks.

![Figure 1: Getting to the C Code Interface view in Vehicle Spy.](../../../.gitbook/assets/c_code_interface_menu.gif)

![Figure 2: The C Code Interface in Vehicle Spy.](../../../.gitbook/assets/ccode_iface.gif)

### Design Philosophy of the C Code Interface

Instead of designing a proprietary scripting language that is C like, the C Code Interface uses standard C. Also, instead of a custom design environment or IDE we take advantage of the most powerful environment designed: Visual Studio ([https://visualstudio.microsoft.com/](https://visualstudio.microsoft.com)). The Visual Studio environment provides the most powerful development and debugging environment for C code today. The C Code Interface is designed to support the express edition or better.\
\
To make the C Code Interface work for the non-windows programmer, the C Code Interface automatically generates the projects and support files you need to interact with Vehicle Spy. Therefore, the typical C programmer who understands the basics can be very productive in this environment.\
\
The automatically generated code was designed for developer productivity. So, features like the Visual Studio intellisense works well to automatically find database messages, Vehicle Spy API's, and application signal environmental variables.

![Figure 3: Visual Studio is a powerful IDE for developing and debugging C code.](../../../.gitbook/assets/visual_studio.gif)

### Requirements

You must have Visual C++ installed. Visual Studio 2010 and later are supported. If you have more than one version, Vehicle Spy uses the newest one. To use another one, select it for **Compiler override** in Tools -> Options -> Miscellaneous. The community edition is a [free download from the Microsoft web site](https://visualstudio.microsoft.com/vs/community/). The Visual Studio community edition is not as functional for [debugging](c-code-interface-object-names-debugging-and-common-mistakes.md) as the standard version and above (see Debugging for details). Please note that Visual Studio does not have to be installed **to run** C code projects that are already built. Simple examples can be [downloaded from the link here](https://cdn.intrepidcs.net/support/VehicleSpy/CCInterfaceExamples.rar).

### Protocol Support

The C Code Interface works at the signal level with all protocols. With CAN, CAN FD, LIN and Ethernet, you can also read and send the data bytes of messages. Contact our [technical support](https://intrepidcs.com/contact-us/) if you have requirements for other protocols.
