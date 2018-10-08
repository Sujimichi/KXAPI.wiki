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



### Automatic Login
You don't actually need to call login(). If the user is not logged in, when you make a request on the API the login process will be triggered and once it has completed the initial request will be processed.  

For example, in the following code `test_connection` is called on the API.  If the user is not logged in, the request to /test_connection is stored and the login process takes over.  Once the user has been logged in, the initial request to /test_connection is resumed. If the user was already logged in the request to /test_connection would take place right away.

```c#
KerbalX.api.test_connection((response, status_code) => {
  //code here is called after the user has been logged in and the request to /test_connection has returned.
});
```

***
### The anatomy of an API request
Most api methods take a callback as their argument.  The `RequestCallback` is a delegate with a string and an integer as arguments, and it will be called when the KerbalX server returns a response.  The first \<string> argument is the text response from the server, in most cases a JSON string. The second \<integer> argument is the HTTP status code of the response, which if everything is OK will be 200. See [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) if you are unfamiliar with these.

```c#
KerbalX.api.test_connection((response, status_code) => {
    if(status_code == 200){
        Debug.log(response);
    }else{
        Debug.log("Something went wrong");
    }
});
```
***
### Handling Errors
As the above example shows, the `status_code` argument can be used to handle errors for each request.  If you get a status code other than 200 then either an error or a failed validation has occurred. 

The key status codes to watch for are 200 (OK), 400 (Incomplete/Bad request) and 422 (Unprocessable request)
The latter two only apply when making a request which creates a database entry on the server (PUT/POST requests).  

All other status codes are considered error codes.

```c#
KerbalX.api.failed_to_connect
```
Will be `true` if the API is unable to connect to KerbalX (ie network issue or if the site is down).

```c#
KerbalX.api.server_error_message
```
Will contain an error message string if any error status code has been returned, otherwise it will be null.
```c#
KerbalX.api.upgrade_required
```
will be `true` if the API needs to be updated.

`KerbalX.api.has_errors` Will be `true` if any of the above are true/populated, and `KerbalX.api.show_errors()` will display a UI dialog with the error message.

So you can add this to your OnGUI() method to catch and display any errors:

```c#
if(KerbalX.api.has_errors){
    KerbalX.api.show_errors();
}
```

***

### API Methods
more info coming soon

```c#
KerbalX.api.dismiss_current_update_notification()
```

```c#
KerbalX.api.deferred_downloads_enabled(RequestCallback callback)
```

```c#
KerbalX.api.enable_deferred_downloads(RequestCallback callback)
```



```c#
KerbalX.api.fetch_download_queue(CraftListCallback callback)
```

```c#
KerbalX.api.fetch_past_downloads(CraftListCallback callback)
```

```c#
KerbalX.api.fetch_favoutite_craft(CraftListCallback callback)
```

```c#
KerbalX.api.fetch_users_craft(CraftListCallback callback)
```

```c#
KerbalX.api.remove_from_queue(RequestCallback callback)
```

```c#
KerbalX.api.download_craft(RequestCallback callback)
```

```c#
KerbalX.api.fetch_existing_craft(RequestCallback callback)
```


```c#
KerbalX.api.upload_craft(WWWForm craft_data, RequestCallback callback)
```

```c#
KerbalX.api.update_craft(int id, WWWForm craft_data, RequestCallback callback)
```

```c#
KerbalX.api.lookup_parts(WWWForm part_info, RequestCallback callback)
```

### GeoCache Interface

```c#
KerbalX.api.fetch_geo_cache_list(RequestCallback callback)
```

```c#
KerbalX.api.search_geo_caches(WWWForm search_params, RequestCallback callback)
```

```c#
KerbalX.api.fetch_geo_cache(int geo_cache_id, RequestCallback callback)
```

```c#
KerbalX.api.upload_geo_cache(WWWForm geo_cache_data, RequestCallback callback)
```

```c#
KerbalX.api.update_geo_cache(int geo_cache_id, WWWForm geo_cache_data, RequestCallback callback)
```

```c#
KerbalX.api.destroy_geo_cache(int geo_cache_id, RequestCallback callback)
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
