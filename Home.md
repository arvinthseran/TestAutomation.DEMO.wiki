Welcome to the TestAutomation.DEMO wiki!

#About the solution
To achieve maintainability, extendibility and code separation, TestAutomation.DEMO has 4 projects 

## Web.Test 
this project contains all the feature file written in Gherkin Given, When and Then format. 
  * App.config holds information about Application Under Test ( key="AUT.URL" value="http://www.qaworks.com/")
  * Specflow step Assembly is configured to include TestAutomation.QAWorks.Web.Steps project so that this project can use step binding from web.steps project
  * Specflow trace is set to traceTimings="true" and minTracedDuration="0:0:0.1" which means any step which takes more than 1 ms will be recorded in the output.
  * RegexAttribute is used as default stepDefinitionSkeletonStyle
  * Include tag @Chrome or @Firefox at the feature or scenario level to control which driver should be initiated. DuplicateWebDriverInstanceTypeException will be thrown if more than one browser tag is mentioned.

## Web.Steps
this project contains all Specflow Step Bindings, Hooks and methods to resolve appSettings
  * Specflow's advanced options BoDi.IObjectContainer is used to handle context injection and passed as constructor to binding class to resolve dependencies.
  * ScenarioContext.Current is deliberately avoided to assist parallel test execution
  * Some of the Binding class are derived from TechTalk.SpecFlow.Steps to invoke steps from step definitions and to make scenarios shorter and more declarative

##Web.Pages
this project contains all the page objects of the Application Under Test
  * OpenQA.Selenium.Support.PageObjects is used to find element using FindsByAttribute 
  * PageFactory's InitElements is called and Driver is assigned from abstract Base class to avoid code duplication 
  * WaitUntilDocIsReady is called from Base class constructor which would wait until default timeout in seconds for the current document readyState to be completed for every new page initialization.

##Web.Drivers
this project is the heart of the solution containing customized driver classes to support multiple browser test execution
  * IQAWebDriver Interface is defined which contains RemoteWebDriver indexers and signatures of the methods
  * QAWebDriver abstract base class derived from the interface which implements all the methods.
  * ChromeQAWebDriver, FirefoxQAWebDriver, IeQAWebDriver and PhantomJSQAWebDriver sealed class are derived from abstract base class and has driver specific options.
  * WebDriverInstanceType Enum, DuplicateWebDriverInstanceTypeException and WebElementExtension are defined in this project.