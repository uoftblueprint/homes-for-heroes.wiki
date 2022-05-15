All unit tests are located in the Backend directory in tests. 

## Unit testing on controllers:

Unit tests to test the Express controllers are written utilizing the jest framework. The centralized idea is to mock requests and responses. The Express handlers are tested independently of the Express app instance. This is done through the use of mocked request and response objects and mock functions. 

### Usage:
* `jest.fn()` returns a new, unused mock function. A mock function can only recall information about the number of times it was called and the arguments it was called with. In other words, these unit tests do not test the actual implementation of specific functions. Instead, they test whether these mock functions are each called a certain number of times and with certain arguments, and the actual implementation of the functions are ignored.
* `getMockReq()` and `getMockRes()` are used to mock the `req` and `res` objects. Depending on the functions that are being mocked, `getMockReq` can be called either with or without additional arguments. By providing values to `getMockRes`, mock responses with provided values can be created. 
* `mockClear` and `clearMockRes`: with a single call to `mockClear`, all of the returned mock functions can be cleared.
* `jest.mock(...)` is used to automatically mock modules and test controllers without actually calling the API. After mocking the module, we want to provide a `mockResolvedValue` so we can assert the returned value and the expected value. 

### Running Unit Tests
To run unit tests, run `npm test` in the `Backend` directory. 

### Adding Unit Tests for Controllers
The following example demonstrates how to add unit tests for additional controllers. Additional files that contain unit tests must end in `test.js` and must be added in the `tests` directory.
```js
// Import the following modules used for mocking requests and responses
const { getMockReq, getMockRes } = require('@jest-mock/express');
// The unit tests test the interactions between the controller and the model. Therefore, specify the controller and model that are needed
const exampleController = require('../../../app/controllers/example.controller');
const Example = require('../../../app/models/example.model');

// Returns a new, unused mock function for each model function we want to test
jest.mock('../../../app/models/example.model', () => ({
  exampleFunction: jest.fn(), 
}));
 
const { res, next, mockClear } = getMockRes();
// Specify any mock arguments that will be passed to the mock functions
const mockArg = { mockArg: 'mockValue' };
// Testing whether errors are handled properly is also needed. 
const mockError = new Error('error');

describe('Example Controller unit tests', () => {
  beforeEach(() => {
    mockClear();
    jest.clearAllMocks();
  });
 
  // For each test, provide a brief description of its purpose
  // For each controller function, it is important to test how both successful requests and rejected requests/errors are handled.
  test('should …', async () => {
    const req = getMockReq();
    const mockResponse = {
      exampleResponse: 'example response',
    };
    // Mocks the function and provide a mockResolvedValue to allow assertion with the expected response
    Example.exampleFunction.mockResolvedValue(mockResponse);
    await exampleController.exampleControllerFunction(req, res, next);
    // Examples of the possible types of assertions: 
    // Note: the values passed to toHaveBeenCalledTimes(...) should be determined based on the actual implementation of the functions
    expect(Example.exampleFunction).toHaveBeenCalledTimes(1); // e.x: suppose the mock function is expected to be called once
    expect(res.send).toHaveBeenCalledTimes(1); // e.x: suppose res.send in the controller function is expected to be called once
  });
 
  test('should give an error when …', async () => {
    // getMockReq() can also be called with additional arguments
    const req = getMockReq();
    // Instead of providing a mockResolvedValue, mock a rejected value with a mock error
    Example.exampleFunction.mockRejectedValue(mockError);
    await exampleController.exampleControllerFunction(req, res, next);
    expect(next).toHaveBeenCalledWith(mockError);
    // Examples of the possible types of assertions: 
    // Note: the values passed to toHaveBeenCalledTimes(...) should be determined based on the actual implementation of the functions
    expect(res.send).toHaveBeenCalledTimes(0); // e.x: suppose res.send() should never be called if the request is rejected
  });
});
```