# Welcome to the KXAPI wiki!

More info coming soon!

```c#
using KXAPI;
namespace MyMod
{
  [KSPAddon(KSPAddon.Startup.MainMenu, false)]  
  public class KerbalX : MonoBehaviour  
  {
    internal static KerbalXAPI api = null;

    private void Awake(){
      KerbalX.api = new KerbalXAPI("MyMod", "3.2.1");      
    }
  }  
}
```
