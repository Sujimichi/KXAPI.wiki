# Welcome to the KXAPI wiki

The KerbalX API is a mod dependency that can enable your mod to access KerbalX.com.  
**In order for your mod to use the KXAPI you first need to request API access.** Email [KerbalX Support](mailto:support@KerbalX.com) or [message Katateochi on the KSP forums](https://s3.us-west-2.amazonaws.com/kerbal-forum-uploads/monthly_12_2015/hM2es4F_jpg1.thumb_790cbc0cea6f7fea547d569eeceb96b1.fe79e947a36bd660160ae1416ec7b62b)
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
###### The following examples assume that you have added this to your code.

### Logging In
**Your mod does not need to do anything to collect or handle KerbalX usernames/emails, passwords or authentication tokens.** That is all handled by KXAPI.  
You can prompt a login by calling:
```c#
KerbalX.api.login();
```
This can be done at any point during or after `Start()` in the MonoBehaviour sequence of events.  

If the user has not ever logged in, then this will cause a login interface to be displayed.  If the user has previously logged in (and has a KerbalX.key token file in their KSP root) then this will authenticate the token (without showing a login UI). If the token is no longer valid then the login UI will be displayed.

<p align="center"> <img src="https://i.imgur.com/WOFKLZm.png?1"> <img src="https://i.imgur.com/RqmeWlT.png?2"></p>

On all scenes except the main menu the login UI is a modal dialog (left).
If login is called while on the main menu scene the UI is slightly different (right) and will always be shown (but will be retracted to one side if the user's token has been authenticated).

If the user has been logged in, the login UI will always be shown on the main menu scene, as this provides the user the option to logout.  

login() can be given a callback method (delegate), which will be called once the user has completed logging in.  The callback is passed a bool variable which is set to `true` if login has been successful and `false` if login has be cancelled.  Note: the callback is only called with a `false` argument if the user cancels the login process, it is not called if they enter incorrect login details. The user can keep trying to login until they succeed (`callback(true)`) or cancel (`callback(false)`).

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

#### Other Login related methods

```c#
KerbalX.api.logged_in
```
returns a bool; `true` if the user is logged in, otherwise `false`

```c#
KerbalX.api.logged_out
```
returns a bool; `true` if the user is logged out, otherwise `true`

```c#
KerbalX.api.logged_in_as
```
returns a string with the logged in user's username (if not logged in, returns `null`)


***
### Automatic Login
You don't actually need to call login(). If the user is not logged in, when you make a request on the API the login process will be triggered and once it has completed the initial request will be processed.  

For example, in the following code the API is asked to call `test_connection`.  If the user is not logged in, the request to /test_connection is stored and the login process takes over.  Once the user has been logged in the initial request to /test_connection is resumed.

```c#
KerbalX.api.test_connection((response, status_code) => {
  //code here is called after the user has been logged in and the request to /test_connection has returned.
});
```


.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
