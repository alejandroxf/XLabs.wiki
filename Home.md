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
### Installing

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

