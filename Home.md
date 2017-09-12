## Summary
Built to evolve, with the cutting edge web technology. Uses REST API to our backend, and it is fully integrated with our new Checkout API, that will be launch soon.
We rely on strong and accepted technology in the Internet Industry.

## Prerequisites
.NET 3.5 or later

## Requirements

This SDK requires Visual Studio 2013 for Universal Windows Apps, or Visual Studio 2017 with the Universal Windows Platform development workload. If you already have Visual Studio installed, you can run the installer again to add the UWP tools.

## Manual Installation

You can download the SDK for a manual installation. Then, to use the bindings, include the autoload.php file.

```csharp
using FedExCrossBorder;
```
[DONWLOAD .NET SDK](https://partnertools.crossborder.fedex.com/ppay_dashboard/download/fedexcrossborder-sdk-php.tar.gz?v0.1.23)


## Getting Started
**1. Get Credentials**

You must create your access credentials here Sample:
Open your app.config and add your credentials.

What things you need to install the software and how to install them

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

Create a main file.

```csharp
using System.Configuration;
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

Sample code:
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
                Name = "Test product",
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

            webcontent.InnerHtml = widget;
```

**3. Add the Widget to HTML**

You can add the widget content and the widget container to your HTML structure. Sample:
```html
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
    ...
    <div id="widget-fastbox-app-container" >
        <div id="webcontent" runat="server">
        </div>
    </div>
    ...
    </div>
    </form>
</body>
</html>		
```


**4. Launch code**

Add fcb_web_app class to any HTML component to launch Widget. Sample launch code:

```csharp
<asp:Button 
        ID="btnPSCheckout"
        runat="server"
        OnClick="btnPSCheckout_Click"
        Text="Proceed to Secure Checkout"
        Class="btn btn-success fcb_web_app"/>
```


## Geolocation
Geolocation provides access to the location of the device. This allows Merchants to offer customized results based on the user's location.

Sample

```csharp
using FedExCrossBorder.Auth;
using FedExCrossBorder.Adapter;
using FedExCrossBorder.Geolocation;
using FedExCrossBorder.Geolocation.Entity;
using System.Configuration;
            
    public void getCountry()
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

            webcontent.InnerHtml = geo.CountryCode + "<br/>" + geo.CountryName +  "<br/>" + geo.CountryCurrency;
        }
```


## Currency
Fedex Cross Border API now includes a Currency function, to show the currency for each country. 

Sample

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

## Examples

Working examples of the instructions above can be found in the examples folder of the sdk.


## SSL / TLS compatibility issues
Fedex Cross Border API now requires that all connections use TLS 1.2. Some systems (most notably some older CentOS and RHEL versions) are capable of using TLS 1.2 but will use TLS 1.0 or 1.1 by default. In this case, you’d get an invalid_request_error with the following error message: “Fedex Cross Border no longer supports API requests made with TLS 1.0. Please initiate HTTPS connections with TLS 1.2 or later.”

The recommended course of action is to upgrade your cURL and OpenSSL packages so that TLS 1.2 is used by default, but if that is not possible, you might be able to solve the issue by setting the CURLOPT_SSLVERSION option to either CURL_SSLVERSION_TLSv1 or CURL_SSLVERSION_TLSv1_2.


## Development

## Tests


## SSL / TLS configuration option
See the “SSL / TLS compatibility issues” paragraph above for full context. If you want to ensure that your plugin can be used on all systems, you should add a configuration option to let your users choose between different values for CURLOPT_SSLVERSION: none (default), CURL_SSLVERSION_TLSv1 and CURL_SSLVERSION_TLSv1_2.