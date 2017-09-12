# Fedex Cross Border .NET SDK
## Summary
Built to evolve, with the cutting edge web technology. Uses REST API to our backend, and it is fully integrated with our new Checkout API, that will be launch soon.
We rely on strong and accepted technology in the Internet Industry.

## Prerequisites
.NET 3.5 or later

## Assembly Dependency

The FedexCrossBorder SDK .NET depend on Newtonsoft Json, which can be downloaded directly or referenced by your code project through Nuget.
[Newtonsoft.Json] (http://www.nuget.org/packages/Newtonsoft.Json)

If your project has Newtonsoft.Json and generate some conflits, try to update the package: Opened the Tools > NuGet Package Manager > Package Manager Console and ran:
```
Update-Package Newtonsoft.Json
```
## Requirements
This SDK requires Visual Studio 2013 for Universal Windows Apps, or Visual Studio 2017 with the Universal Windows Platform development workload. If you already have Visual Studio installed, you can run the installer again to add the UWP tools.

## Manual Installation
You can download the SDK for a manual installation. Then, to use the libaries include in your project:

```csharp
using FedExCrossBorder;
```
[DONWLOAD .NET SDK](https://partnertools.crossborder.fedex.com/ppay_dashboard/download/fedexcrossborder-sdk-php.tar.gz?v0.1.23)

## Getting Started
**1. Get Credentials**
You must create your access credentials here Sample:
Open your `app.config` file and add your credentials.

Example:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    <add key="FCB_CLIENT_ID" value="YOUR_CLIENT_ID"/>
    <add key="FCB_CLIENT_SECRET" value="YOUR_CLIENT_SECRET"/>
    <add key="FCB_PARTNER_KEY" value="YOUR_PARTNER_KEY"/>

    <add key="API_URL" value="https://checkout.crossborder.fedex.com"/>
    <add key="API_OAUTH_URL" value="https://secure.crossborder.fedex.com"/>
    <add key="API_CURRENCY_URL" value="https://partnertools.crossborder.fedex.com"/>
    <add key="API_PURPLEPAY" value="https://purplepay.crossborder.fedex.com"/>
    <add key="API_TOOLZ" value="https://toolz.bongous.com"/>
  </appSettings>
</configuration>
```

Create a file and use the namespace `FedExCrossBorder`.

```csharp
using FedExCrossBorder.Adapter;
using FedExCrossBorder.Auth;
using FedExCrossBorder.WebApp;
using FedExCrossBorder.WebApp.Entity;

protected void LoadConfiguration()
{
    // Building an Oauth Client
    Credentials credentials = new Credentials(
    ConfigurationManager.AppSettings["FCB_CLIENT_ID"],
    ConfigurationManager.AppSettings["FCB_CLIENT_SECRET"],
    ConfigurationManager.AppSettings["FCB_PARTNER_KEY"]
    );

    // Building an Oauth Client
    OAuthClient oauthClient = new OAuthClient(credentials, ConfigurationManager.AppSettings["API_OAUTH_URL"]);
    var access_token = oauthClient.clientCredentials();
}
```

**2. Cart transfer**
You must send us the contents of your cart matching the variables we use.
You can view all FedEx Cross Border item variables and references here.

Example:
```csharp
// Building a Client with access Token - Credentials are used only once, and the access Token is sent on each new request
Dictionary<String, Object> config = new Dictionary<String, Object>()
{
    { "headers", new Dictionary<String, String>()
        {
            { "domain", ConfigurationManager.AppSettings["API_PURPLEPAY"] }
        } 
    }
};
WebAppClient webAppClientWithCredentials = new WebAppClient(config);
webAppClientWithCredentials.AccessToken = access_token.Token;
webAppClientWithCredentials.PartnerKey = ConfigurationManager.AppSettings["FCB_PARTNER_KEY"];

//MERCHANT CONFIG
Merchant merchant = new Merchant
{
    PartnerKey = ConfigurationManager.AppSettings["FCB_PARTNER_KEY"]
};

//ORDER
Order order = new Order
{
    OrderCurrency = "USD"
};

//PRODUCTS
Product product = new Product
{
    Id = "FXB-demoWebapp-1",
    Name = "Test product"
    UnitPrice = 98.49f,
    CountryOfOrigin = "CN",
    Quantity = 2
};

//BILLING ADDRESS
Address billingAddress = new Address
{
    Country = "CA"
};

//CUSTOMER INFO
Customer customer = new Customer
{
    Billing = billingAddress
};

//CART CREATION
Cart car = new Cart
{
    Merchant = merchant,
    Order = order,
    Customer = customer,
    Products = new List<Product>() { product }
};

var widget = webAppClientWithCredentials.getWidget(car);
return View((object)widget);
```

**3. Add the Widget to HTML**
You can add the widget content and the widget container to your HTML structure. 

Example:
```html
@model string
@{
    ViewBag.Title = "WebAppMerchantDirect";
}
<!-- START FedEx® Cross Border Widget -->
<div id="widget-fastbox-app-container">
    @Html.Raw(Model)
</div>
<!-- END FedEx® Cross Border Widget -->
```


**4. Launch code**
Add `fcb_web_app class` to any HTML component to launch Widget. 

Example:
```html
<button type="button" class="btn btn-success fcb_web_app">
    Proceed to Secure Checkout
</button>
```

## Geolocation
Geolocation provides access to the location of the device. This allows Merchants to offer customized results based on the user's location.

Example:
```csharp
using FedExCrossBorder.Auth;
using FedExCrossBorder.Adapter;
using FedExCrossBorder.Geolocation;
using FedExCrossBorder.Geolocation.Entity;
using System.Configuration;
            
public void getCountry(
{
    string ipAddress = "190.233.97.170"; //BUYER IP
            
    Credentials credentials = new Credentials(
        ConfigurationManager.AppSettings["FCB_CLIENT_ID"],
        ConfigurationManager.AppSettings["FCB_CLIENT_SECRET"],
        ConfigurationManager.AppSettings["FCB_PARTNER_KEY"]
        );
            
    NetHttpAdapter netAdapter = new NetHttpAdapter();
    OAuthClient oauthClient = new OAuthClient(credentials, ConfigurationManager.AppSettings["API_OAUTH_URL"]);
    GeolocationClient geolocationClient = new GeolocationClient(credentials, netAdapter, ConfigurationManager.AppSettings["API_URL"]);
            
    FedExCrossBorder.Geolocation.Entity.Geolocation geo;
    geo = geolocationClient.getCountry(ipAddress);
    return View((object)content);
}
```


## Currency
Fedex Cross Border API now includes a Currency function, to show the currency for each country. 

Example:
```csharp
public void GetExchangeRate()
{
    Credentials credentials = new Credentials(
        ConfigurationManager.AppSettings["FCB_CLIENT_ID"],
        ConfigurationManager.AppSettings["FCB_CLIENT_SECRET"],
        ConfigurationManager.AppSettings["FCB_PARTNER_KEY"]
        );
    NetHttpAdapter netAdapter = new NetHttpAdapter();
    OAuthClient oauthClient = new OAuthClient(credentials, ConfigurationManager.AppSettings["API_OAUTH_URL"]);

    CurrencyClient currencyClient = new CurrencyClient(credentials, netAdapter, ConfigurationManager.AppSettings["API_CURRENCY_URL"]);
    string response = currencyClient.getExchangeRate(ConfigurationManager.AppSettings["FCB_PARTNER_KEY"]);

    Dictionary<string, List<Dictionary<string, string>>> obj2 = JsonConvert.DeserializeObject<Dictionary<string, List<Dictionary<string, string>>>>(response);

    String val = obj2["USD"][0]["code"];
    foreach (Dictionary<string, string> curr in obj2["USD"])
    {
        if (curr["code"].Equals("EUR"))
        {
            webcontent.InnerHtml = curr["code"] + " : " + curr["value"];
        }
    }
}
```

## Handling errors

FedexCrossBorder SDK uses conventional HTTP response failure of an API request

```csharp
try
{    
    ...
}
    // Use FedExCrossBorder's library to make request
    catch (FedExCrossBorder.Exception.HttpException e)
    {
         //  
    }
```

## Examples
Working examples of the instructions above can be found in the examples folder of the sdk.
There are two examples:
1) .Net 3.5 with WebForms (Examples)
2) .Net 4.0 with ASP.NET MVC (Examples_MVC)


## SSL / TLS compatibility issues
Fedex Cross Border API now requires that all connections use TLS 1.2. Some systems (most notably some older CentOS and RHEL versions) are capable of using TLS 1.2 but will use TLS 1.0 or 1.1 by default. In this case, you’d get an invalid_request_error with the following error message: “Fedex Cross Border no longer supports API requests made with TLS 1.0. Please initiate HTTPS connections with TLS 1.2 or later.”

The recommended is to configure your SecurityProtocolType according to your .NET version.

## Development

## Tests
Use Test Explorer to run unit tests from Visual Studio unit test projects

1. Launch your .NET application.
2. Choose Test on the Visual Studio menu, next Windows>Test Explorer
3. To run all the tests in a solution, choose Run All or Select the individual tests that you want to run, open the context menu for a selected test and then choose Run Selected Tests.

## SSL / TLS configuration option
See the “SSL / TLS compatibility issues” paragraph above for full context. If you want to ensure that your plugin can be used on all systems, you should add a configuration option to let your users choose between different values for CURLOPT_SSLVERSION: none (default), CURL_SSLVERSION_TLSv1 and CURL_SSLVERSION_TLSv1_2.