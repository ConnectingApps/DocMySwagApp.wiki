Welcome to the DocMySwagApp wiki!
This wiki is an addition to our README. It is written to be used by software developers as technical documentation to describe the design and architecture of the tool.

# Table of Contents
[Solution File](solution-file)
  - [ApiModel](#apimodel)
  - [DocMySwagApp](#docmyswagapp)
  - [HtmlGeneration](#htmlgeneration)
  - [SharedTestCode](#sharedtestcode)

[Document Generation](#documentgeneration)

[Automated Testing](#automated-testing)

## ApiModel
The api model is a project to describe and create the logical model. The description is done by **SwaggerModel** and the creation based on the XML root element is done by **SwaggerXmlReader**. Moreover, it contains the **IDocumentGenerator**. This interface needs to be used to let a class inherit from by all projects that create a document in a certain format.
The code is unit tested in ApiModel.UnitTest .

## DocMySwagApp
This the console application it self that uses the other projects to create the output document. The parsing of the commandline arguments is done by the **CommandLineArgumentReader**.
The code is unit tested in DocMySwagApp.UnitTest. There is also a full integration test project  **DocMySwagApp.IntegrationTest** .

## HtmlGeneration
This project is responsible for creating an html document based on the **ApiModel**. Therefore, it uses the SwaggerModel as. Logically, it contains a class that inherits from **IDocumentGenerator**. Unit testing is done by HtmlGeneration.UnitTest .

## SharedTestCode
Useful boilerplate code for testing projects. This is a shared project so not compiled itself.

# Document Generation

# Automated Testing
