## `GeneralRequest`
### Introduction
HTTP requests in AtLAS are made using the `GeneralRequest` class. This class acts as a wrapper on [Volley](https://github.com/google/volley) and makes asynchronous HTTP requests simple and easy to create. It is important to remember that `GeneralRequest` is a singleton initialized and owned by `LoginActivity`, and that it possesses the sole RequestQueue used for all requests made by the application.

### Request Responders
Along with a URL endpoint and an optional parameter body, all requests made through `GeneralRequest` take an object implementing the interface `RequestResponder` which requires implementation of the function `onResponse(String response)`. This function defines behavior related to the response received for the HTTP request.

Implementations of the interface `RequestResponder` should be written as private nested classes. An anonymous instance of this class can then be passed into `GeneralRequest` functions to make HTTP requests.