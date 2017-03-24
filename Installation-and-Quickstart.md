
Installation:
---

#### Install Plotter library 
Search for "Plotter" in the Arduino Library Manager.

___or___

Install manually with the [ZIP file of Plotter](https://github.com/devinaconley/arduino-plotter-for-library-manager/archive/master.zip).

---

#### Setup Listener
Download one of the following stand-alone listener options. Keep the folder intact so the application can access the library and source folders. **(Java Runtime Environment 8 required)**
- [Windows 32-bit](https://www.dropbox.com/s/vbgd4osedrfgep3/arduino-plotter-listener-windows32.zip?dl=1)
- [Windows 64-bit](https://www.dropbox.com/s/0x4xqv375h4j5hh/arduino-plotter-listener-windows64.zip?dl=1)
- [Linux 32-bit](https://www.dropbox.com/s/u0g1ey96aw14k9z/arduino-plotter-listener-linux32.zip?dl=1)
- [Linux 64-bit](https://www.dropbox.com/s/lsrpo5edb25sv3a/arduino-plotter-listener-linux64.zip?dl=1)
- [Mac OS X](https://www.dropbox.com/s/k6ej5jftofotlhk/arduino-plotter-listener-macosx.zip?dl=1) (Due to restrictions added by Gatekeeper, the new code signing feature for Mac, you will need to change your security settings to allow applications from all developers in order for this to option to run on Mac OS X. See issue [#7](/devinaconley/arduino-plotter/issues/7).)

___or___

Download the source directory from this repository ( ***listener/*** ) and run that with the Processing IDE.

---

Quickstart:
---

#### Usage in Arduino code
Include library
```arduino
#include "Plotter.h"
```

Declare global variables. Any variable that you want plotted should have global scope. You will also likely want the Plotter object to be accessible globally.
```arduino
double x;

Plotter p;
```

Create the Plotter object and add graphs as desired. When adding graphs, the first argument is a String with the title of the graph and the second argument is an int with the number of points displayed at any given time. These two arguments are followed by a String and your corresponding variable.
```arduino
void setup()
{
  p = Plotter();
  
  p.AddTimeGraph( "Some title of a graph", 500, "label for x", x );
}
```

Update variables as you normally would and call plot whenever you are ready. This example simply assigns arbitrary sine data.
```arduino
void loop()
{
  x = 10*sin( 2.0*PI*( millis() / 5000.0 ) );

  p.Plot(); // usually called within loop()
}
```

---

#### Using the Listener
Once the Arduino is running, start the listener application that you setup above.

![Start Listener Image](https://www.dropbox.com/s/9kyzory64369mjh/start_listener.png?raw=1)

The application will configure itself and your data should be plotted appropriately.

![Quick Start Results Image](https://www.dropbox.com/s/jcj7wilsu8fbzia/quickstart.png?raw=1)