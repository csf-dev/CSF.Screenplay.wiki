Screenplay is available for download via **the NuGet package manager**.

## Desirable to all
All developers should install the following two packages.  They represent the core of the Screenplay library.  Note that *Screenplay is not usable without a testing framework integration* (below).

* [CSF.Screenplay](https://www.nuget.org/packages/CSF.Screenplay/)
* [CSF.Screenplay.Reporting](https://www.nuget.org/packages/CSF.Screenplay.Reporting/)

## Integrations for testing frameworks
Depending upon which testing framework you wish to use, you will need to install **one** (but not both) of the following two packages, for either the [NUnit integration] or the [SpecFlow integration].

* [CSF.Screenplay.NUnit](https://www.nuget.org/packages/CSF.Screenplay.NUnit/)
* [CSF.Screenplay.SpecFlow](https://www.nuget.org/packages/CSF.Screenplay.SpecFlow/)

[NUnit integration]: NUnitIntegration
[SpecFlow integration]: SpecFlowIntegration

## Optional packages
These packages are useful for specific circumstances.

### Creating HTML reports
The package [CSF.Screenplay.Reporting.JsonToHtml](https://www.nuget.org/packages/CSF.Screenplay.Reporting.JsonToHtml/) is a small command-line conversion application which converts JSON reports (written by the Screenplay core reporting library) into an HTML format.

### Testing JSON/REST APIs
The package [CSF.Screenplay.WebApis](https://www.nuget.org/packages/CSF.Screenplay.WebApis/) provides an ability as well as tasks, actions and questions for the testing of JSON web APIs.

### Testing web applications with Selenium
The package [CSF.Screenplay.Selenium](https://www.nuget.org/packages/CSF.Screenplay.Selenium/) provides an ability as well as many tasks, actions and questions for the testing of web applications with a Selenium Web Driver.
