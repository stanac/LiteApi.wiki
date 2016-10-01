LiteApi is using old-school root/controller/action mapping methods. By default every action will respond to /api/{controller}/{action} URL. 

## Controllers matching

<div style="Background-color: red; color: white; padding: 10px">
<strong>Warning!!! this article is obsolate from version >= 0.4.0, it will be updated to reflect the changes. </strong>
</div>

<br/>

If we want to change UrlRoot ('/api/' part from URL above) we can use `LiteApi.Attributes.UrlRootAttribute`. With this attribute we can set different root of the controller or even remove the root. Check following examples:

```csharp
using LiteApi;
using LiteApi.Attributes;

namespace Demo
{
    // DEFAULT ROOT Controller
    public class AdditionController : LiteController
    {
        // this action will respond to: /api/addition/doit?a=4&b=9
        // when no [UrlAttribute] is present than default root is "/api/"
        public int DoIt(int a, int b) => a + b;
    }

    // NO ROOT Controller
    [UrlRoot("")] // or we can use [UrlRoot(null)], there is no difference
    // Notice that "Controller" from the name is removed when controller is mapped to URL
    public class ValuesController : LiteController 
    {
        // this action will respond to: /values/add?a=1&b=4
        public int Add(int a, int b) => a + b;
    }

    // MULTIPART ROOT controller
    [UrlRoot("/api/v2/")] // we can add as many root parts as we want
    // "Controller" is not necessary in the name, it's just convenient to follow convention  
    public class Operations : LiteController 
    {
        // this action will respond to: /api/v2/operations/subtract?a=5&b=4
        public int Subtract(int a, int b) => a - b;
    }
}
```

From the examples above, we can conclude following:

- each controller needs to inherit `LiteApi.LiteController` class
- by default if `UrlRootAttribute` is not present, URL root will be `/api/`
- with `UrlRootAttribute` we can remove UrlRoot or change it (it can be single-part or multi-part URL)
- "Controller" is not necessary part of controller class name, if it's set it will be removed from URL matching
- controller and action name matching is case insensitive

## Actions matching

There isn't much to say about action name matching. Action will always match to URL by method name, currently there is no way to rename it with an attribute, but it's planned to be implemented. Another feature left to be desired is matching by HTTP method and controller name only.

For matching HTTP method we can use one of the attributes (all are in `LiteApi.Attributes` namespace): `HttpGetAttribute`, `HttpPostAttribute`, `HttpPutAttribute`, `HttpDeleteAttribute`. If no attribute is set, method will respond to HTTP GET method. One action cannot have multiple attributes for HTTP method matching, I don't know what will happened if you try to do it.

## Parameters matching

Parameter matching is done by model binders. Any JSON can be passed by HTTP request body and deserialized as parameter by LiteApi. For parameters from request body there is one condition to be met: only one parameter can be passed in the HTTP request body (it can be complex or simple model, anything that can be deserialized by <a href="http://www.newtonsoft.com/json" target="_blank">Json.NET</a>).

Note that parameters passed as URL parts are not supported (at the moment) by LiteApi, e.g. "/api/{controller}/{action}/{id}" is not supported.
For parameters from query string following types are supported:

- bool
- string
- char
- Int16
- Int32
- Int64
- UInt16
- UInt32
- UInt64
- Byte
- SByte
- decimal
- float
- double
- DateTime
- Guid
- Nullable&lt;T&gt; where T is one of the types above
- List&lt;T&gt;, T[], IEnumerable&lt;T&gt; where T is one of the previous types (including nullable vairants)
- Dictionary&lt;TKey, TValue&gt; and IDictionary&lt;TKey, TValues&gt; where TKey and TValue are one of the types above (simple types and their nullable variants)

For matching collection (List, Array or IEnumerable) parameter of name `collection`, here is a sample URL:
```
/api/values/sum?collection=6&collection&=98&collection=45
// This URL will match action with parameter named collection which can be
// one of the following types: List<int>, int[], IEnumerable<int>
```

Matching IDictionary or Dictionary parameter is done in query by following format:
```
/api/values/doSomething?dict.a=4&dict.n&=7&dict.f=9
// This URL will match action with parameter named dict which is of type
// IDictionary<int, string> or Dictionary<int, string> where key value pairs will be:
// { "a" = 4 }, { "n" = 7 }, { "f" = 9 }
```

LiteApi is making guess from where parameter is coming from (URL or body). If parameter type is supported by model binders (one of the parameter types from the list above) it will try to find it in the URL, if it's not supported by model binders it will look into the body (if HTTP request method is supporting body). You can override this behavior with parameter attributes `FromUrl` and `FromBody` (both are in `LiteApi.Attributes` namespace).

Here is a sample controller with overridden parameter sources:

```csharp
using LiteApi;
using LiteApi.Attributes;
using System.Linq;

namespace Demo
{
    public class ValuesController : LiteController
    {
        [HttpPost]
        public int Sum([FromBody] int[] array, [FromUrl] int? additionalValue) 
            => array.Sum() + (additionalValue ?? 0);
    }
}
```

If you need additional support for parameter types from URL you can implement `LiteApi.Contracts.Abstractions.IQueryModelBinder` or inherit `LiteApi.Services.ModelBinders.BasicQueryModelBinder` and override appropriate methods. After you implement your custom query model binder (let's call it MyModelBinder) you can register it when registering middleware:

```csharp
public void Configure(IApplicationBuilder app)
{
    app.UseLiteApi(
        LiteApiOptions.Default
        .AddAdditionalQueryModelBinder(new MyModelBinder())
      //.AddAdditionalQueryModelBinder(new MyAnotherModelBinder())
    );
}
```

You can add as many custom model binder implementations as you want.

## What is left to be done
What is left to be implemented for some of the future releases of LiteApi:

- Support action renaming with an attribute
- Implement attribute that will support matching action by controller name only (like in WEB API from MVC middleware)
- Anything else I might have forgot? please leave a comment