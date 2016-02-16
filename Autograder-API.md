## Message format on the grading queue:

    {
        "gid": "g23423",                  // grading job ID
        "qInstance": <qInstance>,
        "submission": <submission>
    }

    qInstance = {
        "qiid": "qi50342",                // question-instance ID
        "date": "2015-09-21T21:02:24Z",   // datetime when the question was generated
        "uid": "mwest@illinois.edu",      // student that is doing the question
        "qid": "fsmVerify",               // question ID (subdirectory name in the course questions/ directory)
        "vid": "2fs023qm",                // variant ID (base-48 encoded random number)
        "params": {"numLinks": 5, "inputString": "AAABBDBA"},   // parameters for the question (visible to students)
        "trueAnswer": {"testCase1": 45, "testCase2": "Empty"}   // true answer (hidden from students)
    }

    submission = {
        "sid": "si3242",                  // submission ID
        "date": "2015-09-21T22:35:58Z",   // datetime when the student submitted this answer
        "type": "check",                  // "check" or "score", whether to just check format/compile or to determine a score
        "submittedAnswer": {              // answer submitted by student that needs to be graded (format determined by question server.js)
            "fileName": "printnumber.c",
            "fileData": "#include <stdio.h>\nvoid main() {\n    printf(\"The answer is 42.\\n\");\n}\n"
        }
    }

## Message format on the result queue:

    {
        "gid": "g23423",                  // grading job ID
        "grading": <grading>
    }

    grading = {
        "score": 0.83,                    // score in [0, 1], or null if submission.type is "check"
        "feedback": {                     // feedback shown to student, format determined by server answer.html
            "compileErrors": "f.c: In function 'main':\nf.c:3:39: error: 'i' undeclared (first use in this function)\n",
            "testCases": [
                {number: 1, pass: true, result: "The answer is correct."},
                {number: 2, pass: false, result: "File size too large."}
            ]
        }
    }