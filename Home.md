# Welcome to the KXAPI wiki!

More info coming soon!

### Initial Setup
Put this line at the end of your AssemblyInfo.cs file to tell KSP that your mod depends on KXAPI:
```c#
[assembly: KSPAssemblyDependency("KXAPI", 1, 0)]
```
Then add the reference to KXAPI.

To use the API you need to create an instance of the API and supply your mod's name and version. 
It is recommended to assign this to a static variable.

```c#
using System;
using UnityEngine;
using KXAPI;
namespace MyMod
{
    internal class MyMod
    {        
        internal static KerbalXAPI api = new KerbalXAPI("my mod", "1.2.3");        
    }
}
```

### Logging In
Your mod does not need to do anything to collect or handle KerbalX usernames/emails, passwords or authentication tokens. That is all handled by KXAPI.  
A call to .login() on the API will either prompt the display of a login dialog, or if the user already has a authentication token file (KerbalX.key) in the root of their KSP install, it will verify that token is valid.

The login UI that is displayed while on the KSP main menu is different to the login UI used on all other scenes. On the main menu the UI is partially hidden to one side if the user has already logged in, but can be shown by clicking on the tab.  If the user has not logged in then it automatically moves into view.
On all other screens it is shown as a simpler, modal dialog.

api.login can be given a callback method, which will be run once the user has completed logging in.  

```c#
namespace MyMod
{
    [KSPAddon(KSPAddon.Startup.MainMenu, false)]
    internal class MyModMainMenu : MonoBehaviour
    {
        private void Start(){
            MyMod.api.login((login_successful) => {
                if(login_successful){
                    Debug.Log("horray! I logged in");
                }
            });
        }
    } 
}
```
