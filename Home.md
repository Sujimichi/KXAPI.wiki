# Welcome to the KXAPI wiki!

More info coming soon!

### Initial Setup
First put this line at the end of your AssemblyInfo.cs file:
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
Your mod does not need to do anything to handle KerbalX usernames/emails or passwords. That is all handled by KXAPI.  A call to .login() on the API will either prompt the display of a login dialog, or if the user already has a authentication token file (KerbalX.key) in the root of their KSP install, it will verify that token is valid.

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
