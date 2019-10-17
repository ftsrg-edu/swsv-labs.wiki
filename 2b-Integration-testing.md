## Recommended tutorials at home before lab

[Introduction to WireMock](https://www.baeldung.com/introduction-to-wiremock)

## If you are working at home (preparation step)

If you are working on the virtual machine in the lab, all the tools are prepared and you can **skip the preparation step**.
Otherwise, if you are working on your computer you have to download and install the following:
 * git
 * PostGreSQL 9.5.14 ([Install for Windows](http://www.postgresqltutorial.com/install-postgresql/))
 * Java JDK 1.8
 * Visual Studio Code or any editor
 * Gradle
 * Postman for Windows/Linux

__Start a PostgreSQL database__

 You need to install and configure a PostgreSQL database with the following configuration:

     port: 15432
     username: postgres
     password: password
     database name: postgres

 _(In a production system you shall use more secure usernames, passwords and authorization. For this lab we can use these non-secure authentication information.)_

These predefined attributes can be found in [application.properties](https://github.com/FTSRG-VIMIMA01/lab02-integration/blob/master/src/main/resources/application.properties), in case you need to modify them.

## Technologies

![](images/integration-testing-services/postman_logo.svg)   

[Postman](https://www.getpostman.com/) makes API development faster and easier. Postman is a tool used to send requests and receive responses through a REST API, and you can use it to organize and save your API tests.

![](images/integration-testing-services/postman_request.png)

The Postman example above shows a simple HTTP GET request to a NASA API with two attributes.

![](images/integration-testing-services/wiremock.jpg)   
[WireMock](http://wiremock.org/) is a tool that can mimic the behaviour of an HTTP API and capture the HTTP requests sent to that API.
We can use it
 * when we have to implement a feature which uses an HTTP API that is not ready,
 * when we write unit tests for classes which use HTTP APIs (external dependency) or
 * when we have to write integration, API, or end-to-end tests for features which use external HTTP APIs.

![](images/integration-testing-services/rest-assured-logo-green.png)   
[REST-assured](https://github.com/rest-assured/rest-assured) is a library that gives you a DSL (domain-specific language) for firing real HTTP requests against an API and evaluating the responses you receive.

![](images/integration-testing-services/pact_logo.png)   
Contract testing is a way to ensure that services (such as an API provider and a client) can communicate with each other. [Pact](https://docs.pact.io/) is a CDC (consumer-driven contract) testing tool. This means the contract is written as part of the consumer tests. A major advantage of this pattern is that only parts of the communication that are actually used by the consumer(s) get tested.
It has a sophisticated approach of writing tests for the consumer and the provider side, gives you stubs for separate services out of the box and allows you to exchange CDC tests with other teams.

  ![](images/integration-testing-services/cdc_tests.png)

The figure above shows how contract tests ensuring that the provider and all consumers of an interface stick to the defined interface contract. With CDC tests consumers of an interface publish their requirements in the form of automated tests (_Executable tests_ written by the consumer); the providers fetch and execute these tests continuously.


## Example project
This lab is created from the article [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) written by Ham Vocke. If you don't understand something you can look first there. We made modifications so, that only going through step-by-step on the article is not enough to complete this lab exercise.

The application can store data about people (first name, last name, location of their home), and offers some REST APIs to query people data, the actual weather (using an external weather API, Dark Sky) and information about locations (using Google Places API).

Here are some useful diagram showing how the system was built up.

  ![high level](images/integration-testing-services/testService.png)

The high level structure of the microservice system

  ![internal structure](images/integration-testing-services/testArchitecture.png)

The internal structure of the microservice

The author made this project to demonstrate how to test big systems with various methods:
 * [Unit tests](https://github.com/FTSRG-VIMIMA01/lab02-integration/blob/master/src/test/java/example/ExampleControllerTest.java) for testing the Controller, where the database is mocked. (_with Mockito_)
 * A [simple integration test](https://github.com/FTSRG-VIMIMA01/lab02-integration/blob/master/src/test/java/example/person/PersonRepositoryIntegrationTest.java) that saves a Person to the database and finds it by its last name.
 * Another [integration test](https://github.com/FTSRG-VIMIMA01/lab02-integration/blob/master/src/test/java/example/weather/WeatherClientIntegrationTest.java), where external dependencies are mocked, with a fake server implementing the external Weather API. (_with WireMock_)
 * A [contract test](https://github.com/FTSRG-VIMIMA01/lab02-integration/blob/master/src/test/java/example/weather/WeatherClientConsumerTest.java), where we define our expectations for the contract (the API) between our microservice and the weather service. (_with Pact_)
 * A [bit more sophisticated integration test](https://github.com/FTSRG-VIMIMA01/lab02-integration/blob/master/src/test/java/example/ExampleProviderTest.java), where we fire HTTP request against our service, that then responds according to the state we've set up. For this we need a way to tell how to respond, for that we could use a [_pact file_](https://github.com/FTSRG-VIMIMA01/lab02-integration/blob/master/target/pacts/person_consumer-person_provider.json). We could create pact file [in this way](https://github.com/hamvocke/spring-testing-consumer/blob/master/src/test/java/PersonClientConsumerTest.java). (_with Pact_)
 * An [end-to-end test](https://github.com/FTSRG-VIMIMA01/lab02-integration/blob/master/src/test/java/example/HelloE2ERestTest.java), in order to test a broad part of the application. You test first by starting from the REST API of the application. (_with REST-assured_)

The project can be found here [https://github.com/FTSRG-VIMIMA01/lab02-integration](https://github.com/FTSRG-VIMIMA01/lab02-integration).

 The Travis CI page of the project can be found here: [https://travis-ci.com/FTSRG-VIMIMA01/lab02-integration](https://travis-ci.com/FTSRG-VIMIMA01/lab02-integration)


## Build & deploy

1. Clone the repository to your machine.   
 ```
 pwd
 git clone https://github.com/FTSRG-VIMIMA01/lab02-integration.git
  ```
  * Note: The output of pwd shows where will your repository cloned.

1. Open Visual Studio Code and add the cloned repository to the workspace.
  - File -> Add Folder to Workspace...
  - (You case use any other editor or IDE you are comfortable with.)

1. Claim a DarkSky API key (the external Weather API).
 * Sign up here [https://darksky.net/dev](https://darksky.net/dev) .
 * Get your private API key.   
 (A key like this: _a7f0fee465477b551444385b1\*\*\*\*\*\*\*_, intentionally redacted)
 * **IMPORTANT** Modify the following file: _src\main\resources\application.properties_
```
weather.api_secret=a7f0fee465477b551444385b1*******
```

1. Claim your Google Places API key from website or instructor.   
_You would need to add a credit card to your account, if this is not fit for you, then you should ask the instructor for an API key_
 * Use [Google Developers Console](https://console.developers.google.com).
 * It is easy and free, only thing you need is a Google account. [link](https://developers.google.com/maps/documentation/javascript/get-api-key#step-1-get-an-api-key)
 * Make sure, that Places API is enabled.
 ![](images/integration-testing-services/google-api-todo-1.png)
 ![](images/integration-testing-services/google-api-todo-2.png)
 * See more about Places API [here](https://developers.google.com/places/web-service/search#PlaceSearchRequests).
 * **IMPORTANT** Modify the following file: _src\main\resources\application.properties_
 ```
 places.api_secret=AIzaSyCLlLCt-Wmu9J5oDMvYR9M_***********
 ```
1. Open a terminal in the root of the project folder, build and then run tests with Gradle.
 * There are several gradle targets you can use e.g. _build_, _check_.
 ```
 ./gradlew check
 ```
 * If you need more details for the tests (e.g. test outputs) use
 ```
 ./gradlew check -i
 ```
1. Now you should deploy the aplication to your local machine from terminal.
 * Make sure you added your API key to _application.properties_ file.
 * Make sure, that the database is running, accessible on the right port.   
 See [help](http://www.postgresqltutorial.com/install-postgresql/) in _Verify the installation_ section.
 * You can use _bootRun_ gradle target to deploy the application.
 ```
 ./gradlew bootRun
 ```
 * Once you see in the log, the "ExmampleApplication started", you can use it (gradlew will not exit, and remain at 80%, but it is not a problem).
1. Try out the REST service.
 * Open Postman application. See help [here](https://medium.com/aubergine-solutions/api-testing-using-postman-323670c89f6d#b626) .
 * Create a new GET request, the URL is the following:   
 _http://localhost:8080/weather_
 * __CHECK__ Create a screenshot with the REST API response.


# Excercise I.
During the day a new feature appeared. After dinner, you drank your coffee and you are ready to develop more tests. Here is the new feature: [github-compare](https://github.com/FTSRG-VIMIMA01/lab02-integration/compare/045f2708417c5fba9e952fd4fcdf41562d06fdf4...FTSRG-VIMIMA01:master#diff-7969c96e0d94d3e23d9f8a50f67f891dR68).   
Long story short, our costumers really, really like coffee. We needed a feature to suggest to them places nearby where they can drink delicious coffee.   
Your job is to integration test this new feature:
 * firstly when the external dependency Google Places API is mocked (_with WireMock_),  
 * secondly create an end-to-end test (_use Rest-assured_).

1. Generate a response with this URL using your key. (_Use Postman_)
```
https://maps.googleapis.com/maps/api/place/nearbysearch/json?location=47.472614,19.059616&radius=10&keyword=university&key=<API_key>
```
1. Use WireMock to mock the Google server.
 * Acquire a sample response from the real google server with Postman.
 * **CHECK** Create a screenshot from the test class and the test output.
1. Use Rest-assured to perform an end-to-end test.
 * You need to find a way how to parameter this test with your API key and places API URL. Here is some documentation of [Spring Boot Testing](https://docs.spring.io/spring/docs/5.0.9.RELEASE/spring-framework-reference/testing.html#integration-testing).
 * **CHECK** Create a screenshot from the test class and test output.


# Exercise II. (optional)
 Last night one of the developers committed a feature to the Person REST API. You can see it here:      [045f270](https://github.com/FTSRG-VIMIMA01/lab02-integration/commit/045f2708417c5fba9e952fd4fcdf41562d06fdf4).
 1. Your job is to extend the CDC testing (_with Pact_) to cover this new feature.
  * You can see an example of a contract test method in the example project [here](https://martinfowler.com/articles/practical-test-pyramid.html#ContractTests).
   * You can find out more about _matching_ in the [docs](https://docs.pact.io/getting_started/matching).
 1. Run the new feature test again.
  * **CHECK** Create a screenshot from the tests, the new pact file and pact test output.
