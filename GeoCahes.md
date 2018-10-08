### GeoCache Interface

#### fetch_geo_cache_list
returns a JSON string with basic information about **all** geo caches.

```c#
KerbalX.api.fetch_geo_cache_list(RequestCallback callback)
```
Example usage: 
```c#
KerbalX.api.fetch_geo_cache_list((resp, code) => {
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
