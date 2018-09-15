# Welcome to the KXAPI wiki!

The KerbalX API is a mod dependency that can enable your mod to access KerbalX.com.  
In order for your mod to use the KXAPI you first need to request API access. Email [KerbalX Suppot](mailto:support@KerbalX.com) or [message Katateochi on the KSP forums](https://s3.us-west-2.amazonaws.com/kerbal-forum-uploads/monthly_12_2015/hM2es4F_jpg1.thumb_790cbc0cea6f7fea547d569eeceb96b1.fe79e947a36bd660160ae1416ec7b62b)
Once your mod has been accepted you'll be able to connect to KerbalX.com with KXAPI.

### Initial Setup
Put this line at the end of your AssemblyInfo.cs file to tell KSP that your mod depends on KXAPI:
```c#
[assembly: KSPAssemblyDependency("KXAPI", 1, 0)]
```
Then add KXAPI to your the references.

To use the API you need to create an instance of the API and supply your mod's name and version. 
Add this class to your project:

```c#
using System;
using UnityEngine;
using KXAPI;

namespace MyMod
{
    internal class KerbalX
    {        
        internal static KerbalXAPI api = new KerbalXAPI("My Mod", "1.2.3");        
    }
}
```

### Logging In
Your mod does not need to do anything to collect or handle KerbalX usernames/emails, passwords or authentication tokens. That is all handled by KXAPI.  


You can call .login() on the API to expressly trigger a login event, **but you don't have to do this**.  When any other request is made on the API, if the user is not yet logged in, then the login process will be triggered and once complete the initial request will be carried out.

The login process can take 1 of 3 paths:  
If the user has already been logged in (ie by another mod using the API) then a session has already been created and the user has been authenticated. In this case your mod's request will be carried out instantly using the already active token.
If the user has previously logged in and a KerbalX.key token file has been created, then a request is made to authenticate the token and if it's valid then your mod's request will be carried out.
If there is no KerbalX.key token file, or if the token it contains is invalid, then a LoginUI will be displayed so the user can enter their KerbalX username/password. Once they complete logging in, your mod's request will be carried out.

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
            KerbalX.api.login((login_successful) => {
                if(login_successful){
                    Debug.Log("horray! I logged in");
                }
            });
        }
    } 
}
```
