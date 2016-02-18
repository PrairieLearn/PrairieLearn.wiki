## Overview

The PrairieLearn autograder API uses [RabbitMQ](https://www.rabbitmq.com) to interface between PL and autograders. Each course uses two queues:

* **Grading queue:** (e.g., `cs421_grading`) Set of jobs that are waiting to be graded. PL sends to this queue and autograders receive from it.

* **Results queue:** (e.g., `cs421_result`) Results from graded jobs. Autograders send to this queue and PL reads from it.

Grading jobs are identified by a unique `gid` (Grading ID), which is a string of the form "g6238".

Autograders should be:

* **Repeatable:** they can grade a given job more than once.
* **Deterministic:** must always return the same result if re-grading a given job.
* **Acknowledging:** must ACK each grading job only after the grading result has been successfully sent to the results queue.

Multiple autograders can run against a given grading queue for load balancing (RabbitMQ will round-robin by default).

Each grading job has a submission type. At present there are two defined types:

* **"check":** Perform preliminary checks on the submitted answer (e.g., syntax check, compile check, linting, basic test cases).

* **"score":** Actually grade the submitted answer and generate a score for it.

## Storing files as JSON objects

A file being sent to or from a student is always encoded in a JSON object of the form:

    {
        "name": "printnumber.c",
        "encoding": "utf8",       // either "utf8" or "base64"
        "data": "#include <stdio.h>\nvoid main() {\n    printf(\"The answer is 42.\\n\");\n}\n"
    }

Depending on whether the `encoding` is `utf8` or `base64`, the `data` either gives the file contents as a plain string or as binary encoded as base-64, respectively.

## Message format on the grading queue:

    {
        "gid": "g23423",                  // grading job ID
        "qInstance": {
            "qiid": "qi50342",                // question-instance ID
            "date": "2015-09-21T21:02:24Z",   // datetime when the question was generated
            "uid": "mwest@illinois.edu",      // student that is doing the question
            "qid": "fsmVerify",               // question ID (subdirectory name in the course questions/ directory)
            "vid": "2fs023qm",                // variant ID (base-48 encoded random number)
            "params": {"numLinks": 5, "inputString": "AAABBDBA"},   // parameters for the question (visible to students)
            "trueAnswer": {"testCase1": 45, "testCase2": "Empty"}   // true answer (hidden from students)
        },
        "submission": {
            "sid": "si3242",                  // submission ID
            "date": "2015-09-21T22:35:58Z",   // datetime when the student submitted this answer
            "type": "check",                  // "check" or "score", whether to just check format/compile or to determine a score
            "submittedAnswer": {              // answer submitted by student that needs to be graded (format determined by question server.js)
                "answerFile": {
                    "name": "printnumber.c",
                    "encoding": "utf8",       // either "utf8" or "base64"
                    "data": "#include <stdio.h>\nvoid main() {\n    printf(\"The answer is 42.\\n\");\n}\n"
                }
        }
    }

## Message format on the result queue:

    {
        "gid": "g23423",                  // grading job ID
        "grading": {
            "score": 0.83,                    // score in [0, 1], or null if submission.type is "check"
            "feedback": {                     // feedback shown to student, format determined by server answer.html
                "compileErrors": "f.c: In function 'main':\nf.c:3:39: error: 'i' undeclared (first use in this function)\n",
                "testCases": [
                    {number: 1, pass: true, result: "The answer is correct."},
                    {number: 2, pass: false, result: "File size too large."}
                ]
            }
        }
    }