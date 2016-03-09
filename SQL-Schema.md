    CREATE TABLE courses (
    course_id       SERIAL PRIMARY KEY,
    short_name      VARCHAR(20),  # e.g., "TAM 212"
    title           VARCHAR(100), # e.g., "Introductory Dynamics"
    );

    CREATE TABLE semesters (
    semester_id     SERIAL PRIMARY KEY,
    short_name      VARCHAR(10),  # e.g., "Sp16"
    long_name       VARCHAR(100), # e.g., "Spring 2016"
    start_date      TIMESTAMP WITH TIME ZONE,
    end_date        TIMESTAMP WITH TIME ZONE,
    );

    CREATE TABLE course_instances (
    course_instance_id   SERIAL PRIMARY KEY,
    course_id            INTEGER REFERENCES courses(course_id),
    semester_id          INTEGER REFERENCES semesters(semester_id),
    );

    CREATE TABLE users (
    user_id        SERIAL PRIMARY KEY,
    name           VARCHAR(100),
    );

    CREATE TYPE role AS ENUM ('student', 'TA', 'instructor');

    CREATE TABLE enrollments (
    enrollment_id         SERIAL PRIMARY KEY,
    user_id               INTEGER REFERENCES users(user_id),
    course_instance_id    INTEGER REFERENCES course_instances(course_instance_id),
    role                  role,
    );

    CREATE TABLE test_sets (
    test_set_id          SERIAL PRIMARY KEY,
    short_name           VARCHAR(10), # e.g., "HW", "Q"
    long_name            VARCHAR(100), # e.g., "Homework", "Quiz"
    );

    CREATE TYPE test_type AS ENUM ('exam', 'homework');

    CREATE TABLE tests (
    test_id                SERIAL PRIMARY KEY,
    course_instance_id     INTEGER REFERENCES course_instances(course_instance_id),
    test_set_id            INTEGER REFERENCES test_sets(test_set_id),
    type                   test_type,
    number                 VARCHAR(10), # e.g., "4A"
    title                  VARCHAR(100), # e.g., "Vectors and positions"
    config                 JSONB,
    );

    CREATE TYPE mode AS ENUM ('exam', 'public');

    CREATE TABLE test_access_rules (
    test_access_rule_id    SERIAL PRIMARY KEY,
    test_id                INTEGER REFERENCES tests(test_id),
    mode                   mode,
    role                   role,
    uids                   VARCHAR(100) ARRAY,
    start_date             TIMESTAMP WITH TIMEZONE,
    end_date               TIMESTAMP WITH TIMEZONE,
    credit                 INTEGER,
    );

    CREATE TABLE test_instances (
    test_instance_id       SERIAL PRIMARY KEY,
    date                   TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    test_id                INTEGER REFERENCES tests(test_id),
    );

    CREATE TABLE topics (
    topic_id             SERIAL PRIMARY KEY,
    name                 VARCHAR(100), # e.g., "Angular momentum"
    );

    CREATE TABLE tags (
    tag_id         SERIAL PRIMARY KEY,
    name           VARCHAR(100), # e.g., 
    );

    CREATE TABLE questions (
    question_id    SERIAL PRIMARY KEY,
    title          VARCHAR(100),
    topic          INTEGER REFERENCES topics(topic_id),
    tags           INTEGER REFERENCES tags(tag_id) ARRAY,
    );

    CREATE TABLE zones (
    zone_id          SERIAL PRIMARY KEY,
    test_id          INTEGER REFERENCES tests(test_id),
    title            VARCHAR(100),
    number           INTEGER,
    );

    CREATE TABLE test_questions (
    test_question_id     SERIAL PRIMARY KEY,
    zone_id              INTEGER REFERENCES zones(zone_id),
    points               REAL,
    max_points           REAL,
    points_list          REAL ARRAY,
    question_id          INTEGER REFERENCES questions(question_id),
    question_id_list     INTEGER REFERENCES questions(question_id) ARRAY,
    );

    CREATE TABLE test_instance_questions (
    test_instance_question_id     SERIAL PRIMARY KEY,
    test_instance_id              INTEGER REFERENCES test_instances(test_instance_id),
    test_question_id              INTEGER REFERENCES test_questions(test_question_id),
    number                        INTEGER,
    );

    CREATE TABLE question_instances (
    question_instance_id         SERIAL PRIMARY KEY,
    date                         TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    test_instance_question_id    INTEGER REFERENCES test_instance_questions(test_instance_question_id),
    variant_seed                 VARCHAR(20),
    params                       JSONB,
    trueAnswer                   JSONB,
    options                      JSONB,
    );

    CREATE TYPE grading_mode AS ENUM ('check', 'score');

    CREATE TABLE submissions (
    submission_id            SERIAL PRIMARY KEY,
    date                     TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    question_instance_id     INTEGER REFERENCES question_instances(question_instance_id),
    submittedAnswer          JSONB,
    grading_mode             GRADING_MODE,
    overrideScore            REAL,
    practice                 BOOLEAN,
    );

    CREATE TABLE gradings (
    grading_id         SERIAL PRIMARY KEY,
    date               TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    submission_id      INTEGER REFERENCES submissions(submission_id),
    score              REAL,
    feedback           JSONB,
    );

    CREATE TABLE test_instance_scores (
    test_instance_score_id     SERIAL PRIMARY KEY,
    date                       TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    test_instance_id           INTEGER REFERENCES test_instance_questions(test_instance_question_id),
    points                     INTEGER,
    score_perc                 INTEGER,
    max_points                 INTEGER,
    max_score_perc             INTEGER,
    );

    CREATE TABLE test_instance_question_scores (
    test_instance_question_score_id     SERIAL PRIMARY KEY,
    date                                TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    test_instance_id                    INTEGER REFERENCES test_instances(test_instance_id),
    test_instance_question_id           INTEGER REFERENCES test_instance_questions(test_instance_question_id),
    submission_id                       INTEGER REFERENCES submissions(submission_id),
    points                              INTEGER,
    max_points                          INTEGER,
    );
