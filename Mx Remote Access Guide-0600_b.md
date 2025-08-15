# **Mx Remote Access Guide**

**OMP-0600C**

**Version C- April 2023**

*Mx Version 9.1*

## *Remote Access Overview* **1**

Remote Access is used to control Mx from an external program. The external program may be running on the same computer, or on another networked computer. Remote Access supports the Mx Scripting command set.

The Remote Access application (provided as a 64-bit .NET DLL) makes it possible to control and access other computers running Mx software within the measurement environment. Having this capability enables remote control of the measurement process, saving data, etc. The computers must be connected through a local area network (LAN). The remote access dynamic link library functions are accessed with a user-written software program using a .NET compatible language, which includes C#, Visual Basic, etc.

Remote Access examples use C# exclusively.

A Remote Access API DLL, Zygo.MetroProXP.RemoteAccessClient.dll, is included with all installations of Mx 6.3.0.0 or later. This document describes the functionality contained within this API. See the examples provided in the Getting [Statrted](#page-14-0) section and the Example [Programs](#page-123-0) section.

In this document, the computer running the remote access control application may be referred to as the "client". Likewise, the running instance of Mx may be referred to as the "server". The client and server may be on the same or different computers.

This documentation covers Mx 8.0.0.0 and later.

**C# Reference**

For information on the C# programming language, go to: <https://msdn.microsoft.com/en-us/vstudio/hh341490>

### **1.1 Remote Access Requirements**

- Mx 6.3.0.0 or above is installed.
- Basic understanding of programming and some mid-level experience writing .NET applications.
- TCP port 8733must be open (via the firewall) on the remote Mx server).

#### *Getting Started with* **2** *Remote Access*

This section provides step-by-step quick start directions for Remote Access using Visual Studio.

Requires Visual Studio 2013 or later.

#### **Open Visual Studio**

1. On the Start page, click: New Project (Or, select File New Project in the Main Menu.)

#### **Create a New Project**

1. Select the Visual C# template. (number 1 below)
2. Select Console Application. (number 2 below)
3. Enter a Name for the project. (number 3 below)
4. Click OK. (number 4 below)
5. The following page opens.

#### **Add the Remote Access Reference**

- 1. Open the Solution Explorer pane. (number 1 below)
- 2. Expand the project. (number 2 below)
- 3. Right-click on References. (number 3 below)
- 4. Select Add Reference. (number 4 below)
- 5. In the Reference Manager window, click Browse鈥?
- 6. Navigate to the Remote Access folder. The default location is: C:\Program Files\Zygo\Mx\Utilities\RemoteAccess (number 1 below)
- 7. Select Zygo.MetroProXP.RemoteAccessClient.dll. (number 2 below)
- 8. Click Add. (number 3 below)
- 9. Check the box that corresponds to the Remote Access DLL. (number 1 below)
- 10. Click OK. (number 2 below)

#### **Add the Remote Access Using Directive**

1. In the Program.cs, add the following line to the end of the existing line using directives: using Zygo.MetroProXP.RemoteAccessClient; (see arrow below)

### **2.1 Getting Started Code**

Enter the code as shown in GettingStarted.cs example below.

This example also functions as a starting template for remote apps.

#### **GettingStarted.cs**

```
using System;
using System.IO;
using Zygo.MetroProXP.RemoteAccessClient;
namespace RemoteAccessClientSample
{
    /// <summary>
    /// Basic "Getting Started" remote access application. Can be used as a
    /// template for creating customized remote control solutions.
    /// </summary>
    class GettingStarted
    {
        static void Main(string[] args)
        {
            MxClient mxClient = null;
            try
            {
                // Create a new MxClient instance, supplied with the hostname
                // or address as a string, e.g., "localhost", "127.0.0.1".
                mxClient = new MxClient("localhost");
                // Connect to the remote Mx computer.
                mxClient.Connect(false);
                // Check the connection status.
                if (mxClient.Connected)
                {
                    Console.WriteLine("Successfully connected to Mx!");
                }
                else
                {
                    throw new Exception("Unable to connect to Mx.");
                }
            }
            catch (ZygoError ze)
            {
                // Catch any errors originating from Mx.
                Console.WriteLine(ze.Message);
                // Some ZygoErrors contain additional details stored in the
                // exception's InnerException.
                if (ze.InnerException != null)
                {
                    Console.WriteLine(ze.InnerException.Message);
                }
            }
            catch (Exception ex)
            {
                // Handle any exceptions not originating from Mx.
                Console.WriteLine(ex.Message);
            }
            finally
            {
                // Terminate the connection and nullify the MxClient instance.
                if (mxClient != null)
                {
                    Console.WriteLine("Disconnecting from Mx.");
                    mxClient.Terminate();
                }
```

```
mxClient = null;
                Console.WriteLine("Client disconnected.");
            }
            Console.WriteLine("Press any key to exit...");
            Console.ReadKey(true);
        }
    }
}
```

### **2.2 Create a 64-bit Build Configuration**

1. In the Standard toolbar, select Configuration Manager... from the Solution Platforms pull-down menu.

2. In the Configuration Manager window, select Active solution platform, and then select <New...>.

3. In the New Solution Platform window, select x64 from the pull-down menu. Then click OK.

4. In the Configuration Manager window, select x64 from the Active solution pull-down menu.

5. Select x64 in the Platform pull-down menu.

#### **Building the Test Application**

1. Check that Mx is running on the local computer.
2. In the Standard toolbar, click Start and run the rest application.
3. A console window will appear displaying the status of the connection to Mx. The remote application will disconnect from Mx once the message is displayed.

#### *Zygo.MetroProXP.* **3** *RemoteAccessClient Namespace*

The Remote Access API exposes a number of classes. Most of these classes communicate directly with Mx, whereas some only provide convenience data models, methods, etc. that are useful in writing Mx remote control applications. All that is required to access the API is to first add a reference to the provided DLL (e.g., through the Add Reference dialog in Microsoft Visual Studio), then import the namespace (e.g., via a using directive in C#). See the *Mx Remote Access Getting Started Guide* and the Example [Programs](#page-123-0) section.

### **3.1 Accessing Classes**

Most API classes and methods in this namespace are exposed via members of the MxClient class (detailed below). Every connection to an instance of Mx (the server) is represented by an instance of the MxClient class (the client). For example, suppose you have a connection to Mx corresponding to an instance of MxClient, myClient. If you wanted to check if an application is open, you would call the IsApplicationOpen() method of the Mx class as follows:

myClient.Mx.IsApplicationOpen();

### **3.2 Mx File Access**

The Remote Access API provides a number of ways to interact with various Mx-related files: opening and saving apps, loading and saving data, exporting process statistics, etc. It is important to note that these operations are performed by Mx. As such, file paths are relative to the remote machine.

# *MxClient Class* **4**

The MxClient class provides access to the remote control functionality of the Remote Access API. An instance of the MxClient class encapsulates a single connection to a running instance of Mx. A remote control application can connect to as many Mx instances as necessary, provided each is running on a different host. Mx can only accept one remote control connection at a time.

### **4.1 Client Initialization, Connection, and Termination**

Connecting to a remote Mx server requires two steps: client initialization and remote connection. The MxClient class exposes two constructors used to initialize the client. Creating an instance without providing parameters defaults to "localhost" as the hostname. Optionally, the server's hostname or IP address can be provided.

```
/// <summary>
/// Initializes a new instance of the MxClient class using the host "localhost"
/// </summary>
public MxClient();
/// Initializes a new instance of the MxClient class using the supplied hostname
/// <param name="host">
/// The hostname or IP address of the remote Mx server
/// </param>
public MxClient(string host);
```

Once the client instance is created, connecting is a simple matter of issuing the Connect command. The Connect command takes a single parameter, forceIfActive, which will force Mx to terminate any existing remote control connection prior to establishing this one. This is useful if a previous connection terminated unexpectedly.

```
/// <summary>
/// Connects to the remote Mx server
/// </summary>
/// <param name="forceIfActive">
/// If true, forces Mx to terminate any existing connection prior to
/// establishing this one
/// </param>
public void Connect(bool forceIfActive);
```

The Terminate command closes the remote connection. Every connection must be ended in this way.

```
/// <summary>
/// Terminates the remote connection to Mx
/// </summary>
public void Terminate();
```

The connection status can be queried via the Connected property.

```
/// <summary>
/// Returns true if connected to Mx, false otherwise
/// </summary>
public bool Connected;
```

### **4.2 Service Class Members**

Each remote control service class, documented later in this guide, is exposed as a public property of the MxClient class. These service classes are not intended to be created directly 鈥?the MxClient class is responsible for their creation and maintenance.

```
/// <summary>
/// The MxService instance associated with this client
/// </summary>
public MxService Mx;
/// <summary>
/// The InstrumentService instance associated with this client
/// </summary>
public InstrumentService Instrument;
/// <summary>
/// The MasksService instance associated with this client
/// </summary>
public MasksService Masks;
/// <summary>
/// The MotionService instance associated with this client
/// </summary>
public MotionService Motion;
/// <summary>
/// The PatternService instance associated with this client
/// </summary>
public PatternService Pattern;
/// <summary>
/// The RecipeService instance associated with this client
/// </summary>
public RecipeService Recipe;
/// <summary>
/// The SystemCommandsService instance associated with this client
```

/// </summary> public SystemCommandsService SystemCommands;

public UserInterfaceService UserInterface;

/// <summary> /// The UserInterfaceService instance associated with this client /// </summary>

# *Core Class* **5**

The Core class provides basic functionality for Mx remote access. Much of its functionality does not communicate directly with Mx but provides basic classes and methods that are useful for creating Mx remote control applications. The Core class is a top-level class, and, as such, is accessed directly, and not through the MxClient class. Descriptions of its members follow.

### **5.1 ZygoError Class**

The ZygoError class is a .NET System.Exception that originates from Mx. Not all calls to methods within the API that error out will throw a ZygoError exception. For example, some calls can result in other .NET exceptions such as NullReferenceException or InvalidOperationException. However, all errors that Mx sends back to the remote control application will be of type ZygoError.

```
/// <summary>
/// Exception type generated from Mx or an attempt to communicate with Mx
/// </summary>
public class ZygoError : Exception
{
    /// <summary>
    /// Constructor
    /// </summary>
    public ZygoError();
    /// <summary>
    /// Constructor
    /// </summary>
    /// <param name="message">
    /// Error message
    /// </param>
    public ZygoError(string message);
    /// <summary>
    /// Constructor
    /// </summary>
    /// <param name="message">
    /// Error message
    /// </param>
    /// <param name="inner">
    /// Inner exception
    /// </param>
    public ZygoError(string message, Exception inner);
}
```

### **5.2 Point2D Class**

}

A Point2D object represents an (x, y) coordinate for representing some Mx object's location (e.g. mask, fiducial).

```
/// <summary>
/// Represent (x,y) coordinate
/// </summary>
public class Point2D
{
    /// <summary>
    /// X-coordinate
    /// </summary>
    public double x;
    /// <summary>
    /// Y-coordinate
    /// </summary>
    public double y;
    /// <summary>
    /// Constructor
    /// </summary>
    /// <param name="x">X-coordinate
    /// </param>
    /// <param name="y">Y-coordinate
    /// </param>
    public Point2D(double x, double y);
```

Enumerations are a distinct type that consists of a set of named constants called the enumerator list.

### **6.1 Unit Enum**

The Unit enumeration defines all Mx-supported units of measurement. This is a top-level type, accessed directly rather than through the MxClient class.

```
/// <summary>
/// Mx Units
/// </summary>
public enum Unit
{
    NoUnits,
    // Linear
    Angstroms,
    CentiMeters,
    Feet,
    Inches,
    Meters,
    MicroInches,
    MicroMeters,
    Mils,
    MilliMeters,
    NanoInches,
    NanoMeters,
    // etc.
}
```

The Remote Access API includes support for more than 400 units. For a complete listing of the units defined in the Unit enum, refer to your IDE's auto-complete feature.

### **6.2 AxisType Enum**

The AxisType enumeration defines all Mx-supported standard stage axes. This is a top-level type, accessed directly rather than through the MxClient class.

```
/// <summary>
/// Summary description for AxisType
/// </summary>
public enum AxisType
{
    /// <summary>
    /// The axis type is not known
    /// </summary>
    Unknown,
    /// <summary>
    /// X-Axis
    /// </summary>
    X,
    /// <summary>
    /// Y-Axis
    /// </summary>
    Y,
    /// <summary>
    /// Z-Axis
    /// </summary>
    Z,
    /// <summary>
    /// Pitch, rotation about the X axis
    /// </summary>
    RX,
    /// <summary>
    /// Roll, rotation about the Y axis
    /// </summary>
    RY,
    /// <summary>
    /// Theta, rotation about the Z axis
    /// </summary>
    RZ
}
```

### **6.3 FileTypes Enum**

The FileTypes enumeration defines all Mx-defined file type categories. It is used for any of the get and set directory methods which require a FileType parameter.

![](_page_32_Figure_3.jpeg)

See Mx [Directory](#page-122-0) Types for the complete listing of Mx-supported file types.

### **6.4 AlignViewMode Enum**

The AlignViewMode enumeration defines the available Align/View modes. This enum is part of the Zygo.MetroProXP.RemoteAccessClient.Interface namespace. As such, the following line must be included at the beginning of the source file in order to use this enumeration:

```
using Zygo.MetroProXP.RemoteAccessClient.Interface;
```

The AlignViewMode enum is used for the InstrumentService class methods which require and return an AlignViewMode type.

```
/// <summary>
/// Align/View Mode
/// </summary>
public enum AlignViewMode
{
    /// <summary>
    /// The alignment mode is not known
    /// </summary>
    None,
    /// <summary>
    /// Alignment mode is active
    /// </summary>
    Align,
    /// <summary>
    /// View mode is active
    /// </summary>
    View
}
```

### **6.5 RingSpotMode Enum**

The RingSpotMode enumeration defines the available Ring/Spot modes. This enum is part of the Zygo.MetroProXP.RemoteAccessClient.Interface namespace. As such, the following line must be included at the beginning of the source file in order to use this enumeration:

```
using Zygo.MetroProXP.RemoteAccessClient.Interface;
```

The RingSpotMode enum is used for the InstrumentService class methods which require and return a RingSpotMode type.

```
/// <summary>
/// Ring/Spot Mode
/// </summary>
public enum RingSpotMode
{
    /// <summary>
    /// The mode is unknown or invalid
    /// </summary>
    None,
    /// <summary>
    /// Ring mode
    /// </summary>
    Ring,
    /// <summary>
    /// Spot mode
    /// </summary>
    Spot
```

}

### **6.6 SequenceOperation Enum**

The SequenceOperation enumeration defines the operations available for the Auto Sequence tool.

```
/// <summary>
/// Summary description for SequenceOperation
/// </summary>
public enum AxisType
{
    /// <summary>
    /// Operation is Measure
    /// </summary>
    Measure,
    /// <summary>
    /// Operation is run a Pattern
    /// </summary>
    Pattern,
    /// <summary>
    /// Operation is run a Recipe
    /// </summary>
    Recipe,
    /// <summary>
    /// Operation is run a Script
    /// </summary>
    Script
 }
```

### **6.7 DialogMode Enum**

The DialogMode enumeration defines the available dialog modes. A dialog mode represents the "alert" level of the dialog, e.g., message, warning, error. It also specifies which buttons are available in the dialog box, e.g., OK, Cancel, Yes, No. This enum is part of the Zygo.MetroProXP.RemoteAccessClient.Interface namespace. As such, the following line must be included at the beginning of the source file in order to use this enumeration:

using Zygo.MetroProXP.RemoteAccessClient.Interface;

The DialogMode enum is used for the UserInterfaceService class methods which require a DialogMode type.

```
/// <summary>
/// Modes for dialogs in the user interface service
/// </summary>
public enum DialogMode
{
    /// <summary>
    /// Show a simple message window using an OK button
    /// </summary>
    MessageOk,
    /// <summary>
    /// Show a simple error window using an OK button
    /// </summary>
    ErrorOk,
    /// <summary>
    /// Show a simple warning window using an OK button
    /// </summary>
    WarningOk,
    /// <summary>
    /// Show a simple confirmation window using Yes and No buttons
    /// </summary>
    ConfirmYesNo,
    /// <summary>
    /// Show a simple error window using OK and Cancel buttons
    /// </summary>
    ErrorOkCancel,
    /// <summary>
    /// Show a simple warning window using Yes and No buttons
    /// </summary>
    WarningYesNo,
    /// <summary>
    /// Show a simple message window using OK and Cancel buttons
    /// </summary>
    MessageOkCancel
}
```

### **6.8 DmiStatus Enum**

The DmiStatus enumeration defines status information for distance measuring instruments.

```
/// <summary>
/// DMI status values
/// </summary>
[Flags]
public enum DmiStatus
{
/// <summary>
/// No error has been detected. The position reported by the position instrument
/// should be reliable
/// </summary>
NoError = 0,
/// <summary>
/// An unknown error has occurred and the position reported by the position
instrument
/// is no longer reliable
/// </summary>
UnkownError = 0x00000001,
/// <summary>
/// The device has not been initialized
/// </summary>
NotInitialized = 0x00000002,
// =============================================================================
// --- CAN Coder
// =============================================================================
/// <summary>
/// The system error bit is set
/// </summary>
CanCoderSystemError = 0x00000004,
/// <summary>
/// The VSync signal was lost for a period of time
/// </summary>
CanCoderVSyncError = 0x00000008,
/// <summary>
/// The DMI is in an error state
/// </summary>
CanCoderDmiError = 0x00000010,
/// <summary>
/// The DLL is not locked
/// </summary>
CanCoderDllLockError = 0x00000020,
/// <summary>
```

```
/// The laser is not locked
/// </summary>
CanCoderLaserLockError = 0x00000040,
/// <summary>
/// Missing the reference signal
/// </summary>
CanCoderReferenceMissing = 0x00000080,
/// <summary>
/// The measure signal is missing for channel 1
/// </summary>
CanCoderMeasureMissingCH1 = 0x00000100,
/// <summary>
/// Quadrature velocity error on channel 1
/// </summary>
CanCoderQuadratureVelocityErrorCH1 = 0x00000200,
/// <summary>
/// Digital filter error on channel 1
/// </summary>
CanCoderDigitalFilterErrorCH1 = 0x00000400,
/// <summary>
/// Interpolator overflow on channel 1
/// </summary>
CanCoderInterpolatorOverflowCH1 = 0x00000800,
/// <summary>
/// Position overflow on channel 1
/// </summary>
CanCoderPositionOverflowCH1 = 0x00001000,
/// <summary>
/// The measure signal is missing for channel 2
/// </summary>
CanCoderMeasureMissingCH2 = 0x00002000,
/// <summary>
/// Quadrature velocity error on channel 2
/// </summary>
CanCoderQuadratureVelocityErrorCH2 = 0x00004000,
/// <summary>
/// Digital filter error on channel 2
/// </summary>
CanCoderDigitalFilterErrorCH2 = 0x00008000,
/// <summary>
/// Interpolator overflow on channel 2
/// </summary>
CanCoderInterpolatorOverflowCH2 = 0x00010000,
```

```
/// <summary>
/// Position overflow on channel 2
/// </summary>
CanCoderPositionOverflowCH2 = 0x00020000,
// =============================================================================
// --- CAN Accumulator
// =============================================================================
/// <summary>
/// Status fault bit
/// </summary>
CanAccumFault = 0x00040000,
/// <summary>
/// A-Quad-B signal lost
/// </summary>
CanAccumAQuadBLost = 0x00080000,
// =============================================================================
// --- Serial Port Devices
// =============================================================================
/// <summary>
/// The communication port is not open
/// </summary>
CommNotOpen = 0x00100000,
/// <summary>
/// There was a timeout reading from the communication port
/// </summary>
CommTimeout = 0x00200000,
/// <summary>
/// There was an error parsing the data from the communication port
/// </summary>
CommParseError = 0x00400000,
// =============================================================================
// --- Motion Axis
// =============================================================================
/// <summary>
/// The position value has not been updated
/// </summary>
MotionPositionNotUpdated = 0x00800000,
/// <summary>
/// The associated motion axis has a fault
/// </summary>
MotionFault = 0x01000000,
    }
}
```

# *MxService Class* **7**

The MxService class provides basic high-level Mx functionality.

### **7.1 Application Methods**

The MxService class provides methods for dealing with applications. It can check to see if an application is open, open an application given a valid filename, close the current application, and save the current application to a given filename. Note that any unsaved changes made to an application will be discarded when closing an app or opening a new app via a remote control application.

```
/// <summary>
/// Get value indicating whether an Mx application is open
/// </summary>
/// <returns>
/// True if open
/// </returns>
public bool IsApplicationOpen();
/// <summary>
/// Retrieves the full path of the current application
/// </summary>
/// <returns>
/// The full path of the current application if open; null otherwise
/// </returns>
public string GetApplicationPath();
/// <summary>
/// Open requested Mx application
/// </summary>
/// <param name="fileName">
/// Full filepath to load from
/// </param>
public void OpenApplication(string fileName);
/// <summary>
/// Close current Mx application
/// </summary>
public void CloseApplication();
/// <summary>
/// Save current open Mx application as specified filename
/// </summary>
/// <param name="fileName">
/// Full filepath to save to
/// </param>
public void SaveApplicationAs(string fileName);
```

### **7.2 Settings Methods**

The MxService class provides methods for loading and saving settings.

```
/// <summary>
/// Load Mx settings
/// </summary>
/// <param name="fileName">
/// Full filepath to load from
/// </param>
public void LoadSettings(string fileName);
/// <summary>
/// Save Mx settings
/// </summary>
/// <param name="fileName">
/// Full filepath to save to
/// </param>
public void SaveSettings(string fileName);
```

### **7.3 Data Methods**

The MxService class provides several methods for dealing with data. It can analyze the data, load and save measurement and signal data, and reset the current data.

```
/// <summary>
/// Analyze current data
/// </summary>
public void Analyze();
/// <summary>
/// Load Mx data from specified filename
/// </summary>
/// <param name="fileName">
/// Full filepath to load from
/// </param>
public void LoadData(string fileName);
/// <summary>
/// Save Mx data to specified filename
/// </summary>
/// <param name="fileName">
/// Full filepath to save to
/// </param>
public void SaveData(string fileName);
/// <summary>
/// Load Mx signal data from specified filename
/// </summary>
/// <param name="fileName">
/// Full filepath to load from
/// </param>
public void LoadSignalData(string fileName);
/// <summary>
/// Save Mx signal data to specified filename
/// </summary>
/// <param name="fileName">
/// Full filepath to save to
/// </param>
public void SaveSignalData(string fileName);
/// <summary>
/// Reset current data
/// </summary>
public void ResetData();
```

### **7.4 Results, Attributes, and Controls Methods**

The MxService class provides several methods for dealing with results, attributes, and controls. It can get and set numbers with specified units. The numeric values are specified as doubles, and the units are a Unit type or a string. String values can be set and retrieved. Selection controls can be set by string, specifying the value as the (case-sensitive) desired control string value. Boolean (true/false, on/off) controls can be set by passing the desired bool value.

The path to a particular result, control, or attribute to get/set the number of is represented as an array of strings. For example:

- 路{"Analysis", "Surface", "Surface Parameters", "Height Parameters", "PV"}
- 路{"Analysis", "Surface", "Areal ISO Parameters", "Height Parameters", "Sa"}
- 路{"Analysis", "Surface", "RMS"}

This path can be identified by selecting the Identify option in the context menu of the specified item in a grid. Right-clicking the item in the Identify dialog and selecting the Copy option will copy the path to the clipboard. See Example [Programs.](#page-123-0)

Custom results must be created by the Mx Custom Results tool prior to being accessed in an application. To create a custom result:

- Select the "Tools > Custom Results" option from the Mx main menu.
- Leave the "Results and Attributes" section empty.
- Click the "New" button in the "Custom Results" section.
- Enter a unique Name, a Return Type, and a Unit Category for your custom result.
- Leave the expression editor empty and click "OK".
- The custom result can now be accessed by path rooted at {"Analysis", "Custom"}.

```
/// <summary>
```

```
/// Get attribute number value associated with specified attribute
```

```
/// </summary>
/// <param name="path">
/// Path of given number
/// </param>
/// <param name="units">
/// Desired Unit for given number
/// </param>
/// <returns>
/// Number value in requested units
/// </returns>
public double GetAttributeNumber(string[] path, Unit units);
public double GetAttributeNumber(string[] path, string units);
/// <summary>
/// Get string value associated with specified attribute
/// </summary>
/// <param name="path">
/// Path of given number
/// </param>
/// <returns>
/// String value
/// </returns>
public string GetAttributeString(string[] path);
/// <summary>
/// Get number value associated with specified control
/// </summary>
/// <param name="path">
/// Path of given number
/// </param>
/// <param name="units">
/// Desired Unit for given number
/// </param>
/// <returns>
/// Number value in requested units
/// </returns>
public double GetControlNumber(string[] path, Unit units);
public double GetControlNumber(string[] path, string units);
/// <summary>
/// Get string value associated with specified control
/// </summary>
/// <param name="path">Path of given number
/// </param>
/// <returns>String value
/// </returns>
public string GetControlString(string[] path);
/// <summary>
/// Get boolean value associated with specified control
/// </summary>
/// <param name="path">
/// Path of given Boolean
/// </param>
```

```
/// <returns>
/// Boolean value
/// </returns>
public bool GetControlBool(string[] path);
/// <summary>
/// Get result number value associated with specified result
/// </summary>
/// <param name="path">
/// Path of given number
/// </param>
/// <param name="units">
/// Desired Unit for given number
/// </param>
/// <returns>
/// Number value in requested units
/// </returns>
public double GetResultNumber(string[] path, Unit units);
public double GetResultNumber(string[] path, string units);
/// <summary>
/// Get string value associated with specified result
/// </summary>
/// <param name="path">
/// Path of given number
/// </param>
/// <returns>
/// String value
/// </returns>
public string GetResultString(string[] path);
/// <summary>
/// Set number value associated with control
/// </summary>
/// <param name="path">
/// Path of given number
/// </param>
/// <param name="numberValue">
/// Desired value as a number
/// </param>
/// <param name="units">
/// Unit for desired value
/// </param>
public void SetControlNumber(string[] path, double numberValue, Unit units);
public void SetControlNumber(string[] path, double numberValue, string units);
/// <summary>
/// Set string value associated with control
/// </summary>
/// <param name="path">
/// Path of given number
/// </param>
/// <param name="stringValue">
/// Desired value as a string
```

```
/// </param>
public void SetControlString(string[] path, string stringValue);
/// <summary>
/// Set boolean value associated with control
/// </summary>
/// <param name="path">
/// Path of given boolean
/// </param>
/// <param name="value">
/// Desired value as a boolean
/// </param>
public void SetControlBool(string[] path, bool value);
/// <summary>
/// Set number value associated with custom result
/// </summary>
/// <param name="path">
/// Path of given number
/// </param>
/// <param name="numberValue">
/// Desired value as a number
/// </param>
/// <param name="units">
/// Unit for desired value
/// </param>
public void SetResultNumber(string[] path, double numberValue, Unit units);
public void SetResultNumber(string[] path, double numberValue, string units);
/// <summary>
/// Set string value associated with custom result
/// </summary>
/// <param name="path">
/// Path of given number
/// </param>
/// <param name="stringValue">
/// Desired value as a string
/// </param>
public void SetResultString(string[] path, string stringValue);
```

### **7.5 Other Results Methods**

The MxService class provides several other methods for dealing with results. It can clear and store current process statistics. It can also initiate Log Reports.

```
/// <summary>
/// Clear process statistics
/// </summary>
public void ClearProcessStats();
/// <summary>
/// Store process statistics
/// </summary>
public void StoreProcessStats();
/// <summary>
/// Log reports
/// </summary>
public void LogReports();
```

### **7.6 Data Matrix Methods**

The MxService class provides several methods for obtaining the position and dimensions of an Mx data matrix (map/plot). The data matrix is specified by supplying the Control object of a particular overlay. The data matrix corresponds to the currently visible plot in this overlay.

```
/// <summary>
/// Retrieves the X-coordinate of the geometric center of the data matrix
/// </summary>
/// <param name="control">
/// The Control containing the plot
/// </param>
/// <param name="units">
/// Unit for the returned value
/// </param>
/// <returns>
/// The value converted to the specified units
/// </returns>
public double GetDataCenterX(Control control, Unit units);
public double GetDataCenterX(Control control, string units);
/// <summary>
/// Retrieves the Y-coordinate of the geometric center of the data matrix
/// </summary>
/// <param name="control">
/// The Control containing the plot
/// </param>
/// <param name="units">
/// Units for the returned value
/// </param>
/// <returns>The value converted to the specified units
</returns>
```

```
public double GetDataCenterY(Control control, Unit units);
public double GetDataCenterY(Control control, string units);
/// <summary>
/// Retrieves the X-coordinate of the origin (upper-left corner) of the data matrix
/// </summary>
/// <param name="control">
/// The Control containing the plot
/// </param>
/// <param name="units">
/// Unit for the returned value
/// </param>
/// <returns>The value converted to the specified units
/// </returns>
public double GetDataOriginX(Control control, Unit units);
public double GetDataOriginX(Control control, string units);
/// <summary>
/// Retrieves the Y-coordinate of the origin (upper-left corner) of the data matrix
/// </summary>
/// <param name="control">
/// The Control containing the plot
/// </param>
/// <param name="units">
/// Unit for the returned value
/// </param>
/// <returns>
/// The value converted to the specified units
/// </returns>
public double GetDataOriginY(Control control, Unit units);
public double GetDataOriginY(Control control, string units);
/// <summary>
/// Retrieves the X-dimension of the data matrix
/// </summary>
/// <param name="control">
/// The Control containing the plot
/// </param>
/// <param name="units">
/// Unit for the returned value
/// </param>
/// <returns>
/// The value converted to the specified units
/// </returns>
public double GetDataSizeX(Control control, Unit units);
public double GetDataSizeX(Control control, string units);
/// <summary>
/// Retrieves the Y-dimension of the data matrix
/// </summary>
/// <param name="control">
/// The Control containing the plot
/// </param>
/// <param name="units">
```

```
/// Unit for the returned value
/// </param>
/// <returns>The value converted to the specified units
/// </returns>
public double GetDataSizeY(Control control, Unit units);
public double GetDataSizeY(Control control, string units);
```

### **7.7 Annotations Grid Methods**

The MxService class provides several methods for working with Annotations in Mx. Annotations can be created, modified, deleted, and retrieved.

```
/// <summary>
/// Create a new Annotation in Mx
/// </summary>
/// <param name="annotationLabel">
/// The label/name of the new annotation
/// </param>
/// <param name="annotationValue">
/// The new string value
/// </param>
public void CreateAnnotation(string annotationLabel, string annotationValue);
/// <summary>
/// Delete an Annotation in Mx
/// </summary>
/// <param name="path">
/// The path of the annotation to delete
/// </param>
public void DeleteAnnotation(string[] path);
/// <summary>
/// Modify an existing Mx Annotation
/// </summary>
/// <param name="path">
/// The label/name of the annotation to modify
/// </param>
/// <param name="value">
/// The new string value
/// </param>
public void SetAnnotation(string[] path, string value);
/// <summary>
/// Gets the string value associated with a given Mx annotation
/// </summary>
/// <param name="path">
/// The path of the annotation
/// </param>
public string GetAnnotation(string[] path);
```

### **7.8 Logging Methods**

The MxService class provides several methods for writing to the system log/Event Viewer.

```
/// <summary>
/// Logs a message with the Info level
/// </summary>
/// <param name="message">
/// The message to write to the system log
/// </param>
public void LogInfo(string message);
/// <summary>
/// Logs a message with the Error level
/// </summary>
/// <param name="message">
/// The message to write to the system log
/// </param>
public void LogError(string message); LogError
/// <summary>
/// Logs a message with the Fatal level
/// </summary>
/// <param name="message">
/// The message to write to the system log
/// </param>
public void LogFatal(string message);
```

### **7.9 Script Methods**

The MxService class provides the ability to execute a Python script in Mx. This script runs as if the script was executed directly from the Mx Script Editor, or via a Run Script toolbar button.

```
/// <summary>
/// Run the specified script
/// </summary>
/// <param name="fileName">
/// Path of the script to run
/// </param>
public void RunScript(string fileName);
```

### **7.10 User Defined Waves Methods**

The MxService class has a method to set the User Defined Waves.

```
/// <summary>
/// Sets the user defined waves to given value in nanometers
/// </summary>
/// <param name="valueToSet">
/// Value to set user defined waves in nanometers
/// </param>
public void SetUserDefinedWaves(double valueToSet);
```

### **7.11 Auto Save Methods**

```
/// <summary>
/// Returns the state of the Enable Auto Save Data control
/// </summary>
/// <returns>
/// True if enabled, False if disabled
/// </returns>
public bool GetAutoSaveDataStatus();
/// <summary>
/// Sets the state of the Enable Auto Save Data control
/// </summary>
/// <param name="status">
/// True to enable, False to disable
/// </param>
public void SetAutoSaveDataStatus(bool status);
```

### **7.12 Auto Sequence Methods**

```
/// <summary>
/// Starts an auto sequence operation
/// </summary>
/// <param name="count">
/// How many times to perform operation, 0 if continuous (until aborted)
/// </param>
public void StartSequence(int count)
/// <summary>
/// Sets up an auto sequence operation
/// </summary>
/// <param name="sequenceOperation">
/// Operation to perform (measure, pattern, recipe, script)
/// </param>
/// <param name="startDelay">
/// Start delay in seconds
/// </param>
/// <param name="interval">
/// Interval between operations in seconds
/// </param>
/// <param name="scriptName">
/// Name of script to execute
/// </param>
public void AutoSequence(SequenceOperation sequenceOperation, int startDelay,
int interval, string scriptName)
```

# *InstrumentService Class* **8**

The InstrumentService class provides functionality for requesting operations that require a tool. For the two enumerations, see [AlignViewMode](#page-33-0) [Enum](#page-33-0) and [RingSpotMode](#page-34-0) [Enum.](#page-34-0)

### **8.1 Align-View Mode Methods**

The InstrumentService class has methods to obtain and change the align-view mode. These methods make use of the AlignViewMode enumeration.

```
/// <summary>
/// Gets the Align/View mode
/// </summary>
/// <returns>
/// Current Align/View mode
/// </returns>
public AlignViewMode GetAlignViewMode();
/// <summary>
/// Sets the Align/View mode
/// </summary>
/// <param name="mode">
/// Target Align/View mode
/// </param>
public void SetAlignViewMode(AlignViewMode mode);
```

### **8.2 Ring-Spot Mode Methods**

The InstrumentService class has methods to obtain and change the ring-spot mode. These methods make use of the RingSpotMode enumeration.

```
/// <summary>
/// Gets the Ring/Spot mode
/// </summary>
/// <returns>
/// Current Ring/Spot mode
/// </returns>
public RingSpotMode GetRingSpotMode();
/// <summary>
/// Sets the Ring/Spot mode
/// </summary>
/// <param name="mode">
/// Target Ring/Spot mode
/// </param>
public void SetRingSpotMode(RingSpotMode mode);
```

### **8.3 Acquisition Methods**

The InstrumentService class has methods for acquiring data on the host instrument. It can acquire data with or without analysis. Acquisition can be performed synchronously or asynchronously by setting the wait parameter appropriately. Asynchronous calls to these methods return a Task Id string which identifies the operation. Note that all asynchronous methods **must** have a call to the corresponding wait method, as specified in the remarks section of the method's documentation.

```
/// <summary>
/// Acquire data without analysis
/// </summary>
/// <param name="wait">
/// True to block until acquisition completes
/// </param>
/// <returns>
/// Task Id
/// </returns>
/// <remarks>
/// Asynchronous calls of this method must be paired with a call to
/// WaitForAcquisitionComplete()
/// </remarks>
public string Acquire(bool wait = true);
/// <summary>
/// Perform a measurement
/// </summary>
/// <param name="wait">
/// True to block until acquisition completes
/// </param>
/// <returns>
/// Task Id
/// </returns>
/// <remarks>
/// Asynchronous calls of this method must be paired with a call to
/// WaitForMeasureComplete()
/// </remarks>
public string Measure(bool wait = true);
/// <summary>
/// Returns frame of intensity data from camera
/// </summary>
/// <param name="align_view">
/// Whether the current (0), align (1), or view (2) camera
/// </param>
/// <returns>
/// Frame as a jagged int array
/// </returns>
public int[][] AcquireFrame(int align_view);
/// <summary>
/// Returns a frame from the camera
/// </summary>
/// <param name="align_view">
/// Whether current (0), align (1), or view (2) camera
/// </param>
/// <returns>
/// Frame as an array
/// </returns>
public AcquireFrame(int align_view);
```

### **8.4 Asynchronous Acquisition Methods**

The InstrumentService class has methods for checking on and waiting for asynchronous Acquire and Measure operations. These methods take a Task Id string, returned by the corresponding acquisition method, which identifies the operation.

```
/// <summary>
/// Return if the specified asynchronous frame grab has completed
/// </summary>
/// <param name="taskId">
/// Task ID
/// </param>
/// <returns>
/// True if task complete
/// </returns>
public bool IsFrameGrabComplete(string taskId);
/// <summary>
/// Waits until the specified asynchronous frame grab has completed
/// </summary>
/// <param name="taskId">
/// Task ID
/// </param>
/// <param name="timeout">
/// Maximum time to wait in milliseconds; negative for infinite
/// </param>
public void WaitForFrameGrabComplete(string taskId, double timeout);
/// <summary>
/// Return if the specified asynchronous acquisition has completed
/// </summary>
/// <param name="taskId">
/// Task ID
/// </param>
/// <returns>
/// True if task complete
/// </returns>
public bool IsAcquisitionComplete(string taskId);
/// <summary>
/// Waits until the specified asynchronous acquisition has completed
/// </summary>
/// <param name="taskId">
/// Task ID
/// </param>
/// <param name="timeout">
/// Maximum time to wait in milliseconds; negative for infinite
/// </param>
public void WaitForAcquisitionComplete(string taskId, double timeout);
/// <summary>
/// Return if the specified asynchronous measurement has completed
/// </summary>
```

```
/// <param name="taskId">
/// Task ID
/// </param>
/// <returns>
/// True if task complete
/// </returns>
/// <remarks>
/// This method is not valid for asynchronous Acquire() tasks
/// </remarks>
public bool IsMeasureComplete(string taskId);
/// <summary>
/// Waits until the specified asynchronous measurement has completed
/// </summary>
/// <param name="taskId">
/// Task ID
/// </param>
/// <param name="timeout">
/// Maximum time to wait in milliseconds; negative for infinite
/// </param>
/// <remarks>
/// This method is not valid for asynchronous Acquire() tasks
/// </remarks>
public void WaitForMeasureComplete(string taskId, double timeout);
```

### **8.5 Optimization Methods**

The InstrumentService class has several methods for optimizing the host instrument. It can auto optimize the tilt, focus, light-level, etc. It can also perform auto lateral calibration and auto center, provided the operation's prerequisites are met.

```
/// <summary>
/// Perform an auto focus
/// </summary>
public void AutoFocus();
/// <summary>
/// Perform an auto tilt
/// </summary>
public void AutoTilt();
/// <summary>
/// Perform an auto focus and then an auto tilt
/// </summary>
public void AutoFocusTilt();
/// <summary>
/// Perform an auto light level
/// </summary>
public void AutoLightLevel();
/// <summary>
/// Perform auto lateral calibration based on the specified length
/// and Unit; Requires valid calibration surface data to be present
/// </summary>
/// <param name="length">
/// Length value of the size of the calibration artifact
/// </param>
/// <param name="units">
/// Unit for the length of the size of the calibration artifact
/// </param>
public void AutoLateralCalibration(double length, Unit units);
/// <summary>
/// Performs an auto center acquisition if available
/// </summary>
public void AutoCenter();
```

### **8.6 Turret Methods**

The InstrumentService class has a couple of methods for dealing with the turret. It can get the current position and request a move to a specified position.

```
/// <summary>
/// Gets the turret's current position
/// </summary>
public int GetTurret();
/// <summary>
/// Moves the turret to the selected position
/// </summary>
/// <param name="position">
/// </param>
public void MoveTurret(int position);
```

### **8.7 Zoom Methods**

The InstrumentService class has several methods for handling the zoom. It can get and set the current zoom, get the minimum and maximum zooms, lock and unlock the zoom.

```
/// <summary>
/// Gets the current image zoom value
/// </summary>
public double GetZoom();
/// <summary>
/// On systems with the motorized zoom option, this command will move to
/// the specified image zoom. An error is reported if the system does not
/// have the zoom option, or if the zoom value is not recognized or is not
/// available in the system.
/// </summary>
/// <param name="zoom">Target zoom value, e.g. 1, 0.75, etc.
/// </param>
public void SetZoom(double zoom);
/// <summary>
/// Gets the maximum zoom value
/// </summary>
/// <returns>The maximum zoom value
/// </returns>
public double GetMaximumZoom();
/// <summary>
///Gets the minimum zoom value
/// </summary>
/// <returns>The minimum zoom value
/// </returns>
public double GetMinimumZoom();
/// <summary>
```

```
/// Locks the zoom
/// </summary>
public void LockZoom();
/// <summary>
/// Unlocks the zoom
/// </summary>
public void UnlockZoom();
```

### **8.8 Light Level Methods**

The InstrumentService class can get and set the current light level on the host instrument.

```
/// <summary>
/// Gets the light level as a percentage of the total range
/// </summary>
/// <returns>The light level as a percentage
/// </returns>
public double GetLightLevel();
/// <summary>
/// Sets the light level to the given percentage
/// </summary>
public void SetLightLevel(double lightLevel);
```

### **8.9 Wand Status Method**

The InstrumentService class can enable and disable the wand on the host instrument.

```
/// <summary>
/// Enables or disables the wand
/// </summary>
/// <param name="enabled">True to enable the wand
/// </param>
public void SetWandEnabled(bool enabled);
```

### **8.10 Camera Information Methods**

The InstrumentService class can get and set certain details about the instrument's camera.

```
/// <summary>
/// Gets the camera resolution of the active instrument,
/// else the resolution of the data
/// </summary>
/// <param name="units">
/// Desired Unit for the return value
/// </param>
/// <returns>
/// The current resolution in the specified Unit
/// </returns>
public double GetCameraResolution(Unit units);
public double GetCameraResolution(string units);
```

```
/// <summary>
/// Gets the X camera dimension resolution of the active instrument,
/// else the X dimension of the surface data
/// </summary>
/// <param name="units">
/// Desired Unit for the return value
/// </param>
/// <returns>
/// The current X camera resolution in the specified Unit
/// </returns>
public double GetCameraSizeX(Unit units);
public double GetCameraSizeX(string units);
/// <summary>
/// Gets the Y camera dimension resolution of the active instrument,
/// else the Y dimension of the surface data
/// </summary>
/// <param name="units">
/// Desired Unis for the return value
/// </param>
/// <returns>
/// The current Y camera resolution in the specified Unit
/// </returns>
public double GetCameraSizeY(Unit units);
public double GetCameraSizeY(string units);
/// <summary>
/// Sets the camera resolution (effective pixel spacing) for subsequent
measurements.
/// This is equivalent to using the interactive Lateral Calibrator and entering the
resolution.
/// This command requires an active instrument with the appropriate application
opened in Mx.
/// You cannot recalibrate existing data that is loaded into the application.
/// For profilers, this command sets the resolution for the current objective and
zoom calibration.
/// </summary>
/// <param name="value">
/// The numeric value of the lateral resolution. To clear the current calibration,
/// set this value to <c>0.0</c>.
/// </param>
/// <param name="units">
/// The units corresponding to the lateral resolution value.
/// </param>
public void SetCameraResolution(double value, string units);
```

### **8.11 Instrument Hardware Methods**

The InstrumentService class can enable or disable the sleep mode of the host instrument. By default, sleep mode is disabled when a remote control application is connected.

```
/// <summary>
/// Enables or disables the sleep mode
/// </summary>
/// <param name="enabled">
/// True to enable sleep mode
/// </param>
public void SetSleepModeEnabled(bool enabled);
```

The InstrumentService class can return the name of the current instrument type.

```
/// <summary>
/// Returns the display name of the current instrument type
/// </summary>
/// <returns>
/// The name of the current system type.
/// </returns>
public void GetSystemTypeName();
```

The InstrumentService class provides SDO read and write commands for the hardware.

```
/// <summary>
/// Perform an SDO read operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to read from
/// </param>
/// <param name="index">
/// The index to read from
/// </param>
/// <param name="subindex">
/// The subindex to read from
/// </param>
/// <returns>
/// The value from the instrument
/// </returns>
public int ReadSdoInt8(byte nodeid, int index, int subindex);
/// <summary>
/// Perform an SDO write operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to write to
/// </param>
/// <param name="index">
/// The index to write to
/// </param>
/// <param name="subindex">
/// The subindex to write to
/// </param>
/// <param name="val">
/// The value to write
/// </param>
public void WriteSdoInt8(byte nodeid, int index, int subindex, int val);
```

```
/// <summary>
/// Perform an SDO read operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to read from
/// </param>
/// <param name="index">
/// The index to read from
/// </param>
/// <param name="subindex">
/// The subindex to read from
/// </param>
/// <returns>
/// The value from the instrument
/// </returns>
public int ReadSdoInt16(byte nodeid, int index, int subindex);
/// <summary>
/// Perform an SDO write operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to write to
/// </param>
/// <param name="index">
/// The index to write to
/// </param>
/// <param name="subindex">
/// The subindex to write to
/// </param>
/// <param name="val">
/// The value to write
/// </param>
public void WriteSdoInt16(byte nodeid, int index, int subindex, int val);
/// <summary>
/// Perform an SDO read operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to read from
/// </param>
/// <param name="index">
/// The index to read from
/// </param>
/// <param name="subindex">
/// The subindex to read from
/// </param>
/// <returns>
/// The value from the instrument
/// </returns>
public int ReadSdoInt32(byte nodeid, int index, int subindex);
/// <summary>
/// Perform an SDO write operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to write to
/// </param>
/// <param name="index">
/// The index to write to
```

### **Mx Remote Access Guide**

```
/// </param>
/// <param name="subindex">
/// The subindex to write to
/// </param>
/// <param name="val">
/// The value to write
</param>
public void WriteSdoInt32(byte nodeid, int index, int subindex, int val);
/// <summary>
/// Perform an SDO read operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to read from
/// </param>
/// <param name="index">
/// The index to read from
/// </param>
/// <param name="subindex">
/// The subindex to read from
/// </param>
/// <returns>
/// The value from the instrument
/// </returns>
public float ReadSdoReal32(byte nodeid, int index, int subindex);
/// <summary>
/// Perform an SDO write operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to write to
/// </param>
/// <param name="index">
/// The index to write to
/// </param>
/// <param name="subindex">
/// The subindex to write to
/// </param>
/// <param name="val">
/// The value to write
/// </param>
public void WriteSdoReal32(byte nodeid, int index, int subindex, float val);
/// <summary>
/// Perform an SDO read operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to read from
/// </param>
/// <param name="index">
/// The index to read from
/// </param>
/// <param name="subindex">
/// The subindex to read from
/// </param>
/// <returns>The value from the instrument
/// </returns>
public double ReadSdoReal64(byte nodeid, int index, int subindex);
/// <summary>
```

```
/// Perform an SDO write operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to write to
/// </param>
/// <param name="index">
/// The index to write to
/// </param>
/// <param name="subindex">
/// The subindex to write to
/// </param>
/// <param name="val">
/// The value to write
/// </param>
public void WriteSdoReal64(byte nodeid, int index, int subindex, double val);
/// <summary>
/// Perform an SDO read operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to read from
/// </param>
/// <param name="index">
/// The index to read from
/// </param>
/// <param name="subindex">
/// The subindex to read from
/// </param>
/// <returns>The value from the instrument
/// </returns>
public string ReadSdoStr(byte nodeid, int index, int subindex);
/// <summary>
/// Perform an SDO write operation on the host instrument
/// </summary>
/// <param name="nodeid">
/// The node id to write to
/// </param>
/// <param name="index">
/// The index to write to
/// </param>
/// <param name="subindex">
/// The subindex to write to
/// </param>
/// <param name="val">The value to write
/// </param>
public void WriteSdoStr(byte nodeid, int index, int subindex, string val);
```

### **8.12 MST Methods**

The InstrumentService class has methods to calculate MST geometry and MST homogeneity.

```
/// <summary>
/// Performs the MST calculate geometry command
/// </summary>
public void CalculateGeometry();
/// <summary>
/// Performs the MST calculate homogeneity command
/// </summary>
public void CalculateHomogeneity();
```

### **8.13 DMI Methods**

The InstrumentService class has methods to interface with distance measuring instruments (DMIs).

```
/// <summary>
/// Gets whether the instrument has a distance measuring instrument (DMI)
/// </summary>
/// <returns>
/// True if the instrument has a DMI; otherwise, false
/// </returns>
public bool IsDmiActive();
/// <summary>
/// Gets whether the distance measuring instrument (DMI) is ready to
/// read positions; If not, call <see cref="ResetDmi"/>.
/// </summary>
/// <returns>
/// The comma separated list of DMI status values
/// </returns>
public DmiStatus GetDmiStatus();
/// <summary>
/// Gets the current position of the distance measuring instrument (DMI)
/// </summary>
/// <param name="units">
/// Desired units for the return value
/// </param>
/// <returns>
/// The current DMI position in the specified units or <see cref="Double.NaN"/>
/// if the position cannot be read
/// </returns>
public double GetDmiPosition(string units);
/// <summary>
/// Resets and initializes the distance measuring instrument (DMI)
/// </summary>
public void ResetDmi();
```

### **8.14 DynaPhase Methods**

The InstrumentService class has methods to perform DynaPhase Single, Production, and Movie measurements as well as various other commands to interact with the DynaPhase wizard.

The DynaPhase class has access to the DynaPhaseSingle, DynaPhaseProduction, and DynaPhaseMovie classes, as well as general methods to check whether the Wizard is currently active and if a calibration is required.

```
/// <summary>
/// Returns whether or not calibration is required
/// </summary>
public bool IsCalibrationRequired;
/// <summary>
/// Returns whether a wizard is currently active
/// </summary>
public bool IsWizardActive;
/// <summary>
/// Gets the interface for DynaPhase Single measurements
/// </summary>
public DynaPhaseSingle DynaPhaseSingle;
/// <summary>
/// Gets the interface for DynaPhase Production measurements
/// </summary>
public DynaPhaseProduction DynaPhaseProduction;
/// <summary>
/// Gets the interface for DynaPhase Movie measurements
/// </summary>
public DynaPhaseMovie DynaPhaseMovie;
```

The DynaPhaseSingle class has methods to perform a DynaPhase Single measurement (starting and moving through the wizard), getting the text the wizard is prompting the user, and getting a bitmap image of the wizard.

```
/// <summary>
/// Gets the image relevant to the current measurement step
/// </summary>
public System.Drawing.Bitmap CurrentWizardImage;
/// <summary>
/// Gets the text of the current user prompt
/// </summary>
public string PromptText;
/// <summary>
/// Starts the DynaPhase Single wizard
/// </summary>
public void Start();
/// <summary>
/// Moves to the next wizard step
/// </summary>
public void Next();
/// <summary>
/// Cancels out of the wizard
```

```
/// </summary>
public void Cancel();
```

The DynaPhaseProduction class has methods to perform a DynaPhase Production measurement (starting and moving through the wizard), getting the text the wizard is prompting the user, and getting a bitmap image of the wizard.

```
/// <summary>
/// Gets the image relevant to the current measurement step
/// </summary>
public System.Drawing.Bitmap CurrentWizardImage;
/// <summary>
/// Gets the text of the current user prompt
/// </summary>
public string PromptText;
/// <summary>
/// Starts the DynaPhase Production wizard
/// </summary>
public void Start();
/// <summary>
/// Moves to the next wizard step
/// </summary>
public void Next();
/// <summary>
/// Aborts the measurement
/// </summary>
public void AbortMeasurement()
```

The DynaPhaseMovie class has methods to perform a DynaPhase Movie measurement (starting and stopping the recording) and setting the various movie mode parameters.

```
/// <summary>
/// Initializes the DynaPhase Movie mode acquisition
/// </summary>
public void Initialize();
/// <summary>
/// Starts recording the DynaPhase movie
/// </summary>
public void StartRecording();
/// <summary>
/// Stops the DynaPhase Movie acquisition
/// </summary>
public void Stop();
/// <summary>
/// Aborts the DynaPhase Movie acquisition
/// </summary>
public void AbortRecording();
/// <summary>
/// Gets the Movie wizard's live overlay as a bitmap
/// </summary>
public System.Drawing.Bitmap CurrentWizardImage;
/// <summary>
/// Gets the current status message from the wizard
```

```
/// </summary>
public string PromptText;
/// <summary>
/// Closes the DynaPhase wizard
/// </summary>
public void Shutdown();
/// <summary>
/// Gets all of the available movie types that can be saved
/// </summary>
/// <returns></returns>
public string[] GetAvailableMovieTypes();
/// <summary>
/// Gets all of the available trigger types
/// </summary>
/// <returns></returns>
public string[] GetAvailableTriggers();
/// <summary>
/// Gets all of the available sample types
/// </summary>
/// <returns></returns>
public string[] GetAvailableSampleTypes();
/// <summary>
/// Gets/Sets the number of frames to acquire
/// </summary>
public int Frames;
/// <summary>
/// Gets/Sets the camera rate
/// </summary>
public int CameraRate;
/// <summary>
/// Gets/Sets the selected trigger type
/// </summary>
public string TriggerType;
/// <summary>
/// Gets/Sets the trigger delay in frames
/// </summary>
public int TriggerDelay;
/// <summary>
/// Gets/Sets the movie folder
/// </summary>
public string MovieFolder;
/// <summary>
/// Gets/Sets the movie type
/// </summary>
public string MovieType;
/// <summary>
/// Gets/sets the movie name
/// </summary>
public string MovieName;
```

```
/// <summary>
/// Gets/Sets the movie sample type
/// </summary>
public string SampleType;
/// <summary>
/// Gets/Sets the movie sample time
/// </summary>
public double SampleTime;
/// <summary>
/// Gets/Sets the movie file rate
/// </summary>
public int MovieFileRate;
```

# *MasksService Class* **9**

The MasksService class provides functionality for loading/saving, retrieving information on, and manipulating masks. The Masks class provides two top-level functions and two inner classes: Mask and Masks.

```
/// <summary>
/// Returns the current Mx masks
/// </summary>
/// <returns>
/// Returns an Mx Masks collection
/// </returns>
public Masks GetMasks();
/// <summary>
/// Get rotation of the mask in the corresponding units
/// </summary>
/// <param name="maskId">
/// Mask Id
/// </param>
/// <param name="units">
/// Angle units string
/// </param>
/// <returns>
/// Mask rotation
/// </returns>
public double GetRotation(string maskId, string units);
```

### **9.1 Mask Class**

The Mask class represents a single mask. It can be one of any of the mask type, e.g. Acquisition, Surface. It can be manipulated by moving, rotating, and resizing. Its properties consist of its type, location, and size. A mask is not created directly from a remote control application but is instead retrieved from its Masks object container.

```
/// <summary>
/// Move center of mask to specified absolute (x,y) position
/// </summary>
/// <param name="x">
/// New mask center x-coordinate
/// </param>
/// <param name="y">
/// New mask center y-coordinate
/// </param>
/// <param name="unit">
```

```
/// Option unit, default pixels
/// </param>
public void MoveAbsolute(double x, double y, Unit unit = Unit.Pixels);
/// <summary>
/// Move center relative to current position by specified (x,y) amount
/// </summary>
/// <param name="x">
/// X-offset to move center
/// </param>
/// <param name="y">
/// Y-offset to move center
/// </param>
/// <param name="unit">
/// Option unit, default pixels
/// </param>
public void MoveRelative(double x, double y, Unit unit = Unit.Pixels);
/// <summary>
/// Resize mask to specified height, width
/// </summary>
/// <param name="height">
/// New mask height
/// </param>
/// <param name="width">
/// New mask width
/// </param>
/// <param name="unit">
/// Option unit, default pixels
/// </param>
public void Resize(double height, double width, Unit unit = Unit.Pixels);
/// <summary>
/// Rotate mask counterclockwise by specified angle
/// </summary>
/// <param name="angle">
/// Amount to rotate mask by
/// </param>
/// <param name="units">
/// Units for angle
/// </param>
public void Rotate(double angle, Unit units);
/// <summary>
/// Return mask center (x,y) coordinate
/// </summary>
public Point2D Center;
/// <summary>
/// Return mask center (x,y) coordinate
/// </summary>
/// <param name="units">
/// Option unit, default pixels
/// </param>
public Point2D GetCenter(Unit units = Unit.Pixels)
/// <summary>
/// Return mask height
/// </summary>
public double Height;
/// <summary>
```

```
/// Return mask height
/// </summary>
/// <param name="units">
/// Option unit, default pixels
/// </param>
public double GetHeight(Unit units = Unit.Pixels)
/// <summary>
/// Return mask width
/// </summary>
public double Width;
/// <summary>
/// Return mask width
/// </summary>
/// <param name="units">
/// Option unit, default pixels
/// </param>
public double GetWidth(Unit units = Unit.Pixels)
 /// <summary>
/// Return mask type
/// </summary>
public string Type;
```

### **9.2 Masks Class**

The Masks class represents the entire group of masks. When created, a Masks object is synchronized to the currently loaded group of masks in Mx and, thus, to the Mx Mask Editor whether it is showing or not. A Masks object is retrieved by calling the GetMasks() method described above. See the example below. Each of the Masks object's mask can be one of a variety of types. A Masks object can be saved/loaded to/from a file. The total number of masks or the number of masks of a given type can be retrieved. All of the masks can be cleared. A particular Mask object can be retrieved that is closest to a given location that is specified. It can also discriminate based on its type. A particular Mask object can be removed from the Masks object, resulting in the mask being removed from the Mask editor. This is accomplished by finding the Mask object of interest and calling the Delete method of the Masks object.

```
/// <summary>
/// Clear all masks of specified type
/// </summary>
/// <param name="maskType">
/// Mask type to clear ("" or null for all types)
/// </param>
public void Clear(string maskType = null);
/// <summary>
/// Remove specified mask from the collection of Mx masks
/// </summary>
/// <param name="mask">
/// Mask object to remove
/// </param>
public void Delete(Mask mask);
/// <summary>
```

```
/// Get mask of specified type closest to specified center coordinates
/// </summary>
/// <param name="x">
/// X-coordinate
/// </param>
/// <param name="y">
/// Y-coordinate
/// </param>
/// <param name="maskType">
/// Mask type ("" or null for any type)
/// </param>
/// <param name="unit">
/// Option unit, default pixels
/// </param>
/// <returns>
/// Mask object
/// </returns>
public Mask GetMaskClosestTo(double x, double y, string maskType = null, Unit unit=
Unit.Pixels);
/// <summary>
/// Return number of masks of specified type
/// </summary>
/// <param name="maskType">
/// Mask type (null or "" for any type)
/// </param>
/// <returns>
/// Number of masks
/// </returns>
public int GetNumMasks(string maskType = null);
/// <summary>
/// Load masks from specified file
/// </summary>
/// <param name="fileName">
/// Full filepath to load masks from
/// </param>
public void Load(string fileName);
/// <summary>
/// Save masks to specified file
/// </summary>
/// <param name="fileName">
/// Full filepath to save masks to
/// </param>
public void Save(string fileName);
The Masks class is an IEnumerable, and can be iterated over to examine and/or
manipulate all of the individual Mask objects. An example follows.
var masks = mxClient.Masks.GetMasks();
foreach (var m in masks)
{
    Console.WriteLine(
        String.Format(
             "Before: Center = ({0:F2}, {1:F2}), Height = {2:F2}, Width = {3:F2}",
```

```
m.Center.x, m.Center.y, m.Height, m.Width));
m.MoveRelative(30.0, -10.0);
m.Resize(m.Height + 30.0, m.Width + 30.0);
m.Rotate(45.0, Unit.Degrees);
Console.WriteLine(
    String.Format(
        "After: Center = ({0:F2}, {1:F2}), Height = {2:F2}, Width = {3:F2}",
        m.Center.x, m.Center.y, m.Height, m.Width));
```

}

# *FiducialsServiceClass* **10**

The FiducialsService class provides functionality for loading/saving, retrieving information on, and manipulating fiducials. The FiducialsService class provides one top-level function, GetFiducials(). It contains two inner classes: Fiducial and Fiducials.

```
/// <summary>
/// Returns the current Mx fiducials
/// </summary>
/// <returns>
/// Returns an Mx Fiducials collection
/// </returns>
public Fiducials GetFiducials();
```

### **10.1 Fiducial Class**

The Fiducial class represents a single fiducial. It can be manipulated by moving, rotating, and resizing. Its properties consist of its center, height, width, working set number, and id. A fiducial is not created directly from a remote control application but is instead retrieved from its Fiducials object container.

```
/// <summary>
/// Move center of fiducial to specified absolute (x,y) position
/// </summary>
/// <param name="x">
/// New fiducial center x-coordinate
/// </param>
/// <param name="y">
/// New fiducial center y-coordinate
/// </param>
/// <param name="unit">
/// Optional unit, default pixels
/// </param>
public void MoveAbsolute(double x, double y, Unit unit = Unit.Pixels);
/// <summary>
/// Move center of fiducial relative to current position by specified (x,y) amount
/// </summary>
/// <param name="x">
/// X-offset to move fiducial center
/// </param>
/// <param name="y">
/// Y-offset to move fiducial center
/// </param>
/// <param name="unit">
/// Optional unit, default pixels
/// </param>
public void MoveRelative(double x, double y, Unit unit = Unit.Pixels);
/// <summary>
/// Resize fiducial to specified height, width
/// </summary>
/// <param name="height">
/// New fiducial height
/// </param>
/// <param name="width">
/// New fiducial width
/// </param>
/// <param name="unit">
/// Optional unit, default pixels
/// </param>
public void Resize(double height, double width, Unit unit = Unit.Pixels);
/// <summary>
/// Rotate fiducial counterclockwise by specified angle
/// </summary>
/// <param name="angle">
/// Amount to rotate fiducial by
/// </param>
/// <param name="units">
/// Units for angle
/// </param>
public void Rotate(double angle, Unit units);
/// <summary>
/// Return fiducial center (x,y) coordinate
/// </summary>
public Point2D Center;
/// <summary>
/// Return fiducial center (x,y) coordinate
/// </summary>
/// <param name="unit">
/// Optional unit, default pixels
/// </param>
public Point2D GetCenter(Unit unit = Unit.Pixels);
/// <summary>
/// Return fiducial height
/// </summary>
public double Height;
/// <summary>
/// Return fiducial height
/// </summary>
/// <param name="unit">
/// Optional unit, default pixels
/// </param>
public double GetHeight(Unit unit = Unit.Pixels);
/// <summary>
/// Return fiducial width
/// </summary>
public double Width;
/// <summary>
/// Return fiducial width
/// </summary>
/// <param name="unit">
/// Optional unit, default pixels
/// </param>
public double GetWidth(Unit unit = Unit.Pixels);
/// <summary>
/// Return fiducial type
/// </summary>
public string Type;
```

### **10.2 Fiducials Class**

The Fiducials class represents the entire group of fiducials. When created, a Fiducials object is synchronized to the currently loaded group of fiducials in Mx and, thus, to the Mx Fiducial Editor whether it is showing or not. A Fiducials object is retrieved by calling the GetFiducials() method described above. See the example below. Each of the Fiducials object's fiducials is part of a single working set. A Fiducials object can be saved to or loaded from a file. The total number of fiducials or the number of fiducials or the number of fiducials in a given working set can be retrieved. All of the fiducials can be cleared. A particular Fiducial object can be retrieved that is closest to a given location that is specified. A particular Fiducial object can be removed from the Fiducials object, resulting in the Fiducial being removed from the Fiducial Editor. This is accomplished by finding the Fiducial object of interest and calling the Delete method of the Fiducials object.

```
/// <summary>
/// Gets the number of working sets
/// </summary>
/// <returns>
/// The number of fiducial working sets
/// </returns>
public int GetNumSets()
/// <summary>
/// Create a new empty fiducial working set
/// </summary>
public void AddSet()
/// <summary>
/// Remove the specified fiducial from the collection of Mx fiducials
/// </summary>
/// <param name="fiducial">
/// Fiducial object to remove
/// </param>
public void Delete(Fiducial fiducial);
/// <summary>
/// Clear all fiducials in a specified set
/// </summary>
/// <param name="fiducialSet">
/// Fiducial set to clear
/// </param>
public void ClearSet(int fiducialSet=0);
/// <summary>
/// Delete the specified working set and all its fiducials
/// </summary>
/// <param name=" fiducialSet ">
/// Fiducial set to delete
/// </param>
public void DeleteSet(int fiducialSet=0);
/// <summary>
/// Get the fiducial in the specified working set closest to the specified center
coordinates
/// </summary>
/// <param name="x">
/// X-coordinate
/// </param>
/// <param name="y">
/// Y-coordinate
/// </param>
/// <param name="workingSet">
/// Working set to find fiducial in
/// </param>
/// <param name="unit">
/// Optional unit, default pixels
/// </param>
/// <returns>
/// Fiducial object
/// </returns>
public Fiducial GetFiducialClosestTo(double x, double y, int workingSet=0, Unit
units = Unit.Pixels);
/// <summary>
/// Return the number of fiducials in a specified working set
/// </summary>
/// <param name="workingSet">
/// Working set (null for all working sets)
/// </param>
/// <returns>
/// Number of fiducials
/// </returns>
public int GetNumFiducials(int workingSet = null);
/// <summary>
/// Load fiducials from the specified file
/// </summary>
/// <param name="fileName">
/// Full filepath to load fiducials from
/// </param>
public void Load(string fileName);
/// <summary>
/// Save fiducials to the specified file
/// </summary>
/// <param name="fileName">
/// Full filepath to save fiducials to
/// </param>
public void Save(string fileName);
The Fiducials class is an IEnumerable and can be iterated over to examine and/or
manipulate all of the individual Fiducial objects. An example follows.
var fiducials = mxClient.Fiducials.GetFiducials();
foreach (var f in fiducials)
{
  Console.WriteLine(
    String.Format(
      "Before: Center = ({0:F2}, {1:F2}), Height = {2:F2}, Width = {3:F2}",
      f.Center.x, f.Center.y,f.Height,f.Width));
  f.MoveRelative(30.0, -10.0);
  f.Resize(f.Height + 30.0, f.Width + 30.0);
  f.Rotate(45.0, Unit.Degrees);
  Console.WriteLine(
    String.Format(
      "After: Center = ({0:F2}, {1:F2}), Height = {2:F2}, Width = {3:F2}",
      f.Center.x, f.Center.y, f.Height, f.Width));
}
Fiducials allFiducials = this.mxClient.Fiducials.GetFiducials();
int numSets = allFiducials.GetNumSets();
Console.WriteLine("Number of sets: " + numSets);
int numAll = allFiducials.GetNumFiducials();
Console.WriteLine("Total number of fiducials (all sets): " + numAll);
int numInZero = allFiducials.GetNumFiducials(0);
Console.WriteLine("Total number of fiducials in set 0: " + numInZero);
int numInOne = allFiducials.GetNumFiducials(1);
Fiducial closestInSet1 = allFiducials.GetFiducialClosestTo(450,450,1);
Console.WriteLine(
 "The closest fiducial in set 1 is located at {0:F2}, {0:F2}",
 closestInSet1.Center.X, closestInSet1.Center.Y);
```

# *MotionService Class* **11**

The MotionService class provides functionality for communicating with the host instrument's motorized axes. It utilizes the AxisType enumeration, presented earlier in this document, to represent stage axes. It provides methods for homing axes, retrieving current positions for axes, absolute moves, availability,status, wait for move completions, and to set the pendant status.

### **11.1 Home Axes Methods**

The MotionService class provides a method to request a set of axes to home. It takes two input parameters. The first parameter is an array of type AxisType. The second parameter is a wait flag. If its value is false, then the usershould retrieve the string return value. From that return value, the user can check the home status, wait for a specified timeout, or wait until complete. The class also provides a method to check if an axis is homed.

```
/// <summary>
/// Homes the given axes
/// </summary>
/// <param name="axes">
/// List of axes to home
/// </param>
/// <param name="wait">
/// True to block until home completes
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
/// </returns>
public string Home(AxisType[] axes, bool wait);
/// <summary>
/// Returns true if the given axis is currently homed; false otherwise
/// </summary>
/// <param name="axis">
/// Axis to get home status for
/// </param>
/// <returns>
/// True if axis exists
/// </returns>
public bool IsHomed(AxisType axis);
```

### **11.2 Move Axes Methods**

The MotionService class provides methods to request a set of axes to move. They take three or more input parameters. The first parameter(s) corresponds to the position(s) of the requested axis or axes. The following parameter is a Unit type. The last parameter is a wait flag. If its value is false, then the usershould retrieve the string return value. From that return value, the user can check the move status, wait for a specified timeout, or wait until complete.

```
/// <summary>
/// Absolute X-axis stage move operation.
/// </summary>
/// <param name="xPosition">
/// The absolute X-axis position to move the stage to
/// </param>
/// <param name="unit">
/// The unit used for the stage position parameter
/// </param>
/// <param name="wait">
/// True to block until all moves have finished; false to perform move asynchronousl
y
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
/// </returns>
public string MoveX(double xPosition, Unit unit, bool wait);
public string MoveX(double xPosition, string unit, bool wait);
/// <summary>
/// Absolute Y-axis stage move operation
/// </summary>
/// <param name="yPosition">
/// The absolute Y-axis position to move the stage to
/// </param>
/// <param name="unit">
/// The unit used for the stage position parameter
/// </param>
/// <param name="wait">
/// True to block until all moves have finished; false to perform move asynchronousl
y
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
/// </returns>
public string MoveY(double yPosition, Unit unit, bool wait);
public string MoveY(double yPosition, string unit, bool wait);
/// <summary>
/// Absolute Z-axis stage move operation
/// </summary>
/// <param name="zPosition">
/// The absolute Z-axis position to move the stage to
/// </param>
/// <param name="unit">
/// The unit used for the stage position parameter
/// </param>
/// <param name="wait">
/// True to block until all moves have finished; false to perform move asynchronousl
y
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
/// </returns>
public string MoveZ(double zPosition, Unit unit, bool wait);
public string MoveZ(double zPosition, string unit, bool wait);
/// <summary>
/// Absolute XY-axes stage move operation
/// </summary>
/// <param name="xPosition">
/// The absolute x-axis position to move the stage to
/// </param>
/// <param name="yPosition">
/// The absolute y-axis position to move the stage to
/// </param>
/// <param name="unit">
/// The unit used for the stage position parameters
/// </param>
/// <param name="wait">
/// True to block until all moves have finished; false to perform move asynchronousl
y
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
/// </returns>
public string MoveXY(double xPosition, double yPosition, Unit unit, bool wait);
public string MoveXY(double xPosition, double yPosition, string unit, bool wait);
/// <summary>
/// Absolute XYZ-axes stage move operation
/// </summary>
/// <param name="xPosition">
/// The absolute x-axis position to move the stage to
/// </param>
/// <param name="yPosition">
/// The absolute y-axis position to move the stage to
/// </param>
/// <param name="zPosition">
/// The absolute z-axis position to move the stage to
/// </param>
/// <param name="unit">
/// The unit used for the stage position parameters
/// </param>
/// <param name="wait">
/// True to block until all moves have finished; false to perform move asynchronousl
y
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
```

```
/// </returns>
public string MoveXYZ(double xPosition, double yPosition, double zPosition,
                      Unit unit, bool wait);
public string MoveXYZ(double xPosition, double yPosition, double zPosition,
                      string unit, bool wait);
/// <summary>
/// Absolute Pitch-axis stage move operation
/// </summary>
/// <param name="pPosition">
/// The absolute Pitch-axis position to move the stage to
/// </param>
/// <param name="unit">
/// The unit used for the stage position parameter
/// </param>
/// <param name="wait">
/// True to block until all moves have finished; false to perform move asynchronousl
y
/// </param>
/// <param name="isParcentric">
/// True to perform parcentric stage move, false otherwise
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
/// </returns>
public
 string MoveP(double pPosition, Unit unit, bool wait, bool isParcentric=false);
public string MoveP(double pPosition, string unit, bool wait,
                       bool isParcentric=false);
/// <summary>
/// Absolute Roll-axis stage move operation
/// </summary>
/// <param name="rPosition">
/// The absolute Roll-axis position to move the stage to
/// </param>
/// <param name="unit">
/// The unit used for the stage position parameter
/// </param>
/// <param name="wait">
/// True to block until all moves have finished; false to perform move asynchronousl
y
/// </param>
/// <param name="isParcentric">
/// True to perform parcentric stage move, false otherwise
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
/// </returns>
public
 string MoveR(double rPosition, Unit unit, bool wait, bool isParcentric=false);
public string MoveR(double rPosition, string unit, bool wait,
                       bool isParcentric=false);
/// <summary>
/// Absolute RP-axes stage move operation
/// </summary>
/// <param name="rPosition">
/// The absolute Roll-axis position to move the stage to
/// </param>
/// <param name="pPosition">
/// The absolute Pitch-axis position to move the stage to
/// </param>
/// <param name="unit">
/// The unit used for the stage position parameters
/// </param>
/// <param name="wait">
/// True to block until all moves have finished; false to perform move asynchronousl
y
/// </param>
/// <param name="isParcentric">
/// True to perform parcentric stage move, false otherwise
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
/// </returns>
public string MoveRP(double rPosition, double pPosition, Unit unit,
                     bool wait, bool isParcentric=false);
public string MoveRP(double rPosition, double pPosition, string unit,
                     bool wait, bool isParcentric=false);
/// <summary>
/// Absolute Theta-axis stage move operation
/// </summary>
/// <param name="tPosition">
/// The absolute Theta-axis position to move the stage to
/// </param>
/// <param name="unit">
/// The unit used for the stage position parameter
/// </param>
/// <param name="wait">
/// True to block until all moves have finished; false to perform move asynchronousl
y
/// </param>
/// <returns>
/// Task ID used to check if move is complete or to wait for the move to complete
/// </returns>
public string MoveT(double tPosition, Unit unit, bool wait);
public string MoveT(double tPosition, string unit, bool wait);
```

### **11.3 Retrieve Current Position Methods**

The MotionService class provides methods to get the current positions of a specific axis. Their input parameter is the desired Unit. The return value is the position in the requested Unit.

```
/// <summary>
/// Gets the location of the X axis in the specified unit
/// </summary>
/// <param name="unit">
/// The Unit to return the position in
/// </param>
/// <returns>
/// The position of the X axis in the specified unit
/// </returns>
public double GetXPos(Unit unit);
public double GetXPos(string unit);
/// <summary>
/// Gets the location of the Y axis in the specified unit
/// </summary>
/// <param name="unit">
/// The Unit to return the position in
/// </param>
/// <returns>
/// The position of the Y axis in the specified unit
/// </returns>
public double GetYPos(Unit unit);
public double GetYPos(string unit);
/// <summary>
/// Gets the location of the Z axis in the specified unit
/// </summary>
/// <param name="unit">
/// The Unit to return the position in
/// </param>
/// <returns>
/// The position of the Z axis in the specified unit
/// </returns>
public double GetZPos(Unit unit);
public double GetZPos(string unit);
/// <summary>
/// Gets the location of the Pitch (rotation about X) axis in the specified unit
/// </summary>
/// <param name="unit">
/// The Unit to return the position in
/// </param>
/// <returns>
/// The position of the P axis in the specified unit
/// </returns>
public double GetPPos(Unit unit);
public double GetPPos(string unit);
/// <summary>
/// Gets the location of the Roll (rotation about Y) axis in the specified unit
/// </summary>
/// <param name="unit">
/// The Unit to return the position in
/// </param>
/// <returns>
/// The position of the R axis in the specified unit
/// </returns>
public double GetRPos(Unit unit);
public double GetRPos(string unit);
/// <summary>
/// Gets the location of the Theta (rotation about Z) axis in the specified unit
/// </summary>
/// <param name="unit">
/// The Unit to return the position in
/// </param>
/// <returns>
/// The position of the T axis in the specified unit
/// </returns>
public double GetTPos(Unit unit);
public double GetTPos(string unit);
```

### **11.4 Wait On Axes Methods**

The MotionService class provides methods for waiting on motion to complete. The first is a method to wait for a set of axes to stop moving. It takes two input parameters. The first parameter is an array of type AxisType. The second parameter is a timeout value specified in milliseconds. If the specified axes finish moving before the timeout has elapsed, then the method completes and returns. However, if the timeout elapses before one or more specified axes has completed its move then a ZygoError exception is thrown. The second method is to wait for a specific motion task to complete. It accepts a Task ID string parameter, returned from the corresponding move axis method, and a timeout in milliseconds.

```
/// <summary>
/// Waits until the specified axes have finished moving
/// </summary>
/// <param name="axes">
/// List of axes to wait for
/// </param>
/// <param name="timeout">
/// Maximum time to wait in milliseconds; negative for infinite
/// </param>
public void Wait(AxisType[] axes, double timeout);
/// <summary>
/// Waits until the specified asynchronous stage task has completed
/// </summary>
/// <param name="taskId">
/// Stage task ID
/// </param>
/// <param name="timeout">
/// Maximum time to wait in milliseconds; negative for infinite
/// </param>
public void WaitForStageTaskComplete(string taskId, double timeout);
```

### **11.5 Axis Availability Methods**

The MotionService class provides a method for determining if an axis is available on the host instrument. It takes one parameter that is of type AxisType. It returns true if the axis is available on the host instrument. It will return false if it is not.

```
/// <summary>
/// Returns true if the given axis is available; false otherwise
/// </summary>
/// <param name="axis">
/// Axis to get availability status for
/// </param>
/// <returns>
/// True if axis exists
/// </returns>
public bool IsActive(AxisType axis);
```

### **11.6 Pendant Status Method**

The MotionService class provides a method for enabling or disabling the pendant on the host instrument. It takes one parameter that is of type bool.

```
/// <summary>
/// Sets the pendant to enabled or disabled
/// </summary>
/// <param name="enabled">
/// True to enable pendant; false otherwise
/// </param>
public void SetPendantEnabled(bool enabled);
```

### **11.7 Z-Stop Status Method**

The MotionService class provides a method for checking the status of the z-stop on the host instrument. It returns true if the z-stop is set, false otherwise.

```
/// <summary>
/// Returns true if the Z-Stop is set; false otherwise
/// </summary>
/// <returns>True if the Z-Stop is set
/// </returns>
public bool IsZStopSet();
```

# *PatternService Class* **12**

The PatternService class provides functionality for interfacing with Mx patterns. It contains only top-level functions. It can save and load a pattern from a given filename. It can start a prealignment on the current pattern, start an alignment on the current pattern, and run the current pattern. Its descriptions are below.

### **12.1 Save/Load Pattern Methods**

Using the PatternService class, a pattern can be loaded orsaved.

```
/// <summary>
/// Loads the pattern file specified
/// </summary>
/// <param name="fileName">
/// Filename to load
/// </param>
public void Load(string fileName);
/// <summary>
/// Saves the pattern file specified
/// </summary>
/// <param name="fileName">
/// Filename to save to
/// </param>
public void Save(string fileName);
```

### **12.2 Run Pattern Methods**

Methods are provided to run the current pattern, pre-align the current pattern, and align the current pattern.

```
/// <summary>
/// Starts the pattern alignment on the currently loaded pattern
/// </summary>
public void Align();
 /// <summary>
/// Starts the pattern pre-alignment on the currently loaded pattern
/// </summary>
public void PreAlign();
/// <summary>
/// Runs the pattern currently loaded
/// </summary>
public void Run();
```


## RecipeService Class 13

The RecipeService class provides functionality for interfacing with Mx recipes. It contains only top-level functions. It can save and load a recipe from a given filename, and run the current recipe. Its descriptions follow.

### **13.1 Save/Load Recipe Methods**

Methods are provided to load and save recipes.

```
/// <summary>
/// Loads the recipe file specified
/// </summary>
/// <param name="fileName">
/// Filename to load
/// </param>
public void Load(string fileName);
/// <summary>
/// Saves the recipe file specified
/// </summary>
/// <param name="fileName">
/// Filename to save to
/// </param>
public void Save(string fileName);
```

### **13.2 Run Recipe Method**

There is a method to run the current recipe.

```
/// <summary>
/// Runs the recipe currently loaded
/// </summary>
public void Run();
```

# *SystemCommandsService* **14** *Class*

The SystemCommandsService class provides functionality for getting information on the Mx host system. It also provides methods for getting and setting of directories for different types of Mx files.

### **14.1 Host Information Methods**

The SystemCommandsService class provides methods for retrieving computer name, OS name, and RAM.

```
/// <summary>
/// Return computer name of host
/// </summary>
/// <returns>
/// Host computer name
/// </returns>
public string GetComputerName();
/// <summary>
/// Return OS name of host
/// </summary>
/// <returns>
/// OS name
/// </returns>
public string GetOSName();
/// <summary>
/// Return amount of physical memory of host in bytes
/// </summary>
/// <returns>
/// Amount memory in bytes
/// </returns>
public long GetRamSize();
```

### **14.2 Directory Information Methods**

The SystemCommandsService class provides methods for getting and setting open/save directories for different file types, the Mx binary directory, and the current working directory. The fileType input parameter is a FileTypes enum type.

```
/// <summary>
/// Return directory path containing Mx binaries
/// </summary>
/// <returns>
/// Mx binaries directory path
/// </returns>
public string GetBinDir();
/// <summary>
/// Return current working directory of Mx host
/// </summary>
/// <returns>
/// Current working directory
/// </returns>
public string GetWorkingDir();
 /// <summary>
/// Return directory path for given file type that Mx uses for opening a file
/// </summary>
/// <param name="fileType">
/// File type to associate with open directory
/// </param>
/// <returns>
/// Open directory path
/// </returns>
public string GetOpenDir(FileTypes fileType);
/// <summary>
/// Set open directory for given file type that Mx uses for opening a file
/// </summary>
/// <param name="fileType">
/// File type to associate with open directory
/// </param>
/// <param name="dirPath">
/// New directory path for opening file
/// </param>
public void SetOpenDir(FileTypes fileType, string dirPath);
/// <summary>
/// Return directory path for given file type that Mx uses for saving a file
/// </summary>
/// <param name="fileType">
/// File type to associate with save directory
/// </param>
/// <returns>
/// Open directory path
/// </returns>
```

```
public string GetSaveDir(FileTypes fileType);
/// <summary>
/// Set save directory for given file type that Mx uses for saving a file
/// </summary>
/// <param name="fileType">
/// File type to associate with save directory
/// </param>
/// <param name="dirPath">
/// New directory path for saving file
/// </param>
public void SetSaveDir(FileTypes fileType, string dirPath);
```

# *UserInterfaceService Class* **15**

The UserInterfaceService class provides functionality for communicating with the Mx GUI. It allows the remote control application to display a modal dialog forshowing text,for retrieving input, and other uses. It allows the application to get access to tabs, containers, dock panels, controls, etc. Some controls allow saving data and/or images to a file. Some controls have child controls. Some containers and dock panels allow the window to be minimized or restored.

### **15.1 Mx GUI Components**

The image above outlines the (1) Tab, (2) Navigator, and (3) DockPanel UI components. Every Mx app has a set of Tabs, referenced by their name as a string, e.g., "Measurement", "Analysis". In this example, the active Tab is "Analysis". Each Tab contains a single Navigator and zero or more DockPanels.

The Navigator belonging to a particular Tab provides a simple way of identifying other Mx GUI components. Groups, the next level below Tabs in the Mx UI hierarchy, are displayed in the Navigator as the heading with the light-grey background. In this example, "Surface" and "Results" are the Groups found in the Analysis tab.

Within a Group, another level down the hierarchy, are Containers and ContainerWindows. "Surface", "Slopes", and "Zernike" are examples of Containers in the Surface group, and "Surface Processing" is a ContainerWindow in the same group. The sole Container in the Results group is "Process Statistics". The difference between a Container and a ContainerWindow is that a Container is shown in the main area of Mx, while a ContainerWindow is displayed as its own window.

It is important to understand that Groups, Containers, and ContainerWindows do not *belong to* the Navigator 鈥?the Navigator is simply a list of the Tab's Groups, and a collection of links to each of the Containers and ContainerWindows within those Groups.

A Control is a UI component which is found within a Container, ContainerWindow, or another Control. In the context of the Mx user interface, a Control is one of several types of items which contain data that can be acted on in specific ways. These items include: plots, plot details, plot histograms, process statistics, control charts, slice charts, and slice statistics.

The defining characteristic of a Control is that the Control's data can be saved/exported. Generally, the SaveData() and SaveImage() API methods are equivalent to functionality available in the Control's context menu in the Mx user interface, e.g., Save Processed Data, Export Data, Save Bitmap. Some Controls may be used as parameters for other functions. For example, plot Controls are used as parameters in the Data Matrix methods in the [MxService](#page-40-0) [Class](#page-40-0).

Mx UI Controls should not be confused with the controls (radio buttons, check boxes, combo boxes, etc.) used to change Mx settings. The Measurement Setup DockPanel pictured above contains a number of these settings controls. An Mx settings control is an item, similar to a result or attribute, which can be added to a control grid. See the section on Results, [Attributes,](#page-44-0) and Controls in the MxService class for more details.

### **15.2 Modal Dialogs**

There are several ways to show a modal dialog for displaying information or retrieving a single input. A dialog has a mode as described in the DialogMode enum section above. A dialog can be displayed that waits for the user to press a button or it can be displayed for a specified length of time before closing. Note that these dialogs display on the remote Mx application and all interaction with them must be done in Mx on the remote computer. Both Mx and the remote control application will be blocked until the dialog is closed.

```
/// <summary>
/// Show dialog with specified text and alert mode.
/// </summary>
/// <param name="text">
/// Text to display
/// </param>
/// <param name="mode">
/// Alert mode for the dialog
/// </param>
/// <returns>
/// true for Yes/Ok, false for No/Cancel
/// </returns>
public bool ShowDialog(string text, DialogMode mode);
/// <summary>
/// Display the text with the given Dialog mode.
/// </summary>
/// <param name="text">
/// Text to display
/// </param>
/// <param name="defaultValue">
/// Default text value for textbox, can be null or empty string
/// </param>
/// <param name="mode">
/// Mode to display
/// </param>
/// <param name="maxLength">
/// Max length of value, 0 for unlimited
/// </param>
/// <returns>
/// String for Yes/Ok, null for No/Cancel
/// </returns>
public string ShowInputDialog(string text, string defaultValue, Dialog-
Mode mode, int maxLength);
/// <summary>
/// Display the text with the given Dialog mode. Dialog will close automatically
/// after being visible for the number of seconds. No user input will be accepted
/// and none will be returned.
/// </summary>
/// <remarks>
/// Note that the Dialog mode is only used for determing if this is a standard,
/// warning, or error dialog.
/// MessageOk/ConfirmYesNo will display as a standard dialog
/// ErrorOk/ErrorOkCancel will diplay as an error dialog
/// WarningOk/WarningYesNo will diplay as a warning dialog
/// </remarks>
/// <param name="text">
/// Text to display
/// </param>
/// <param name="mode">
/// Mode to display
/// </param>
/// <param name="seconds">
/// Number of seconds for display to stay open
/// </param>
public void ShowTimedDialog(string text, DialogMode mode, int seconds);
```

### **15.3 Toolbar Click Methods**

An Mx toolbar can be clicked with a UserInterfaceService top-level function via its path as a string array. This path can be in one of two formats. One format is a pair of category and button name. The other format is a path, potentially multiple depths, going from the toolbar name to the button name.

```
/// <summary>
/// Fire a click on a tool bar button. Path is case insensitive. There may be
/// more than one way to click a button, as in the Exit examples given below
///
/// Path can take two formats:
/// 1. category -> button name
/// Note that the category can be found in the
/// "Customize Toolbar" window, Commands tab.
///
For instance, to click "Exit" within the File category, the path would be:
/// buttonPath[0] = "file"
/// buttonPath[1] = "exit"
/// 2. toolbar name -> button name
/// Note that there may be multiple depths to the button.
/// For instance, to click "Exit" from the File menu, the path would be:
/// buttonPath[0] = "main menu"
/// buttonPath[1] = "file"
/// buttonPath[2] = "exit"
///
/// In the case of a name collision the first button found
/// that matches the path is clicked
/// </summary>
/// <param name="buttonPath">
/// Case-insensitive path to the toolbar button
/// </param>
public void ClickToolbarButton(string[] buttonPath);
```

### **15.4 Image Grid Method**

The UserInterfaceService class provides a method forsetting the current Image grid image in Mx.

```
/// <summary>
/// Set the image grid with the image at the path
/// </summary>
/// <param name="control">
/// The image grid Control
/// </param>
/// <param name="imagePath">
/// The full path and name of the image file
/// </param>
public void SetImageGrid(Control control, string imagePath);
```

### **15.5 Tab Class Method**

The Tab class encapsulates the behavior and state of an Mx tab, e.g. Measurement, Analysis.

Two UserInterfaceService top-level functions exist for getting Tab objects. One function gets one Tab object with a specified name, while the other gets a list of all of them.

```
/// <summary>
/// Get the requested Mx tab
/// </summary>
/// <param name="name">
/// Tab name
/// </param>
/// <returns>
/// Tab object
/// </returns>
public Tab GetTab(string name);
/// <summary>
/// Get available Mx tabs
/// </summary>
/// <returns>
/// A list of Tab objects
/// </returns>
public List<Tab> GetTabs();
```

A Tab object has a Navigator object, a list of Group objects, and a list of DockPanel objects. From a Tab object, the remote control application can get a specific Group or DockPanel or get a list of all of them. It can also display itself as the current tab with the Show method.

```
/// <summary>
/// Get the requested dock panel by name
/// </summary>
/// <param name="name">
/// Dock panel name
/// </param>
/// <returns>
/// Dock panel object
/// </returns>
public DockPanel GetDockPanel(string name);
/// <summary>
/// Get the requested group by name
/// </summary>
/// <param name="name">
/// Group name
/// </param>
/// <returns>
/// Group object
/// </returns>
public Group GetGroup(string name);
/// <summary>
/// Show this tab
```

```
/// </summary>
public void Show();
/// <summary>
/// Tab name
/// </summary>
public string Name;
/// <summary>
/// The navigator associated with this tab
/// </summary>
public Navigator Navigator;
/// <summary>
/// List of dock panels in this tab
/// </summary>
public List<DockPanel> DockPanels;
/// <summary>
/// List of groups in this tab
/// </summary>
public List<Group> Groups;
```

### **15.6 Navigator Class**

The Navigator class encapsulates the behavior and state of an Mx navigator. A Navigator object is obtained from its parent Tab. It can pin and unpin itself to/from its current location.

```
/// <summary>
/// Pin/Unpin navigator
/// </summary>
/// <param name="doPin">
/// True to pin; False to unpin
/// </param>
public void Pin(bool doPin);
```

### **15.7 DockPanel Class**

The DockPanel class encapsulates the behavior and state of an Mx dock panel. A DockPanel object is obtained from its parent Tab. It can pin and unpin itself to/from its current location.

```
/// <summary>
/// Pin/Unpin dock panel
/// </summary>
/// <param name="doPin">
/// True to pin; False to unpin
/// </param>
public void Pin(bool doPin);
/// <summary>
/// The unique name for this DockPanel
/// </summary>
public string Name;
```

### **15.8 Group Class**

The Group class encapsulates the behavior and state of an Mx navigator group. A Group object is obtained from its parent Tab. A Group has a list of child Container or ContainerWindow objects. A Group object can be used to find one specific child by name or to return all in a list.

```
/// <summary>
/// Get the requested container in this navigator group
/// </summary>
/// <param name="containerName">
/// Name of the container
/// </param>
/// <returns>
/// The requested Container or ContainerWindow object
/// </returns>
public Container GetContainer(string containerName);
/// <summary>
/// The unique name for this Group
/// </summary>
public string Name;
/// <summary>
/// List of containers contained within this group
/// </summary>
public List<Container> Containers;
```

### **15.9 Container Class**

The Container class encapsulates the behavior and state of an Mx container. A Container object is obtained from its parent Group. It can show itself and return a list of all of its child Control objects.

```
/// <summary>
/// Show this container
/// </summary>
public void Show();
/// <summary>
/// The name of this container
/// </summary>
public string Name;
/// <summary>
/// List of controls contained within this container
/// </summary>
public List<Control> Controls;
```

### **15.10 ContainerWindow Class**

The ContainerWindow class encapsulates the behavior and state of an Mx container window. It behaves very similar to both a Container object and a Window object. A ContainerWindow object is obtained from its parent Group. It can show itself, close itself, minimize (ToBack), and normalize (ToFront). It has a list of any of its accessible child Control objects.

```
/// <summary>
/// Show this container window
/// </summary>
public void Show();
/// <summary>
/// Close this container window
/// </summary>
public void Close();
/// <summary>
/// Bring this window to front
/// </summary>
public void ToFront();
/// <summary>
/// Send this window to back
/// </summary>
public void ToBack();
/// <summary>
/// The name of this container window
/// </summary>
public string Name;
/// <summary>
/// true if window currently open; false otherwise
/// </summary>
public bool Open;
/// <summary>
/// List of controls contained within this container window
/// </summary>
public List<Control> Controls;
```

### **15.11 Window Class**

The Window class encapsulates the behavior and state of an Mx window. It behaves very similar to a ContainerWindow object. A Window object is not retrieved via any other Window, Container, ContainerWindow, or Control object. There are UserInterfaceService top-level functions for opening the desired window via its unique name, e.g. Mask. The function will return the Window object. See below.

```
/// <summary>
/// Display the mask editor
/// </summary>
/// <returns>
/// Window object
/// </returns>
public Window ShowMaskEditor();
/// <summary>
/// Display the fiducial editor
/// </summary>
/// <returns>
/// Window object
/// </returns>
public Window ShowFiducialEditor();
```

A Window can be closed, save data to file, save image to file, minimize (ToBack), and restore (ToFront). It has a list of any of its accessible children Control objects.

```
/// <summary>
/// Close this Window
/// </summary>
public void Close();
/// <summary>
/// Save data to file. File extension used to determine file type
/// </summary>
/// <param name="filePath">
/// Target file path to save data to
/// </param>
public void SaveData(string filePath);
/// <summary>
/// Save image to file. File extension used to determine file type
/// </summary>
/// <param name="filePath">
/// Target file path to save data to
/// </param>
public void SaveImage(string filePath);
/// <summary>
/// Send this window to back
/// </summary>
public void ToBack();
/// <summary>
```

```
/// Bring this window to front
/// </summary>
public void ToFront();
/// <summary>
/// The name of this window
/// </summary>
public string Name;
/// <summary>
/// true if window currently open; false otherwise
/// </summary>
public bool Open;
/// <summary>
/// List of controls contained within this window
/// </summary>
public List<Control> Controls;
/// <summary>
/// Set the chart limits
/// </summary>
/// <param name="controlId">
/// Control id of an IExtendedChartControl
/// </param>
/// <param name="axis">
/// The axis to set the limits
/// </param>
/// <param name="low">
/// The axis low limit value
/// </param>
/// <param name="high">
/// The axis high limit value
/// </param>
/// <param name="unit">
/// The axis high limit value
/// </param>
public void SetChartLimits(string controlId, string axis, double low, double high,
string unit);
public void SetChartLimits(string controlId, string axis, double low, double high,
string unit);
/// <summary>
/// Clears the chart limits
/// </summary>
/// <param name="controlId">
/// Control id of an IExtendedChartControl
/// </param>
/// <param name="axis">
/// The chart axis to clear limits for
/// </param>
/// <param name="limit">
/// The axis high or low limits
/// </param>
public void ClearChartLimits(string controlId, string axis, string limit);
```

### **15.12 Control Class**

The Control class encapsulates the behavior and state of an Mx UI control. Control objects that are accessible from any parent Control, Container, or ContainerWindow objects are also accessible via a UserInterfaceService top-level function via its path as a string array:

```
/// <summary>
/// Get control located at path
/// </summary>
/// <param name="path">
/// Path to control. Minimum would be a four-elements array of
/// {"tab", "group", "container", "control").
/// However, a control can contain other controls, leading to longer array
/// </param>
/// <remarks>
/// An exception is raised in situations where multiple controls have the same path
/// </remarks>
/// <returns>
/// A Control object
/// </returns>
public Control GetControl(string[] path);
```

The path to a Control can be obtained via the appropriate Identify option in the control's context menu.

Note that controls must have unique paths in order to be retrieved. For certain controls, e.g., plots, process statistics, and grids, the control name can be changed via the Rename item in the control's context menu. Not all controls have unique names by default; it is good practice to always rename a control before it is used. Control names are saved with Mx settings.

Be aware that, when loading settings, control names are not applied until the control is visible.

A Control object can save data to file, and save image to file, and overlay plot control toolbar buttons can be clicked. It has a list of any of its accessible child Control objects.

```
/// <summary>
/// Save data to file. File extension used to determine file type
/// </summary>
/// <param name="filePath">
/// Target file path to save data to
/// </param>
/// <param name="saveDataParameters">
/// Optional parameters required for special cases of save data, e.g., Process Stats
/// </param>
public
 void SaveData(string filePath, ISaveDataParameters saveDataParameters = null);
/// <summary>
/// Save image to file. File extension used to determine file type
/// </summary>
/// <param name="filePath">
/// Target file path to save image to
/// </param>
public void SaveImage(string filePath);
/// <summary>
/// The name of this control
/// </summary>
public string Name;
/// <summary>
/// List of controls contained within this control
/// </summary>
public List<Control> Controls;
```

### **15.13 Saving Control Data**

SaveData() may require additional options, supplied as the saveDataParameters parameter, based on the type of control/data being saved. There are three ISaveDataParameters classes: ProcessStatsParameters forsaving process statistics, CodeVParameters for exporting Code V Data files, and SdfParameters for exporting SDF files.

Saving Process Stats data requires saveDataParameters be set to an instance of type ProcessStatsParameters. The ProcessStatsParameters class contains two properties, SimpleMode and StandardFormat.

Setting SimpleMode to true corresponds to the functionality of the highlighted buttons below:

The StandardFormat property corresponds to the Standard Format button of the AutoLog toolbar. By default, this button is not shown and is off. As such, typical behavior would be to set this property to false.

Exporting overlay data requires saveDataParameters to be either an object of the CodeVParameters or the SdfParameters type, depending on the type of file being exported (.int and .sdf, respectively).

The CodeVParameters class contains three properties:

```
/// <summary>
/// Code V Title field
/// </summary>
public string CodeVTitle;
/// <summary>
/// Code V Type field
/// </summary>
public string CodeVType;
/// <summary>
/// Code V Comment field
/// </summary>
public string CodeVComment;
```

These properties correspond to the fields in the Export Data dialog as shown below. The CodeVType string parameter must be one of "Wavefront", "Surface", or "Filter".

The SdfParameters class contains five properties:

```
/// <summary>
/// Sdf Manufacturer field
/// </summary>
public string SdfManufacturer;
/// <summary>
/// Sdf Create Date field
/// </summary>
public DateTime SdfCreateDate;
/// <summary>
/// Sdf Modification Date field
/// </summary>
public DateTime SdfModificationDate;
/// <summary>
/// Sdf Wavelength field
/// </summary>
public double SdfWavelength;
/// <summary>
/// Sdf Data Type field
/// </summary>
public string SdfDataType;
```

These properties correspond to the fields in the Export Data dialog as shown below. The SdfDataType string parameter must be one of "Integer" or "Double".

### **15.14 Print Methods**

The UserInterfaceService class provides a method for printing the current window or workspace.

```
/// <summary>
/// Print the Main Window
/// </summary>
/// <param name="typeOfPrint">
/// Int: 0 for Print, 1 for PrintWindow. Note: This is identical to the "Print" and
/// "Print Workspace" options under the "File" tab in Mx
/// </param>
/// <param name="path">
/// The absolute path, including filename for the image. ex. "C:\tmp\example.png".
/// Filetype of: .jpeg, .png, .bmp, .emf, .exif, .gif, .tiff
/// </param>
public void PrintMainWindow(int typeOfPrint, string path);
```

### **15.15 Plot Methods**

```
/// <summary>
/// Set the plot palette scaling
/// </summary>
/// <param name="controlId">
/// The id of the image grid control
/// </param>
/// <param name="scaleMode">
/// The string for the scaling mode
/// </param>
/// <param name="peak">
/// The peak value if in Fixed mode
/// </param>
/// <param name="valley">
/// The valley value if in Fixed mode
/// </param>
/// <param name="unit">
/// The Units of the peak and valley numbers
/// </param>
public void SetPlotPaletteScale(string controlId, string scaleMode, double peak,
double valley, string unit);
public void SetPlotPaletteScale(string controlId, string scaleMode, double peak,
double valley, string unit);
/// <summary>
/// Set the palette for a plot
/// </summary>
/// <param name="controlId">
/// The id of the image grid control
/// </param>
/// <param name="paletteName">
/// The palette name string
/// </param>
public void SetPlotPalette(string controlId, string paletteName);
```

### **15.16 Sequence Method**

```
/// <summary>
/// Set sequence step to on or off
/// </summary>
/// <param name="sequenceId">
/// The id of the sequence step
/// </param>
/// <param name="sequenceStepDesc">
/// The description of the sequence step
/// </param>
/// <param name="onOff">
/// On to enable the sequence step; Off to disable
/// </param>
public void SetSequenceStepState(string sequenceId, string sequenceStepDesc, bool
onOff);
```

# *Supplemental Info* **16**

This section covers Remote Access Connection State Details, directory types, and includes or links to code examples.

Remote Access [Connection](#page-118-1) State Details Mx [Directory](#page-122-0) Types [GettingStarted.cs](#page-15-0) [MxBasic.cs](#page-123-1) [MxIntermediate.cs](#page-125-0)

### **16.1 Remote Access Connection State Details**

#### **Overview**

Mx remote control sessions, provided by the Mx Remote Access Client DLL (*Zygo.MetroProXP.RemoteAccessClient.dll*), are stateless by design. This has several implications:

- 路Mx has no knowledge of the source of an incoming command;
- 路 Once a client connects, Mx assumes the client is alive and active until either the client explicitly terminates the connection or Mx shuts down;
- 路Mx assumes that only one Remote Access client is ever active at one time;
- 路 If Mx terminates a client's connection (either by shutting down or when another client connects with ForceIfActive=true), the disconnected client is not notified;
- 路A client is responsible for maintaining its own state by querying Mx appropriately;
- 路Mx expects all commands to be executed sequentially.

Communication between a client and Mx follows a serial request-response model:

- 1. Client sends a command request to Mx and waits for a response.
  - a. This is a *blocking* operation, meaning that execution of subsequent client steps must wait until a response is returned.
- 2. Mx receives and processes the request.
- 3. Mx generates and returns a response.
  - a. This can be the result/return value of an operation, a status flag, or an explicit error.
- 4. Client receives and processes the response.
- 5. Client execution continues.

Mx will only respond to direct client requests; it will neversend unsolicited messages to the client.

#### **Client Connections**

All client connections must be established with MxClient.Connect() and explicitly terminated with MxClient.Terminate(). Below is a code snippet illustrating this. Attempting to communicate with Mx prior to establishing a connection or after terminating a connection will result in an error.

```
MxClient mxClient = null;
try
{
    mxClient = new MxClient("127.0.0.1");
    mxClient.Connect(false);
    if (!mxClient.Connected)
    {
        throw new Exception("Connection to Mx failed.");
    }
    // Connection successful; perform client operations here...
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
}
finally
{
    if (mxClient != null)
    {
        mxClient.Terminate();
    }
    mxClient = null;
}
```

#### **ForceIfActive**

Attempting to connect a remote access client while another client is already active is not allowed, and Mx will generate an error. However, if a client terminates ungracefully (that is, it exits without issuing the Terminate() command), Mx is not notified that the client is no longer alive. Therefore, attempting to reconnect the client to Mx will result in an errorsince Mx thinks another client is active. The solution to this is to force Mx to accept the new client connection by specifying forceIfActive=true while connecting:

```
mxClient.Connect(true); // Force the connection
```

CAUTION: Forcing a connection will invalidate any previous remote access client connections regardless of their actual state. However, if a previous client was connected and is still alive when the new client forces its connection, *Mx will accept commands from both clients*. It is the responsibility of the clients to properly manage theirstate. Request responses will always get back to the correct client since the communication/transport layer does keep track of the source and destination details; this is handled by the operating system and is hidden from Mx.

#### **State Management**

Typically, remote control of Mx is straightforward when broadly following this sequence of steps:

- 1. Start Mx
- 2. Connect Remote Access client
- 3. Perform remote operations
- 4. Terminate Remote Access client connection
- 5. Exit Mx

There are two scenarios, however, which impact state management that require extra attention:

- Having multiple active clients, and
- If Mx restarts.

#### **Multiple Active Clients**

This situation occurs by following this sequence of events:

- 1. Client A connects to Mx;
- 2. Client B forces a connection to Mx (with forceIfActive=true);
- 3. Client A performs remote operations.

No error is returned to or generated by Client A in the third step because Client A did not explicitly terminate its own connection to Mx; Client A still thinks its connection is valid.

When Mx services requests from a client, it does so without knowledge of the source of the request. Mx responses to a request will always get back to the correct client because the operating system keeps track of the source and destination details.

These two behaviors combined necessitate manual state tracking.

#### **Mx Restart**

If Mx exits while a Remote Access client is actively connected, the client is not notified. The client will continue to behave as if the connection is valid. If the client attempts to send a command while Mx is not running, an exception will be thrown for the client to handle. This typically involves the client calling Terminate() and performing any necessary cleanup routines. It is good practice to always call MxClient.Terminate() during cleanup or exit routines, even if Mx is not running. This ensures that the properstate of the client's "internals" is maintained.

If Mx is restarted while the client connection is active (that is, the client has not terminated), the client will again not be notified. Mx, being a fresh instance, will have no entries in its client connection database. In this state, if the client sends a command, Mx will service it even though Mx does not have a record of this connection being active. This presents two concerns:

- 1. Mx will act as if no clients are connected, potentially leading to unwanted behaviors, e.g., displaying normally suppressed popup dialogs in response to commands.
- 2. If another client attempts to connect normally (i.e., with forceIfActive=false), Mx unaware of any existing client connection 鈥?will not notify the new client of the existing connection, leading to the Multiple Active Clients state.

#### **Solutions**

The Mx Remote Access Client provides a command to report the status of the client's connection to Mx. This is exposed through the Boolean MxClient.Connected property, as illustrated below:

```
MxClient mxClient = null;
try
{
    mxClient = new MxClient("127.0.0.1");
    Console.WriteLine(mxClient.Connected); // False
    mxClient.Connect(false);
    Console.WriteLine(mxClient.Connected); // True
    // If Mx shuts-down now鈥?
    Console.WriteLine(mxClient.Connected); // False
    // 鈥�and now Mx restarts鈥?
    Console.WriteLine(mxClient.Connected); // False
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
}
finally
{
    if (mxClient != null)
    {
        mxClient.Terminate();
        Console.WriteLine(mxClient.Connected); // False
    }
    mxClient = null;
}
```

Checking the Connected property at strategic intervals will help maintain proper client connection state. It is recommended that that the connection state be checked at these times at a minimum:

- Prior to opening an application with the Mx.OpenApplication() command;
- Before loading settings using Mx.LoadSettings() or Mx.LoadSettingsUsingOptions() commands;
- Before and after long-running commands (i.e., commands that block the client for extended periods, such as large stitch measurements);
- After long periods of inactivity.

### **16.2 Mx Directory Types**

All UI Application Script Csv Swli AFC Measurement ShortTerm DeltaPsi Bin Xml Setting Application Data Signal Data Programming Application Reference VisionPro Persistance Image Recipe Result Text Mask Fiducial Zernike Average Proc Stats Logging Slice Region Region Stats Cal Data Cal Data Archive

### **16.3 Example Code**

These sample code files as well as others can be found in: C:\ProgramData\Zygo\Mx\RemoteAccess\Samples

#### **MxBasic.cs**

```
using System;
using System.IO;
using Zygo.MetroProXP.RemoteAccessClient;
namespace RemoteAccessClientSample
    /// <summary>
    /// Sample application for basic Mx service functionality,
    /// e.g., application loading, unloading, and status.
    /// </summary>
    class MxBasic
    {
        public static void Main(string[] args)
        {
            MxClient mxClient = null;
            try
            {
                string host = "localhost";
                // Allow hostname to be specified at the command line
                if ((args != null) && (args.Length > 0))
                {
                    host = args[0];
                }
                // Create Remote Access Client instance.
                mxClient = new MxClient(host);
                // Connect to Mx.
                Console.WriteLine("Press any key to connect to Mx...");
                Console.ReadKey(true);
                Console.Write("Connecting to Mx...");
                mxClient.Connect(false);
```

```
Console.WriteLine();
    // Check connection status.
    if (mxClient.Connected)
    {
        Console.WriteLine("Done!");
    }
    else
    {
        throw new Exception("Not connected to Mx.");
    }
    // Get and print application status
    Console.WriteLine(String.Format("Is application open? {0}",
                                    mxClient.Mx.IsApplicationOpen()));
    Console.WriteLine("Press any key to continue...");
    Console.ReadKey(true);
    // Open the Micro app
    string appFile = @"C:\Users\zygo\Documents\Mx\Apps\Micro.appx";
    Console.WriteLine(String.Format("Opening application: \"{0}\" ...",
                                    appFile));
    mxClient.Mx.OpenApplication(appFile);
    Console.WriteLine("Press any key to continue...");
    Console.ReadKey(true);
    // Get and print application status
    if (mxClient.Mx.IsApplicationOpen())
    {
        Console.WriteLine(String.Format("Application opened: \"{0}\"",
                                        appFile));
    }
    else
    {
        Console.WriteLine("Application is not open.");
    }
    Console.WriteLine("Press any key to continue...");
    Console.ReadKey(true);
    // Close application, get and print application status
    Console.WriteLine("Closing application...");
    mxClient.Mx.CloseApplication();
    Console.WriteLine(String.Format("Is application open? {0}",
                                    mxClient.Mx.IsApplicationOpen()));
    Console.WriteLine("Press any key to continue...");
    Console.ReadKey(true);
}
catch (ZygoError ze)
{
    // Catch any errors originating from Mx
    Console.WriteLine(ze.Message);
    if (ze.InnerException != null)
    {
        Console.WriteLine(ze.InnerException.Message);
```

```
}
            }
            catch (Exception ex)
            {
                // Catch any exceptions not originating from Mx
                Console.WriteLine(ex.Message);
            }
            finally
            {
                // Terminate the connection and nullify the MxClient instance
                if (mxClient != null)
                {
                    mxClient.Terminate();
                    Console.WriteLine(String.Format("Disconnected from Mx? {0}",
                                                     !mxClient.Connected));
                }
                mxClient = null;
            }
            Console.WriteLine("Press any key to exit...");
            Console.ReadKey(true);
        }
    }
}
```

#### **MxIntermediate.cs**

```
using System;
using System.IO;
using Zygo.MetroProXP.RemoteAccessClient;
namespace RemoteAccessClientSample
{
    /// <summary>
    /// Sample application for intermediate Mx service functionality,
    /// e.g., application and data loading, retrieving results and attributes,
    /// modifying control values, and saving the application.
    /// </summary>
    class MxIntermediate
    {
        public static void Main(string[] args)
        {
            MxClient mxClient = null;
            try
            {
                string host = "localhost";
                // Allow hostname to be specified at the command line
                if ((args != null) && (args.Length > 0))
                {
                    host = args[0];
                }
```

#### **Supplemental Info**

```
// Create Remote Access Client instance.
mxClient = new MxClient(host);
// Connect to Mx.
Console.WriteLine("Press any key to connect to Mx...");
Console.ReadKey(true);
Console.Write("Connecting to Mx...");
mxClient.Connect(false);
Console.WriteLine();
// Check connection status.
if (mxClient.Connected)
{
    Console.WriteLine("Done!");
}
else
{
    throw new Exception("Not connected to Mx.");
}
// File below expected to exist in the current open directory
// for Application files
string appFilename = "Micro.appx";
// File below expected to exist in Samples subfolder of the
// current open directory for Data files.
string dataFilename = "Plot3D.datx";
// Get and print application status
Console.WriteLine("Is application open? " +
                  mxClient.Mx.IsApplicationOpen());
// Open application
string openAppDir = mxClient.SystemCommands.GetOpenDir(
                    FileTypes.Application);
string appFilePath = Path.Combine(openAppDir, appFilename);
Console.WriteLine(String.Format("Opening application: \"{0}\" ...",
                                appFilePath));
mxClient.Mx.OpenApplication(appFilePath);
// Get and print application status
Console.WriteLine("Is application open? " +
                  mxClient.Mx.IsApplicationOpen());
// Load a sample data file
string openDataDir = mxClient.SystemCommands.GetOpenDir(
                     FileTypes.Data);
string dataFilePath = Path.Combine(openDataDir,
                                   "Samples",
                                   dataFilename);
Console.WriteLine(String.Format("Loading data: \"{0}\" ...",
                                dataFilePath));
mxClient.Mx.LoadData(dataFilePath);
```

```
// Retrieve results and attributes
                // Paths to the results and attributes of interest
                string[] pvPath = new string[] {
                    "Analysis",
                    "Surface",
                    "Surface Parameters",
                    "Height Parameters",
                    "PV"};
                string[] saPath = new string[] {
                    "Analysis",
                    "Surface",
                    "Areal ISO Parameters",
                    "Height Parameters",
                    "Sa"};
                string[] latResPath = new string[] {
                    "Instrument",
                    "Measurement Setup",
                    "Acquisition",
                    "Lateral Resolution"};
                string[] dataFilenamePath = new string[] {
                    "System",
                    "Load",
                    "Data Filename"};
                // Create aliases for Units to save typing
                Unit umUnit = Unit.MicroMeters;
                Unit nmUnit = Unit.NanoMeters;
                // Retrieve the result and attribute data from Mx
                double pv = mxClient.Mx.GetResultNumber(pvPath, umUnit);
                double sa = mxClient.Mx.GetResultNumber(saPath, nmUnit);
                double latRes = mxClient.Mx.GetAttributeNumber(latResPath, umUnit);
                string dataFile = mxClient.Mx.GetAttributeString(dataFilenamePath);
                // Display the information
                Console.WriteLine(String.Format("PV = {0} {1}", pv, umUnit));
                Console.WriteLine(String.Format("Sa = {0} {1}", sa, nmUnit));
                Console.WriteLine(String.Format("Lateral Resolution = {0} {1}",
                                                latRes, umUnit));
                Console.WriteLine(String.Format("Data Filename = \"{0}
\"", dataFile));
                // Change the Measurement Type control value
                string[] measTypePath = new string[] {
                    "Instrument",
                    "Measurement Setup",
                    "Acquisition",
                    "Measurement Type"};
                Console.WriteLine("Current Measurement Type: " +
                                  mxClient.Mx.GetControlString(measTypePath));
                string measType = "Intensity SnapShot";
                Console.WriteLine("Changing Measurement Type to: " + measType);
                mxClient.Mx.SetControlString(measTypePath, measType);
```

```
// Save the application
                string saveAppDir = mxClient.SystemCommands.GetSaveDir(
                                    FileTypes.Application);
                string saveAppFilename = String.Format(
                                          "{0}Test.appx",
                                          Path.GetFileNameWithoutExtension(
                                          appFilePath));
                string saveAppPath = Path.Combine(saveAppDir, saveAppFilename);
                Console.WriteLine(String.Format("Saving application as: \"{0}
\" ...",
                                                 saveAppPath));
                mxClient.Mx.SaveApplicationAs(saveAppPath);
                Console.WriteLine("Press any key to continue...");
                Console.ReadKey(true);
                // Close application, get and print application status
                Console.WriteLine("Closing application ...");
                mxClient.Mx.CloseApplication();
                Console.WriteLine("Is application open? " +
                                  mxClient.Mx.IsApplicationOpen());
            }
            catch (ZygoError ze)
            {
                // Catch any errors originating from Mx
                Console.WriteLine(ze.Message);
                if (ze.InnerException != null)
                {
                    Console.WriteLine(ze.InnerException.Message);
                }
            }
            catch (Exception ex)
            {
                // Catch any exceptions not originating from Mx
                Console.WriteLine(ex.Message);
            }
            finally
            {
                // Terminate the connection and nullify the MxClient instance
                if (mxClient != null)
                {
                    mxClient.Terminate();
Console.WriteLine("Disconnected from Mx? " + !mxClient.Connected);
                }
                mxClient = null;
            }
            Console.WriteLine("Press any key to exit...");
            Console.ReadKey(true);
        }
    }
```
