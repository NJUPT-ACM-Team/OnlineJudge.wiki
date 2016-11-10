# Backend Design
I will use definition of protobuf to describe APIs.

## Web Backend
Web backend provides RESTful JSON/HTTP APIs for the frontend. It has multiple modules to offer collections of APIs with different functionality.

### API design

#### login `/api/inline/login`
* Init
```
message LoginInitSent {
  
}

message LoginInitResponse {
  required bytes salt = 1;
  // If captcha needed.
  required bool is_captcha = 2;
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
* List problems `/api/inline/list_problems`
```
message ListProblemsSent {
  required int32 offset = 1 [default = 0];
  required int32 per_page = 2;
  required int32 current_page = 3;
  
  // elements we need to display
  enum Element {
    ID = 0;
    TITLE = 1;
    SOURCE = 2;
    AC_SUBMISSION = 3;
    TOTAL_SUBMISSION = 4;
    OJ = 5;
    VJ_ID = 6;
  }
  required bool if_need_all_elements = 4 [default = true];
  repeated Element elements_needed = 5;

  required Element order_by = 6 [default = ID];
  required bool is_desc = 7 [default = false];

  // parameters to filter problems.
  message Filter {
    optional string oj = 1;
    optional int32 id = 2;
    optional string search = 3;
  }
  optional Filter filter = 8;
}

message ListProblemsResponse {
  message PerLine {
    optional int32 id = 1;
    optional string title = 2;
    optional string source = 3;
    optional int32 ac_submission = 4;
    optional int32 total_submission = 5;
    optional string oj = 6;
    optional string vj_id = 7;
  }

  repeated PerLine lines = 1;
  required int32 total_pages = 2;
  required int32 current_page = 3;
}
```