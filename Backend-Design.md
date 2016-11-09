# Backend Design
I will use definition of protobuf to describe APIs.

## Web Backend
Web backend provides RESTful JSON/HTTP APIs for the frontend. It has multiple modules to offer collections of APIs with different functionality.

### API design

#### login `/api/v1.0/login`
* Init
```
message LoginInitSent {
  
}

message LoginInitResponse {
  required bytes salt = 1;
  // If captcha needed.
  required bool captcha = 2;
}
```

* Validate
```
message LoginValidationSent {
  required string username = 1;
  // key is generated from password hashed with salt 
  required bytes key = 2;
  optional string captcha = 3;
}

message LoginValidationResponse {
  enum Result {
    SUCCESS = 0;
    NO_USER = 1;
    WRONG_PASSWORD = 2;
    WRONG_CAPTCHA = 3;
  }

  required Result result = 1;
  optional string hint = 2;
}
```

#### list problems
* List problems
```
message ListProblemsSent {
  
}

message ListProblemsResponse {
  message PerLine {
    optional int32 id = 1;
    optional string title = 2;
    
  }
}
```