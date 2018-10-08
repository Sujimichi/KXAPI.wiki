# GeoCache Interface


### search_geo_caches
```c#
KerbalX.api.search_geo_caches(WWWForm search_params, RequestCallback callback)
```
returns a JSON string with basic information about geo caches which match search paramiters.  
Takes a WWWForm which can define a number of fields that will be used to search for geo caches.  Currently only `name` is supported but more fields will be added.

Example usage:
```c#
WWWForm search_params = new WWWForm();
search_params.AddField("name", "foo");

KerbalX.api.search_geo_caches(search_params, (resp, code) => {
    Debug.Log(resp);
}); 
```
Example response:
```
[
  {
    "id": 1,
    "name": "foo",
    "coordinates": "not set",
    "created_at": "2018-10-06 10:50:37 UTC"
  },
  {
    "id": 4,
    "name": "foobar",
    "coordinates": "someplace",
    "created_at": "2018-10-06 22:38:53 UTC"
  }
]
```

### fetch_geo_cache_list
```c#
KerbalX.api.fetch_geo_cache_list(RequestCallback callback)
```
returns a JSON string with basic information about **all** geo caches.  **It is not recommended to use this method, it is just included for testing purposes and will likely be deprecated.**  
Example usage: 
```c#
KerbalX.api.fetch_geo_cache_list((resp, code) => {
    Debug.Log(resp);
});
```
Example response: (same as above).


### fetch_geo_cache
```c#
KerbalX.api.fetch_geo_cache(int geo_cache_id, RequestCallback callback)
```
Returns the geo cache file, as a string, for a given ID.  The response can be parsed by ConfigNode.

Example usage:
```c#
int geo_cache_id = 42;
KerbalX.api.fetch_geo_cache(geo_cache_id, (geo_cache, code) => {
	if(code == 200){
    	ConfigNode geo = ConfigNode.Parse(geo_cache);
    }
});     
```


### upload_geo_cache
```c#
KerbalX.api.upload_geo_cache(WWWForm geo_cache_data, RequestCallback callback)
```
create a new geo cache on KerbalX and populate with it's file and other attributes.

Example Usage:
```c#
//get or create ConfigNode object for geo cache
ConfigNode geo_cache = new ConfigNode();
geo_cache.name = "GEO_CACHE";
geo_cache.AddValue("some attr", "some value");
geo_cache.AddValue("some other attr", "some other value");

//upload the geo cache
WWWForm form = new WWWForm();
form.AddField("name", "foobar");
form.AddField("coordinates", "someplace");
form.AddField("file", geo_cache.ToString());

KerbalX.api.upload_geo_cache(form, (resp, code) => {                    
    if(code == 200){
        //example resp: "{\"created\":true,\"id\":8}"
        int database_id = int.Parse(JSON.Parse(resp)["id"]); ﻿   
    }else if(code == 422){ //unable to save geo_cache (ie invalid data).
        //example resp: "{\"created\":false,\"errors\":\"unable to save because reasons\"}"
        Debug.Log(JSON.Parse(resp)["errors"]);
    }else{
        Debug.Log("unknown error: " + resp);
    }    
});
```


### update_geo_cache
```c#
KerbalX.api.update_geo_cache(int geo_cache_id, WWWForm geo_cache_data, RequestCallback callback)
```
### destroy_geo_cache
```c#
KerbalX.api.destroy_geo_cache(int geo_cache_id, RequestCallback callback)
```
