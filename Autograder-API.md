## Message format on the grading queue:

    {
        "gid": "g23423",
        "qInstance": <qInstance>,
        "submission": <submission>
    }

## Message format on the result queue:

    {
        "gid": "g23423",
        "grading": <grading>
    }

## Examples of the sub-objects above:

    qInstance = {
        "date": "2015-09-21T21:02:24Z",   # datetime when the question was generated
        "uid": "mwest@illinois.edu",      # student that is doing the question
        "qid": "fsmVerify",               # question ID (subdirectory name in the course questions/ directory)
        "vid": "2fs023qm",                # variant ID (base-48 encoded random number)
        "params": {"numLinks": 5, "inputString": "AAABBDBA"},   # parameters for the question (visible to students)
        "trueAnswer": {"testCase1": 45, "testCase2": "Empty"}   # true answer (hidden from students)
    }
