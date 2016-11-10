# Backend Design
We will use definition of protobuf to describe APIs.

## Web Backend
Web backend provides RESTful JSON/HTTP APIs for the frontend. It has multiple modules to offer collections of APIs with different functionality.

### API design

#### login
* Init `/api/inline/login/init`
```
Method: GET
message LoginInitRequest {
  required string msg = 1 [default = "Hello NOJ!"];
}

message LoginInitResponse {
  required bytes salt = 1;
  // If captcha needed.
  required bool is_captcha = 2;
}
```

* Validate `/api/inline/login/validate`
```
Method: POST
// message to send
message LoginValidationRequest {
  required string username = 1;
  // key is generated from password hashed with salt 
  required bytes key = 2;
  optional string captcha = 3;
}

// response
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

#### problem
* List problems `/api/inline/problem/list_problems`
```
Method: GET
// message to send
message ListProblemsRequest {
  required int32 offset = 1 [default = 0];
  required int32 per_page = 2 [default = 25];
  required int32 current_page = 3 [default = 1];
  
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

// response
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

* Show problem `/api/inline/problem/show_problem`
```
Method: GET
// message to send
message ShowProblemRequest {
  required int32 problem_id = 1;

  enum Element {
    TITLE = 0;
    TIME_LIMIT = 1;
    MEMORY_LIMIT = 2;
    DESCRIPTION = 3;
    INPUT = 4;
    OUTPUT = 5;
    SAMPLE_INPUT = 6;
    SAMPLE_OUTPUT = 7;
    SOURCE = 8;
    HINT = 9;
  }
  required bool if_need_all_elements = 2 [default = true];
  repeated Element elements_needed = 3;

  message Language {
    required string language;
    required int32 code;
  }
  repeated Language languages = 4;
}

// response
message ShowProblemResponse {
  required int32 problem_id = 1;
  
  optional string title = 2;
  optional int32 time_limit = 3;
  optional int32 memory_limit = 4;
  optional string input = 5;
  optional string output = 6;
  optional string sample_input = 7;
  optional string sample_output = 8;
  optional string source = 9;
  optional string hint = 10;
}

```

* submit code `/api/inline/problem/submit`
```
Method: POST
// message to send
message SubmitRequest {
  required int32 problem_id = 1;
  required string code = 2;
  required int32 language_code = 3;
  required bool is_shared = 4 [default = false];
}

// response
message SubmitResponse {
  enum Result {
    SUCCESS = 0;
    ERROR = 1;
  }
  
  required Result result = 1;
  optional string hint = 2;
  optional int32 submission_id = 3;
}
```
* submit status `/api/inline/problem/status`
```

```

## Database Design
