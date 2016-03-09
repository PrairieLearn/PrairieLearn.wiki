    CREATE TABLE courses (
    course_id       serial primary key,
    short_name      varchar(20),  # e.g., "TAM 212"
    title           varchar(100), # e.g., "Introductory Dynamics"
    );

    CREATE TABLE semesters (
    semester_id     serial primary key,
    short_name      varchar(10),  # e.g., "Sp16"
    long_name       varchar(100), # e.g., "Spring 2016"
    start_date      timestamp with time zone,
    end_date        timestamp with time zone,
    );

    CREATE TABLE course_instances (
    course_instance_id   serial primary key,
    course_id            integer references courses(course_id),
    semester_id          integer references semesters(semester_id),
    );

    CREATE TABLE users (
    user_id        serial primary key,
    name           varchar(100),
    );

    CREATE TYPE role AS ENUM ('student', 'TA', 'instructor');

    CREATE TABLE enrollments (
    enrollment_id         serial primary key,
    user_id               integer references users(user_id),
    course_instance_id    integer references course_instances(course_instance_id),
    role                  role,
    );

    CREATE TABLE test_sets (
    test_set_id          serial primary key,
    short_name           varchar(10), # e.g., "HW", "Q"
    long_name            varchar(100), # e.g., "Homework", "Quiz"
    );

    CREATE TYPE test_type AS ENUM ('exam', 'homework');

    CREATE TABLE tests (
    test_id                serial primary key,
    course_instance_id     integer references course_instances(course_instance_id),
    test_set_id            integer references test_sets(test_set_id),
    type                   test_type,
    number                 varchar(10), # e.g., "4A"
    title                  varchar(100), # e.g., "Vectors and positions"
    config                 jsonb,
    );

    CREATE TYPE mode AS ENUM ('exam', 'public');

    CREATE TABLE test_access_rules (
    test_access_rule_id    serial primary key,
    test_id                integer references tests(test_id),
    mode                   mode,
    role                   role,
    uids                   varchar(100) ARRAY,
    start_date             timestamp with timezone,
    end_date               timestamp with timezone,
    credit                 integer,
    );

    CREATE TABLE test_instances (
    test_instance_id       serial primary key,
    date                   timestamp with time zone default current_timestamp,
    test_id                integer references tests(test_id),
    );

    CREATE TABLE topics (
    topic_id             serial primary key,
    name                 varchar(100), # e.g., "Angular momentum"
    );

    CREATE TABLE tags (
    tag_id         serial primary key,
    name           varchar(100), # e.g., 
    );

    CREATE TABLE questions (
    question_id    serial primary key,
    title          varchar(100),
    topic          integer references topics(topic_id),
    tags           integer references tags(tag_id) ARRAY,
    );

    CREATE TABLE zones (
    zone_id          serial primary key,
    test_id          integer references tests(test_id),
    title            varchar(100),
    number           integer,
    );

    CREATE TABLE test_questions (
    test_question_id     serial primary key,
    zone_id              integer references zones(zone_id),
    points               real,
    max_points           real,
    points_list          real ARRAY,
    question_id          integer references questions(question_id),
    question_id_list     integer references questions(question_id) ARRAY,
    );

    CREATE TABLE test_instance_questions (
    test_instance_question_id     serial primary key,
    test_instance_id              integer references test_instances(test_instance_id),
    test_question_id              integer references test_questions(test_question_id),
    number                        integer,
    );

    CREATE TABLE question_instances (
    question_instance_id         serial primary key,
    date                         timestamp with time zone default current_timestamp,
    test_instance_question_id    integer references test_instance_questions(test_instance_question_id),
    variant_seed                 varchar(20),
    params                       jsonb,
    trueAnswer                   jsonb,
    options                      jsonb,
    );

    CREATE TYPE grading_mode AS ENUM ('check', 'score');

    CREATE TABLE submissions (
    submission_id            serial primary key,
    date                     timestamp with time zone default current_timestamp,
    question_instance_id     integer references question_instances(question_instance_id),
    submittedAnswer          jsonb,
    grading_mode             grading_mode,
    overrideScore            real,
    practice                 boolean,
    score                    real,
    feedback                 jsonb,
    );

    CREATE TABLE gradings (
    grading_id         serial primary key,
    date               timestamp with time zone default current_timestamp,
    submission_id      integer references submissions(submission_id),
    );
