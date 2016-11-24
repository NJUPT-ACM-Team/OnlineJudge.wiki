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
  string msg = 1 [default = "Hello NOJ!"];
}

message LoginInitResponse {
  bytes salt = 1;
  // If captcha needed.
  bool is_captcha = 2;
}
```

* Validate `/api/inline/login/validate`
```
Method: POST
// message to send
message LoginValidationRequest {
  string username = 1;
  // key is generated from password hashed with salt 
  bytes key = 2;
  string captcha = 3;
}

// response
message LoginValidationResponse {
  enum Result {
    SUCCESS = 0;
    NO_USER = 1;
    WRONG_PASSWORD = 2;
    WRONG_CAPTCHA = 3;
  }

  Result result = 1;
  string hint = 2;
}
```

#### problem
* List problems `/api/inline/problem/list_problems`
```
Method: GET
// message to send
message ListProblemsRequest {
  int32 offset = 1 [default = 0];
  int32 per_page = 2 [default = 25];
  int32 current_page = 3 [default = 1];
  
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
  bool if_need_all_elements = 4 [default = true];
  repeated Element elements_needed = 5;

  Element order_by = 6 [default = ID];
  bool is_desc = 7 [default = false];

  // parameters to filter problems.
  message Filter {
    string oj = 1;
    int32 id = 2;
    string search = 3;
  }
  Filter filter = 8;
}

// response
message ListProblemsResponse {
  message PerLine {
    int32 id = 1;
    string title = 2;
    string source = 3;
    int32 ac_submission = 4;
    int32 total_submission = 5;
    string oj = 6;
    string vj_id = 7;
  }

  PerLine lines = 1;
  int32 total_pages = 2;
  int32 current_page = 3;

  repeated string ojs = 4;
}
```

* Show problem `/api/inline/problem/show_problem`
```
Method: GET
// message to send
message ShowProblemRequest {
  int32 problem_id = 1;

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
  bool if_need_all_elements = 2 [default = true];
  repeated Element elements_needed = 3;

  message Language {
    string language;
    int32 code;
  }
  repeated Language languages = 4;
}

// response
message ShowProblemResponse {
  int32 problem_id = 1;
  
  string title = 2;
  int32 time_limit = 3;
  int32 memory_limit = 4;
  string input = 5;
  string output = 6;
  string sample_input = 7;
  string sample_output = 8;
  string source = 9;
  string hint = 10;
}

```

* submit code `/api/inline/problem/submit`
```
Method: POST
// message to send
message SubmitRequest {
  int32 problem_id = 1;
  string code = 2;
  int32 language_code = 3;
  bool is_shared = 4 [default = false];
}

// response
message SubmitResponse {
  enum Result {
    SUCCESS = 0;
    ERROR = 1;
  }
  
  Result result = 1;
  string hint = 2;
  int32 submission_id = 3;
}
```
* submit status `/api/inline/problem/status`
```
Method: GET
// message to send
message ListStatusRequest {
  int32 offset = 1 [default = 0];
  int32 per_page = 2 [default = 25];
  int32 current_page = 3 [default = 1];
  
  // elements we need to display
  enum Element {
    run_id = 0;
    problem_id = 1;
    status = 2;
    status_code = 3;
    testcases_passed = 4;
    submit_time = 5;
    time_used = 6;
    memory_used = 7;
    language = 8;
    ce_info = 9;
    is_shared = 10;
  }
  bool if_need_all_elements = 4 [default = true];
  repeated Element elements_needed = 5;

  Element order_by = 6 [default = ID];
  bool is_desc = 7 [default = false];

  // parameters to filter problems.
  message Filter {
    string username = 1;
    string oj_name = 2;
    int32 pid = 3;
    string result = 4;
    string language = 5;
  }
  Filter filter = 8;
}

// response
message ListStatusResponse {
  message PerLine {
    int64 run_id = 1;
    string problem_id = 2;
    string status = 3;
    string status_code = 4;
    int32 testcases_passed = 5;
    google.protobuf.Timestamp submit_time = 6;
    int32 time_used = 7;
    int32 memory_used = 8;
    string language = 9;
    string ce_info = 10;
    bool is_shared = 11;
  }

  PerLine lines = 1;
  int32 total_pages = 2;
  int32 current_page = 3;

  repeated string ojs = 4;
  repeated string languages = 5;
}
```

## Database Design
