Welcome to the TestAutomation.DEMO wiki!

#About the solution
To achieve maintainability, extensibility and code separation, TestAutomation.DEMO has 4 projects 

## Web.Test 
this project contains all the feature files written in Gherkin's Given, When and Then format. 
  * App.config holds information about Application Under Test ( key="AUT.URL" value="http://www.qaworks.com/").
  * Specflow's step assembly is configured to include TestAutomation.QAWorks.Web.Steps project so that Web.Test project can use step bindings from web.steps project.
  * Specflow's trace is set to traceTimings="true" and minTracedDuration="0:0:0.1" which means any step which takes more than 1 ms will be recorded in the output.
  * RegexAttribute is used as default stepDefinitionSkeletonStyle.
  * @Chrome or @Firefox tag should be mentioned at the feature or scenario level to control which driver should be initiated. DuplicateWebDriverInstanceTypeException will be thrown if more than one browser tag is mentioned.

## Web.Steps
this project contains all Specflow Step Bindings and Hooks. Methods to resolve appSettings
  * Specflow's advanced options BoDi.IObjectContainer is used to handle context injection and passed as constructor to binding class in order to resolve dependencies.
  * ScenarioContext.Current is deliberately avoided to assist parallel test execution.
  * Some of the Binding classes are derived from TechTalk.SpecFlow.Steps to invoke steps from step definitions and to make scenarios shorter and more declarative.

##Web.Pages
this project contains all the page objects of the Application Under Test.
  * OpenQA.Selenium.Support.PageObjects is used to find element using FindsByAttribute.
  * PageFactory's InitElements is called and Driver is assigned from abstract base class to avoid code duplication.
  * WaitUntilDocIsReady is called from base class constructor which would wait until default timeout in seconds for the current document readyState to be completed for every new page initialisation.
  * Page Navigation is handled by returning an initiated instance of an expected page.

##Web.Drivers
this project is the heart of the solution containing customised driver classes to support multiple browser test execution
  * IQAWebDriver interface is defined, which contains RemoteWebDriver indexers and signatures of the methods.
  * QAWebDriver abstract base class is derived from the interface which implements all the methods.
  * ChromeQAWebDriver, FirefoxQAWebDriver, IeQAWebDriver and PhantomJSQAWebDriver sealed class are derived from abstract base class and has driver specific options.
  * WebDriverInstanceType Enum, DuplicateWebDriverInstanceTypeException and WebElementExtension are defined in this project.