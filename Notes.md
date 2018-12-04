# XUnit notes


XUnit is the default framework of .net core

***


Basic Test Setup:

    using System; 
    using Xunit;

      namespace Calculations.Tests  {     
        public class CalculatorTest
        {         
            [Fact]         
            public void TestAdd()          
            {          
                ...
            }     
        }} 

***

Add [Fact] voids


Known issues:

> Solve for the missing "main" error:

> All you have to do is select the project in solution explorer. Right click select properties from bottom
> Then on Application tab on top look for "Output type" underneath of which there is dropdown with option "Console .." change it to "Class Library"


***

### Jenkins Notes

Notes for running XUnit unit tests on jenkins:

to run these unit tests you have to install the console runner:

Using nuget install in your tests project:
xunit.runner.console

Then run command:

    $ dotnet test

The output:

    Build started, please wait...
    Build completed.

    Test run for /..xxx.../ Calculations.Tests.dll(.NETCoreApp,Version=v2.1)
    Microsoft (R) Test Execution Command Line Tool Version 15.8.0
    Copyright (c) Microsoft Corporation.  All rights reserved.

    Starting test execution, please wait...

    Total tests: 2. Passed: 2. Failed: 0. Skipped: 0.
    Test Run Successful.
    Test execution time: 3.6141 Seconds


***

### Structure of unit tests:

1. Arrange
1. Act
1. Assert


***

### Naming convention for tests

When naming your test methods in your test classes:

    Method_ThePredicateWhatValuesOrCircumstance_ReturnsX

eg

    Add_GivenTwoValues_ReturnsInt()

***

### Assertion notes

Asserting Collections

    Assert.All(nums, n => Assert.NotEqual(0, n));

Range

Assert for within a range:

    Assert.Range(value, low, high);

eg

    var value = 5;
    Assert.Range(value, 0, 10);

 Exceptions:

    var customer = new Customer();
    Assert.Throws<ExceptionType>(() => customer.GetOrderByName);

Asserting object Types:

Check an object is the right object type with Assert.IsType<XType>(obj);

You can also assign the result to a variable and do further asserts

eg

    var cust = new CreateCustomer(101);
    var loyalCustomerInst = Assert.IsType<LoyalCustomer>(cust);
    Assert.Equals(10, loyalCustomerInst.discount);

***

### Traits

Grouping tests using [Trait(...)] attribute - works best on pc, not so much on mac

2 args: name, value

trait name - normally set to "Category"

then you add a value - what category? eg "Fibo" All tests in Fibo group will have that same trait attribute.

### Fixtures:

This works on mac.

Fixtures equivalent to setup steps globally. Can help with performance. Instead of creating a new class each time you can use fixtures to create a reusable instance of a class. When you have hundreds of tests running, this could help performance on running those tests.

At top of test namespace create a fixture class:

eg

    namespace Calculation.Tests
    {
	public class CalculatorFixture
	{
		public Calculator Calc => new Calculator();
	}
	... 
    }


Then implement the IClassFixture interface:

eg:

    ...
	public class CalculatorTest : IClassFixture<CalculatorFixture>
	{
		...

Then inject (dependency injection) the fixture into test methods:

eg:

    namespace Calculation.Tests
    {
	public class CalculatorFixture
	{
		public Calculator Calc => new Calculator();
	}
	public class CalculatorTest : IClassFixture<CalculatorFixture>
	{
		... other props ....
		private readonly CalculatorFixture _calculatorFixture;

		public CalculatorTest(CalculatorFixture calculatorFixture)
		{
			_calculatorFixture = calculatorFixture;
			...	
		}
	}
    }

Then instead of creating a new Calculator() class everywhere you use new _calculatorFixture.Calc

Adding disposable to Fixtures. 

This is part of the teardown process. Dispose of stuff after the tests are done.

eg

    namespace Calculation.Tests
    {
	public class CalculatorFixture : IDisposable
	{
		public Calculator Calc => new Calculator();

		public void Dispose()
		{
			...
			// Clean
			...
		}

	}
	... 
    }



Collections:

Be able to share between classes.

    [Collection["Customer"]] -> above test classes
 
Then create a CollectionDefinition

    [CollectionDefinition("Customer")] -> above a new class which is like a glue between the Fixture class and the Collections

eg

    namespace XXX
    {
	public class CustomerFixture : IDisposable
	{
		public Customer cust => new Customer();

		public void Dispose()
		{
			...
			// Clean
			...
		}
	}
    }

    namespace XXX
    {
	[CollectionDefinition("Customer")]
	public class CustomerFixtureCollection: ICollectionFixture<CustomerFixture>
	{
		
	}
    }

Then your test classes:

    namespace XXX
    {
	[Collection("Customer")]
	public class CustomerTests
	{
		private readonly CustomerFixture _customerFixture;

		// constructor
		public CustomerTests(CustomerFixture customerFixture)
		{
			_customerFixture = customerFixture;
		}
		[Fact]
		public void SomeMethod()
		{
			var customer = _cusrtomerFixture.cust;
			...
		}
		...
	}
    } 


XUnit runs tests parrellel, unless they have been set up with the collection.

All test files are run in parallel. Helps improve performance of tests that need to run.

Collections are executed a sequential way.

***

Data driven tests:

One test pass multiple data and test results

Using [Theory]
&
Using InlineData

eg

    [Theory]
    [InlineData(1, true)]
    [InlineData(2, false)]
    public void IsOdd_TestOddOrEven(int value, bool expected)
    {
	var calc = new Calculations();
	var result = calc.IsOdd(value);
	Assert.Equal(expected, result);
    }

Sharing data over multiple tests

Using a static class to share data across multipls tests

eg

    public static class TestDataShare
    {
	public static IEnumerable<object[]> IsOddOrEvenData {
		get {
			yield return new object[] {1, true};
			yield return new object[] { 200, false };
		}
	}
    }

Using Theory
&
Using MemberData 
to share data

Then in your tests you use MemberData

eg

    public class CalculationsTests
    {
	[Theory]
	[MemberData(nameof(TestDataShare.IsOddOrEvenData), MemberType = typeof(TestDataShare))]
	public void IsOdd_TestOddAndEven(int value, bool expected)
	{
		var calc = new Calculations();
		var result = calc.IsOdd(value);
		Assert.True(expected);
	}
    }

External data source

You can store data in a text file and pull in that data to use in your tests. 

If data were in this format:

    value, result
    value, result
    value, result
    etc, etc

eg

    public static class TestDataShare
    {
	public static IEnumerable<object[]> IsOddOrEvenExternalData {
		var allLines = System.IO.File.ReadAllLines("filename_rel_path.txt");
		return allLines.Select(x => {
			var lineSplit = x.Split(",");
			return new object[] { int.Parse(lineSplit[0]), bool.Parse(lineSplit[1]) };
		});
	}
    }

Then to use the data you just use the variable name you created:

Eg

    public class CalculationsTests
    {
	[Theory]
	[MemberData(nameof(TestDataShare.IsOddOrEvenExternalData), MemberType = typeof(TestDataShare))]
	public void IsOdd_TestOddAndEven(int value, bool expected)
	{
		var calc = new Calculations();
		var result = calc.IsOdd(value);
		Assert.True(expected);
	}
    }


Custom Attributes:

Write your own custom attributes for tests and test data:

***

Free course on udemy for moq:

https://www.udemy.com/moq-framework

***

## Mocking

### Using Moq

#### Create a mock object

[Add code]

Mock a method, and have it return a certain value:

Eg GetEmployeeSalary (it's a side effect inside the method, mock it to control the side effect and test based on it's results)

#### Called x amount of times

[ Add code ]

Mocking actual data and passing it through in a test:

This is the method being tested against, also testing amount of times called:

This is the test:

[ Add code]

Testing based on values passed:

Email validation example:

[Add code]

Implementation on model:

￼[Add code]

Testing that we get the right email address response back when the x.IsValidEmail method returns true.

Test:
￼
[Add code]
￼

This is testing that the correct parameter value is being passed into the x.IsValidEmail method. 

Doesn't test result, but rather tests the call with. Eg .HasBeenCalledWith(emailVal);


***

Testing with get & set on properties.

Moq with Get and Set:

    moqObj.VerifySet();
     moqObj.VerifyGet();

eg

    moqObj.VerifySet(x => x.GratuityEligibleCount = It.IsAny<int>());
    moqObj.VerifyGet(x => x.GratuityEligibleCount);

***

Stubbing properties with moq

    .SetupProperty()
    moqObj.SetupProperty();

eg

    moqObj.SetupProperty(obj => obj.propValue, 3);


Alternatively you can use this:

    moqObj.SetupAllProperties()
    moqObj.Object.propValue = 3;

Using moq.SetupAllProperties() allows you to not setup the values using =


***


Strict vs loose mocks:

Make mocks strict: 

    var moqObj = new Mock<IEmpPersonalDetails>(MockBehaviour.Strict);

Strict mode requires explicit setup steps.

Before strict mode:
￼
[Add code]

After strict mode:
￼
[Add code]


***


### DbContext

Mock the DB Context:

**Note: You have to install "Microsoft.EntityFrameworkCore.InMemory" via nugget to use "UseInMemoryDatabase".**

    public void ShouldReturnAllCustomers()
    {

	var options = new DbContextOptionsBuilder<NorthwindContexts>()
				.UseInMemoryDatabase(databaseName: "Northwind")
				.Options;

	var context = new NorthwindContext(options);

	Seed(context);

	var query = new GetCustomersQuery(context);

	var result = query.Execute();

	Assert.Equal(6, result.Count);
    }

    private void Seed(NorthWindContext context)
    {
	var customer = new[]
	{
		new Customer { Name = "Jerry Smith" },
		new Customer { Name = "Jerry Smith" },
		new Customer { Name = "Jerry Smith" },
		new Customer { Name = "Jerry Smith" },
		new Customer { Name = "Jerry Smith" },
		new Customer { Name = "Jerry Smith" }
	};

	context.Customers.AddRange(customer);
	context.SaveChanges();
    }


***


HTTP Testing Notes

Create a Handler Interface, eg:

    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    namespace HTTPRequests
    {
        public interface IHttpClientHandler
        {
            HttpResponseMessage Get(string url);
            HttpResponseMessage Post(string url, HttpContent content);
            Task<HttpResponseMessage> GetAsync(string url);
            Task<HttpResponseMessage> PostAsync(string url, HttpContent content);
        }
    }

Create a Handler for the requests, eg:

    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    namespace HTTPRequests
    {
        public class HttpClientHandler : IHttpClientHandler
        {
            private HttpClient _client = new HttpClient();

            public HttpResponseMessage Get(string url)
            {
                return GetAsync(url).Result;
            }

            public async Task<HttpResponseMessage> GetAsync(string url)
            {
                return await _client.GetAsync(url);
            }

            public HttpResponseMessage Post(string url, HttpContent content)
            {
                return PostAsync(url, content).Result;
            }

            public async Task<HttpResponseMessage> PostAsync(string url, HttpContent content)
            {
                return await _client.PostAsync(url, content);
            }
        }
    }

Then you can use Dependency Injection to loosely couple the HttpClient from the Requests you want to make, eg:

    using System;
    using System.Collections.Generic;
    using System.Net.Http;
    using System.Threading.Tasks;
    using Newtonsoft.Json;

    namespace HTTPRequests
    {
        public class Requests
        {
            private readonly IHttpClientHandler _httpClient;

            public Requests(IHttpClientHandler httpClient) {
                _httpClient = httpClient;
            }

            /* 
            * It's good practice to keep these requests asynchronous. .NET uses * async/await just like ES2017. 
            */
            public async Task<string> GetData(string baseUrl)
            {
                //The 'using' will help to prevent memory leaks
                //Create a new instance of HttpClient
                IHttpClientHandler client = _httpClient;

                //Setting up the response...         
                using (HttpResponseMessage res = await client.GetAsync(baseUrl))
                try
                {
                    Console.WriteLine("Starting here before expection");
                    using (HttpContent content = res.Content)
                    {
                        string data = await content.ReadAsStringAsync();
                        if (data != null)
                        {
                            Console.WriteLine(data);
                            return data;
                        }
                        else
                        {
                            Console.WriteLine("no data");
                            return "err no data";
                        }
                    }
                }
                catch (Exception e)
                {
                    return "err no content";
                }
            }

            public async Task<List<TodoModel>> GetTodosByUserId(string url, int userId)
            {
                //The 'using' will help to prevent memory leaks
                //Create a new instance of HttpClient

                var task = GetData(url);

                List<TodoModel> todos = null;
                await task.ContinueWith((jsonString) =>
                  {
                      todos = JsonConvert.DeserializeObject<List<TodoModel>>(jsonString.Result);
                      todos = todos.FindAll(x => x.userId == userId);
                  });
                return todos;
            }
        }
     }

You can call that in your main program code:

    using System;
    using System.Collections.Generic;
    using System.Net.Http;

    namespace HTTPRequests
    {
        class Program
        {
            static void Main(string[] args)
            {

                Requests req = new Requests(new HttpClientHandler());
                string todoItem = req.GetData("https://jsonplaceholder.typicode.com/todos/1").Result;
                Console.WriteLine(todoItem);
                List<TodoModel> todos = req.GetTodosByUserId("https://jsonplaceholder.typicode.com/todos", 1).Result;
                Console.WriteLine("list of todos");

                foreach (TodoModel todo in todos) {
                    Console.WriteLine(todo.title);
                }

                Console.ReadLine();
                Console.ReadKey();
            }
        }
    }

Then your tests:

        using System;
        using System.Net;
        using System.Net.Http;
        using System.Threading.Tasks;
        using HTTPRequests;
        using Moq;
        using Xunit;
        using Newtonsoft.Json;

        namespace HTTPRequestsTests
        {

            public class RequestsTests //: IClassFixture<RequestsTestsFixture>
            {
                [Fact]
                public void GetData_CheckGetAsyncIsCalled()
                {
                    // Arrange/Setup
                    //var moqRes = new Mock<HttpResponseMessage>();
                    var moqHttp = new Mock<HTTPRequests.IHttpClientHandler>();
                    moqHttp.Setup(HttpHandler => HttpHandler.GetAsync(It.IsAny<string>()))
                        .Returns(() => Task.FromResult(new HttpResponseMessage(HttpStatusCode.OK)));
                    var req = new Requests(moqHttp.Object);
                    var url = "testurl";

                    // Act
                    var todo = req.GetData(url);

                    // Assert
                    moqHttp.Verify(moqHttpInst => moqHttpInst.GetAsync(It.IsAny<string>()), Times.Exactly(1));
                }

                [Fact]
                public void GetData_CheckGetAsyncIsCalled_EmptyContent()
                {
                    // Arrange/Setup
                    var response = new HttpResponseMessage( HttpStatusCode.OK );
                    var moqHttp = new Mock<HTTPRequests.IHttpClientHandler>();
                    moqHttp.Setup(HttpHandler => HttpHandler.GetAsync(It.IsAny<string>()))
                        .Returns(() => Task.FromResult(response) );
                    var req = new Requests(moqHttp.Object);
                    var url = "testurl";

                    // Act
                    var todo = req.GetData(url);
                    Console.WriteLine("Ending here after expection");

                    // Assert
                    Assert.True(todo.IsCompleted);

                }

                [Fact]
                public void GetData_CheckGetAsyncIsCalled_ReturnsString()
                {
                    // Arrange/Setup

                    // Content = new StringContent(SerializedString, System.Text.Encoding.UTF8, "application/json")
                    var response = new HttpResponseMessage(HttpStatusCode.OK) { Content = new StringContent("Content here 123") };
                    var moqHttp = new Mock<HTTPRequests.IHttpClientHandler>();
                    moqHttp.Setup(HttpHandler => HttpHandler.GetAsync(It.IsAny<string>()))
                        .Returns(() => Task.FromResult(response));
                    var req = new Requests(moqHttp.Object);
                    var url = "testurl";

                    // Act
                    var todo = req.GetData(url);
                    Console.WriteLine(todo.Result);

                    // 
                    Assert.Equal("Content here 123", todo.Result);
                }

                [Fact]
                public void GetData_CheckGetAsyncIsCalled_ReturnsJSON()
                {
                    // Arrange/Setup
                    var mockJson = "{\"GroupId\":1,\"Samples\":[{\"SampleId\":1},{\"SampleId\":2}]}";
                    var JSONContent = new StringContent(mockJson, System.Text.Encoding.UTF8, "application/json");
                    var response = new HttpResponseMessage(HttpStatusCode.OK) { Content = JSONContent };
                    var moqHttp = new Mock<HTTPRequests.IHttpClientHandler>();
                    moqHttp.Setup(HttpHandler => HttpHandler.GetAsync(It.IsAny<string>()))
                        .Returns(() => Task.FromResult(response));
                    var req = new Requests(moqHttp.Object);
                    var url = "testurl";

                    // Act
                    var todo = req.GetData(url);
                    Console.WriteLine(todo.Result);

                    // Assert
                    Assert.Equal(mockJson, todo.Result);
                }
            }
        }
















