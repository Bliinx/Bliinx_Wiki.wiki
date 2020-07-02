# Unit test considerations
## Naming convention
Include "should" and "when" as part of the test name, so, it's clear what is the expectation and which are the conditions

Format should be "should + expecting + when + condition"
## Test structure
split code in three sections if possible:
* Arrange: setup preconditions
* Act: execute cide that want ti be tests
* Assert: verify expectations

### Example
```
it('should return the user is authenticated whem they are authenticades', () => {
    // Arrange
    const service = new AuthService()

    // Act
    const isAuthentificather = service.isAuthentificated()

    // Assert
    expect(isAuthentificated).toEqual(true)
});
```
## About TestBed
TestBed is the main API provided by angular in order to write unit test.
Check angular documentation [here](https://angular.io/api/core/testing/TestBed#description)

However, TestBed has some performance issue. To avoid that:

* Use [ng-bullet](https://www.npmjs.com/package/ng-bullet) to test components

* Do not use TestBed in order to test Service. Use dependency injection instead.

```
it('should expectation when condition', () => {
    // Arrange
    const expected = {}
    const dependencyMock = {}
    const service = new Service(dependencyMock);

    // Act
    const result = service.doSomething();

    // Assert
    expect(result).toEqual(expected)
})
```

## Mocks
Use jasmine to create Mocks.

### Validations

When a mock is created, it has to be validated. It's important to validate state and behavior.
It means, we have to validate the value it returns, but also, it's important to validate:
* which method was invoked
* How many times
* Which parameters were sent

The more validations added, stronger is the test.

### Example

```
it('should return data when method invoked', () => {
    // Arrange
    const mockData = {};
    httpClientSpy = {
        get: jasmine.createSpy('get').and.returnValue(Observable.of(mockData)),
    };
    service = new Service(<HttpClient><unknow>httpClientSpy);

    // Act
    const response = await service.getData().toPromise();
    
    // Assert
    expect(response).toEqual(workspacesMock);
})
```

## Mock of HttpClient

The test above is very weak. If the endpoint in the implementation is changed, the tests is still green but maybe the application is broken.
To do this test stronger, add more validations like this
```
expect(httpClientSpy.get).toHaveBeenCalledTimes(1);
expect(httpClientSpy.get).toHaveBeenCalledWith("endpoint");
```
It's important to validate all the information required to the app in order to work properly
if it applies, http-headers, payload, endpoint, etc should be validate also

In addition, if a mock is required as a dependency for a service (for instance) but this mock should be used while
invoking an specific method in the service, the test should make sure that mock is not invoked like this

```
expect(httpClientSpy.put).toHaveBeenCalledTimes(0)
```

## Mock of EndppointService

In case you need to test one service using the EndpointService you can use the following strategy
```
endpointServiceMock = jasmine.createSpyObj('EndpointService', ['getFullEndpoint']);
endpointServiceMock.getFullEndpoint.and.callFake((endpoint) => endpoint)
```

For endpoint validation you need to check httpClientMock have been called with the correct endpoint and parameters, like this:

```
expect(httpClientMock.get).toHaveBeenCalledWith(endpoint, { params })
```

### Some extra considerations

* Use .toHaveBeenCalledTimes(x) instead of (.call.count()).toEqual(x)
* Do not use .toHaveBeenCalled() Make sure to validate how many times it was called
* Use .toHaveBeenCalledWith(params) instead of (.calls.argsFor(0)).toEqual(params)

## Environment variables

In some scenarios, it is required to test some functionality which access to environment variables.
To change those variables, just import it at the beginning of the test and replace it like this

```
import { environment } from '@env/environment'

it('should initialize login when iam is properly loaded', (done) => {
    // Arrange
    environment.setting = 'new mock value';
    const service = new Service();

    // Act
    const result = service.doSomethings();

    // Assert
    expect(result).toEqual(environment.setting)
})
```

Please, analyze the test and identify, the best strategy for this. If there are more than one test that uses environment variables and all of them expect the same behavior, the settings could be made on the beforeEach section.
However, if there is more than one test that expect different behavior, it is required to modify the value in every test.

### Async test

When async functionality needs to be tested, the recommendatrion is tu use the async/await pattern instead of the jasmine done() method.
Take a look at this example:

```
it('should return name when getName is called' async () => {
    // Arrange
    ...
    const expectedName = 'tokenName'
    const service = new AuthService(identityProviderFactory);
    await service.init()

    // Act
    const name = service.getName();

    // Assert
    expect(name).toEqual('tokenName');
})