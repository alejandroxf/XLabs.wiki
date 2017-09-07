## Summary

Built to evolve, with the cutting edge web technology. Uses REST API to our backend, and it is fully integrated with our new Checkout API, that will be launch soon.
We rely on strong and accepted technology in the Internet Industry.

## Requirements
This SDK requires Visual Studio 2013 for Universal Windows Apps, or Visual Studio 2017 with the Universal Windows Platform development workload. If you already have Visual Studio installed, you can run the installer again to add the UWP tools.

## Manual Installation
You can download the SDK for a manual installation. Then, to use the bindings, include the autoload.php file.

    using FedExCrossBorder;

[DONWLOAD .NET SDK](https://partnertools.crossborder.fedex.com/ppay_dashboard/download/fedexcrossborder-sdk-php.tar.gz?v0.1.23)


### Getting Started
**1. Get Credentials**

You must create your access credentials here Sample:
Open your app.config and add your credentials.

What things you need to install the software and how to install them

```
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

```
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
```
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

3. Add the Widget to HTML

You can add the widget content and the widget container to your HTML structure. Sample:
```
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


4. Launch code

Add fcb_web_app class to any HTML component to launch Widget. Sample launch code:

```
<asp:Button 
        ID="btnPSCheckout"
        runat="server"
        OnClick="btnPSCheckout_Click"
        Text="Proceed to Secure Checkout"
        Class="btn btn-success fcb_web_app"/>
```


### Geolocation
Geolocation provides access to the location of the device. This allows Merchants to offer customized results based on the user's location.

Sample

```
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
A step by step series of examples that tell you have to get a development env running

Say what the step will be

```
Give the example
```

And repeat

```
until finished
```

End with an example of getting some data out of the system or using it for a little demo

## Running the tests

Explain how to run the automated tests for this system

### Break down into end to end tests

Explain what these tests test and why

```
Give an example
```

### And coding style tests

Explain what these tests test and why

```
Give an example
```

## Deployment

Add additional notes about how to deploy this on a live system

## Built With

* [Dropwizard](http://www.dropwizard.io/1.0.2/docs/) - The web framework used
* [Maven](https://maven.apache.org/) - Dependency Management
* [ROME](https://rometools.github.io/rome/) - Used to generate RSS Feeds

## Contributing

Please read [CONTRIBUTING.md](https://gist.github.com/PurpleBooth/b24679402957c63ec426) for details on our code of conduct, and the process for submitting pull requests to us.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/your/project/tags). 

## Authors

* **Billie Thompson** - *Initial work* - [PurpleBooth](https://github.com/PurpleBooth)

See also the list of [contributors](https://github.com/your/project/contributors) who participated in this project.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments

* Hat tip to anyone who's code was used
* Inspiration
* etc

