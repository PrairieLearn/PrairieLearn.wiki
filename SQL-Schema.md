![](http://i.imgur.com/GnuZmbU.png)

    Line style is unicode.
    Border style is 2.
    Output format is wrapped.
                  List of relations
    ┌────────┬──────────────────┬───────┬───────┐
    │ Schema │       Name       │ Type  │ Owner │
    ├────────┼──────────────────┼───────┼───────┤
    │ public │ access_rules     │ table │ mwest │
    │ public │ course_instances │ table │ mwest │
    │ public │ courses          │ table │ mwest │
    │ public │ enrollments      │ table │ mwest │
    │ public │ questions        │ table │ mwest │
    │ public │ semesters        │ table │ mwest │
    │ public │ test_instances   │ table │ mwest │
    │ public │ test_questions   │ table │ mwest │
    │ public │ test_sets        │ table │ mwest │
    │ public │ test_states      │ table │ mwest │
    │ public │ tests            │ table │ mwest │
    │ public │ topics           │ table │ mwest │
    │ public │ users            │ table │ mwest │
    │ public │ zones            │ table │ mwest │
    └────────┴──────────────────┴───────┴───────┘
    (14 rows)
    
                                         Table "public.access_rules"
    ┌────────────┬──────────────────────────┬───────────────────────────────────────────────────────────┐
    │   Column   │           Type           │                         Modifiers                         │
    ├────────────┼──────────────────────────┼───────────────────────────────────────────────────────────┤
    │ id         │ integer                  │ not null default nextval('access_rules_id_seq'::regclass) │
    │ mode       │ enum_access_rules_mode   │                                                           │
    │ role       │ enum_access_rules_role   │                                                           │
    │ uids       │ character varying(255)[] │                                                           │
    │ start_date │ timestamp with time zone │                                                           │
    │ end_date   │ timestamp with time zone │                                                           │
    │ credit     │ integer                  │                                                           │
    │ created_at │ timestamp with time zone │ not null                                                  │
    │ updated_at │ timestamp with time zone │ not null                                                  │
    │ test_id    │ integer                  │                                                           │
    └────────────┴──────────────────────────┴───────────────────────────────────────────────────────────┘
    Indexes:
        "access_rules_pkey" PRIMARY KEY, btree (id)
    Foreign-key constraints:
        "access_rules_test_id_fkey" FOREIGN KEY (test_id) REFERENCES tests(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                         Table "public.course_instances"
    ┌─────────────┬──────────────────────────┬───────────────────────────────────────────────────────────────┐
    │   Column    │           Type           │                           Modifiers                           │
    ├─────────────┼──────────────────────────┼───────────────────────────────────────────────────────────────┤
    │ id          │ integer                  │ not null default nextval('course_instances_id_seq'::regclass) │
    │ course_id   │ integer                  │                                                               │
    │ semester_id │ integer                  │                                                               │
    │ created_at  │ timestamp with time zone │ not null                                                      │
    │ updated_at  │ timestamp with time zone │ not null                                                      │
    └─────────────┴──────────────────────────┴───────────────────────────────────────────────────────────────┘
    Indexes:
        "course_instances_pkey" PRIMARY KEY, btree (id)
        "course_instances_course_id_semester_id_key" UNIQUE CONSTRAINT, btree (course_id, semester_id)
    Foreign-key constraints:
        "course_instances_course_id_fkey" FOREIGN KEY (course_id) REFERENCES courses(id) ON UPDATE CASCADE
        "course_instances_semester_id_fkey" FOREIGN KEY (semester_id) REFERENCES semesters(id) ON UPDATE CASCADE
    Referenced by:
        TABLE "enrollments" CONSTRAINT "enrollments_course_instance_id_fkey" FOREIGN KEY (course_instance_id) REFERENCES course_instances(id) ON UPDATE CASCADE
        TABLE "test_sets" CONSTRAINT "test_sets_course_instance_id_fkey" FOREIGN KEY (course_instance_id) REFERENCES course_instances(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                         Table "public.courses"
    ┌────────────┬──────────────────────────┬──────────────────────────────────────────────────────┐
    │   Column   │           Type           │                      Modifiers                       │
    ├────────────┼──────────────────────────┼──────────────────────────────────────────────────────┤
    │ id         │ integer                  │ not null default nextval('courses_id_seq'::regclass) │
    │ short_name │ character varying(255)   │                                                      │
    │ title      │ character varying(255)   │                                                      │
    │ created_at │ timestamp with time zone │ not null                                             │
    │ updated_at │ timestamp with time zone │ not null                                             │
    └────────────┴──────────────────────────┴──────────────────────────────────────────────────────┘
    Indexes:
        "courses_pkey" PRIMARY KEY, btree (id)
        "courses_short_name_key" UNIQUE CONSTRAINT, btree (short_name)
    Referenced by:
        TABLE "course_instances" CONSTRAINT "course_instances_course_id_fkey" FOREIGN KEY (course_id) REFERENCES courses(id) ON UPDATE CASCADE
        TABLE "questions" CONSTRAINT "questions_course_id_fkey" FOREIGN KEY (course_id) REFERENCES courses(id) ON UPDATE CASCADE ON DELETE SET NULL
        TABLE "topics" CONSTRAINT "topics_course_id_fkey" FOREIGN KEY (course_id) REFERENCES courses(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                             Table "public.enrollments"
    ┌────────────────────┬──────────────────────────┬──────────────────────────────────────────────────────────┐
    │       Column       │           Type           │                        Modifiers                         │
    ├────────────────────┼──────────────────────────┼──────────────────────────────────────────────────────────┤
    │ id                 │ integer                  │ not null default nextval('enrollments_id_seq'::regclass) │
    │ role               │ enum_enrollments_role    │                                                          │
    │ user_id            │ integer                  │                                                          │
    │ course_instance_id │ integer                  │                                                          │
    │ created_at         │ timestamp with time zone │ not null                                                 │
    │ updated_at         │ timestamp with time zone │ not null                                                 │
    └────────────────────┴──────────────────────────┴──────────────────────────────────────────────────────────┘
    Indexes:
        "enrollments_pkey" PRIMARY KEY, btree (id)
        "enrollments_user_id_course_instance_id_key" UNIQUE CONSTRAINT, btree (user_id, course_instance_id)
    Foreign-key constraints:
        "enrollments_course_instance_id_fkey" FOREIGN KEY (course_instance_id) REFERENCES course_instances(id) ON UPDATE CASCADE
        "enrollments_user_id_fkey" FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE
    
                                         Table "public.questions"
    ┌────────────┬──────────────────────────┬────────────────────────────────────────────────────────┐
    │   Column   │           Type           │                       Modifiers                        │
    ├────────────┼──────────────────────────┼────────────────────────────────────────────────────────┤
    │ id         │ integer                  │ not null default nextval('questions_id_seq'::regclass) │
    │ qid        │ character varying(255)   │                                                        │
    │ type       │ enum_questions_type      │                                                        │
    │ title      │ character varying(255)   │                                                        │
    │ config     │ jsonb                    │                                                        │
    │ created_at │ timestamp with time zone │ not null                                               │
    │ updated_at │ timestamp with time zone │ not null                                               │
    │ deleted_at │ timestamp with time zone │                                                        │
    │ course_id  │ integer                  │                                                        │
    │ topic_id   │ integer                  │                                                        │
    └────────────┴──────────────────────────┴────────────────────────────────────────────────────────┘
    Indexes:
        "questions_pkey" PRIMARY KEY, btree (id)
        "questions_qid_key" UNIQUE CONSTRAINT, btree (qid)
    Foreign-key constraints:
        "questions_course_id_fkey" FOREIGN KEY (course_id) REFERENCES courses(id) ON UPDATE CASCADE ON DELETE SET NULL
        "questions_topic_id_fkey" FOREIGN KEY (topic_id) REFERENCES topics(id) ON UPDATE CASCADE ON DELETE SET NULL
    Referenced by:
        TABLE "test_questions" CONSTRAINT "test_questions_question_id_fkey" FOREIGN KEY (question_id) REFERENCES questions(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                         Table "public.semesters"
    ┌────────────┬──────────────────────────┬────────────────────────────────────────────────────────┐
    │   Column   │           Type           │                       Modifiers                        │
    ├────────────┼──────────────────────────┼────────────────────────────────────────────────────────┤
    │ id         │ integer                  │ not null default nextval('semesters_id_seq'::regclass) │
    │ short_name │ character varying(255)   │                                                        │
    │ long_name  │ character varying(255)   │                                                        │
    │ start_date │ timestamp with time zone │                                                        │
    │ end_date   │ timestamp with time zone │                                                        │
    │ created_at │ timestamp with time zone │ not null                                               │
    │ updated_at │ timestamp with time zone │ not null                                               │
    └────────────┴──────────────────────────┴────────────────────────────────────────────────────────┘
    Indexes:
        "semesters_pkey" PRIMARY KEY, btree (id)
        "semesters_short_name_key" UNIQUE CONSTRAINT, btree (short_name)
    Referenced by:
        TABLE "course_instances" CONSTRAINT "course_instances_semester_id_fkey" FOREIGN KEY (semester_id) REFERENCES semesters(id) ON UPDATE CASCADE
    
                                          Table "public.test_instances"
    ┌──────────────┬──────────────────────────┬─────────────────────────────────────────────────────────────┐
    │    Column    │           Type           │                          Modifiers                          │
    ├──────────────┼──────────────────────────┼─────────────────────────────────────────────────────────────┤
    │ id           │ integer                  │ not null default nextval('test_instances_id_seq'::regclass) │
    │ tiid         │ character varying(255)   │                                                             │
    │ date         │ timestamp with time zone │                                                             │
    │ number       │ integer                  │                                                             │
    │ test_id      │ integer                  │                                                             │
    │ user_id      │ integer                  │                                                             │
    │ created_at   │ timestamp with time zone │ not null                                                    │
    │ updated_at   │ timestamp with time zone │ not null                                                    │
    │ auth_user_id │ integer                  │                                                             │
    └──────────────┴──────────────────────────┴─────────────────────────────────────────────────────────────┘
    Indexes:
        "test_instances_pkey" PRIMARY KEY, btree (id)
        "test_instances_number_test_id_user_id_key" UNIQUE CONSTRAINT, btree (number, test_id, user_id)
        "test_instances_tiid_key" UNIQUE CONSTRAINT, btree (tiid)
    Foreign-key constraints:
        "test_instances_auth_user_id_fkey" FOREIGN KEY (auth_user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE SET NULL
        "test_instances_test_id_fkey" FOREIGN KEY (test_id) REFERENCES tests(id) ON UPDATE CASCADE
        "test_instances_user_id_fkey" FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE
    Referenced by:
        TABLE "test_states" CONSTRAINT "test_states_test_instance_id_fkey" FOREIGN KEY (test_instance_id) REFERENCES test_instances(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                         Table "public.test_questions"
    ┌─────────────┬──────────────────────────┬─────────────────────────────────────────────────────────────┐
    │   Column    │           Type           │                          Modifiers                          │
    ├─────────────┼──────────────────────────┼─────────────────────────────────────────────────────────────┤
    │ id          │ integer                  │ not null default nextval('test_questions_id_seq'::regclass) │
    │ number      │ integer                  │                                                             │
    │ max_points  │ double precision         │                                                             │
    │ points_list │ double precision[]       │                                                             │
    │ init_points │ double precision         │                                                             │
    │ created_at  │ timestamp with time zone │ not null                                                    │
    │ updated_at  │ timestamp with time zone │ not null                                                    │
    │ deleted_at  │ timestamp with time zone │                                                             │
    │ zone_id     │ integer                  │                                                             │
    │ question_id │ integer                  │                                                             │
    └─────────────┴──────────────────────────┴─────────────────────────────────────────────────────────────┘
    Indexes:
        "test_questions_pkey" PRIMARY KEY, btree (id)
    Foreign-key constraints:
        "test_questions_question_id_fkey" FOREIGN KEY (question_id) REFERENCES questions(id) ON UPDATE CASCADE ON DELETE SET NULL
        "test_questions_zone_id_fkey" FOREIGN KEY (zone_id) REFERENCES zones(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                             Table "public.test_sets"
    ┌────────────────────┬──────────────────────────┬────────────────────────────────────────────────────────┐
    │       Column       │           Type           │                       Modifiers                        │
    ├────────────────────┼──────────────────────────┼────────────────────────────────────────────────────────┤
    │ id                 │ integer                  │ not null default nextval('test_sets_id_seq'::regclass) │
    │ short_name         │ character varying(255)   │                                                        │
    │ long_name          │ character varying(255)   │                                                        │
    │ color              │ character varying(255)   │                                                        │
    │ created_at         │ timestamp with time zone │ not null                                               │
    │ updated_at         │ timestamp with time zone │ not null                                               │
    │ course_instance_id │ integer                  │                                                        │
    └────────────────────┴──────────────────────────┴────────────────────────────────────────────────────────┘
    Indexes:
        "test_sets_pkey" PRIMARY KEY, btree (id)
    Foreign-key constraints:
        "test_sets_course_instance_id_fkey" FOREIGN KEY (course_instance_id) REFERENCES course_instances(id) ON UPDATE CASCADE ON DELETE SET NULL
    Referenced by:
        TABLE "tests" CONSTRAINT "tests_test_set_id_fkey" FOREIGN KEY (test_set_id) REFERENCES test_sets(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                            Table "public.test_states"
    ┌──────────────────┬──────────────────────────┬──────────────────────────────────────────────────────────┐
    │      Column      │           Type           │                        Modifiers                         │
    ├──────────────────┼──────────────────────────┼──────────────────────────────────────────────────────────┤
    │ id               │ integer                  │ not null default nextval('test_states_id_seq'::regclass) │
    │ date             │ timestamp with time zone │                                                          │
    │ open             │ boolean                  │                                                          │
    │ created_at       │ timestamp with time zone │ not null                                                 │
    │ updated_at       │ timestamp with time zone │ not null                                                 │
    │ test_instance_id │ integer                  │                                                          │
    │ auth_user_id     │ integer                  │                                                          │
    └──────────────────┴──────────────────────────┴──────────────────────────────────────────────────────────┘
    Indexes:
        "test_states_pkey" PRIMARY KEY, btree (id)
    Foreign-key constraints:
        "test_states_auth_user_id_fkey" FOREIGN KEY (auth_user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE SET NULL
        "test_states_test_instance_id_fkey" FOREIGN KEY (test_instance_id) REFERENCES test_instances(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                         Table "public.tests"
    ┌─────────────┬──────────────────────────┬────────────────────────────────────────────────────┐
    │   Column    │           Type           │                     Modifiers                      │
    ├─────────────┼──────────────────────────┼────────────────────────────────────────────────────┤
    │ id          │ integer                  │ not null default nextval('tests_id_seq'::regclass) │
    │ tid         │ character varying(255)   │                                                    │
    │ type        │ enum_tests_type          │                                                    │
    │ number      │ character varying(255)   │                                                    │
    │ title       │ character varying(255)   │                                                    │
    │ config      │ jsonb                    │                                                    │
    │ created_at  │ timestamp with time zone │ not null                                           │
    │ updated_at  │ timestamp with time zone │ not null                                           │
    │ deleted_at  │ timestamp with time zone │                                                    │
    │ test_set_id │ integer                  │                                                    │
    └─────────────┴──────────────────────────┴────────────────────────────────────────────────────┘
    Indexes:
        "tests_pkey" PRIMARY KEY, btree (id)
        "tests_tid_key" UNIQUE CONSTRAINT, btree (tid)
    Foreign-key constraints:
        "tests_test_set_id_fkey" FOREIGN KEY (test_set_id) REFERENCES test_sets(id) ON UPDATE CASCADE ON DELETE SET NULL
    Referenced by:
        TABLE "access_rules" CONSTRAINT "access_rules_test_id_fkey" FOREIGN KEY (test_id) REFERENCES tests(id) ON UPDATE CASCADE ON DELETE SET NULL
        TABLE "test_instances" CONSTRAINT "test_instances_test_id_fkey" FOREIGN KEY (test_id) REFERENCES tests(id) ON UPDATE CASCADE
        TABLE "zones" CONSTRAINT "zones_test_id_fkey" FOREIGN KEY (test_id) REFERENCES tests(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                         Table "public.topics"
    ┌────────────┬──────────────────────────┬─────────────────────────────────────────────────────┐
    │   Column   │           Type           │                      Modifiers                      │
    ├────────────┼──────────────────────────┼─────────────────────────────────────────────────────┤
    │ id         │ integer                  │ not null default nextval('topics_id_seq'::regclass) │
    │ name       │ character varying(255)   │                                                     │
    │ number     │ integer                  │                                                     │
    │ created_at │ timestamp with time zone │ not null                                            │
    │ updated_at │ timestamp with time zone │ not null                                            │
    │ course_id  │ integer                  │                                                     │
    └────────────┴──────────────────────────┴─────────────────────────────────────────────────────┘
    Indexes:
        "topics_pkey" PRIMARY KEY, btree (id)
    Foreign-key constraints:
        "topics_course_id_fkey" FOREIGN KEY (course_id) REFERENCES courses(id) ON UPDATE CASCADE ON DELETE SET NULL
    Referenced by:
        TABLE "questions" CONSTRAINT "questions_topic_id_fkey" FOREIGN KEY (topic_id) REFERENCES topics(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                         Table "public.users"
    ┌────────────┬──────────────────────────┬────────────────────────────────────────────────────┐
    │   Column   │           Type           │                     Modifiers                      │
    ├────────────┼──────────────────────────┼────────────────────────────────────────────────────┤
    │ id         │ integer                  │ not null default nextval('users_id_seq'::regclass) │
    │ uid        │ character varying(255)   │                                                    │
    │ name       │ character varying(255)   │                                                    │
    │ created_at │ timestamp with time zone │ not null                                           │
    │ updated_at │ timestamp with time zone │ not null                                           │
    └────────────┴──────────────────────────┴────────────────────────────────────────────────────┘
    Indexes:
        "users_pkey" PRIMARY KEY, btree (id)
        "users_uid_key" UNIQUE CONSTRAINT, btree (uid)
    Referenced by:
        TABLE "enrollments" CONSTRAINT "enrollments_user_id_fkey" FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE
        TABLE "test_instances" CONSTRAINT "test_instances_auth_user_id_fkey" FOREIGN KEY (auth_user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE SET NULL
        TABLE "test_instances" CONSTRAINT "test_instances_user_id_fkey" FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE
        TABLE "test_states" CONSTRAINT "test_states_auth_user_id_fkey" FOREIGN KEY (auth_user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE SET NULL
    
                                         Table "public.zones"
    ┌────────────┬──────────────────────────┬────────────────────────────────────────────────────┐
    │   Column   │           Type           │                     Modifiers                      │
    ├────────────┼──────────────────────────┼────────────────────────────────────────────────────┤
    │ id         │ integer                  │ not null default nextval('zones_id_seq'::regclass) │
    │ title      │ character varying(255)   │                                                    │
    │ number     │ integer                  │                                                    │
    │ created_at │ timestamp with time zone │ not null                                           │
    │ updated_at │ timestamp with time zone │ not null                                           │
    │ test_id    │ integer                  │                                                    │
    └────────────┴──────────────────────────┴────────────────────────────────────────────────────┘
    Indexes:
        "zones_pkey" PRIMARY KEY, btree (id)
    Foreign-key constraints:
        "zones_test_id_fkey" FOREIGN KEY (test_id) REFERENCES tests(id) ON UPDATE CASCADE ON DELETE SET NULL
    Referenced by:
        TABLE "test_questions" CONSTRAINT "test_questions_zone_id_fkey" FOREIGN KEY (zone_id) REFERENCES zones(id) ON UPDATE CASCADE ON DELETE SET NULL
    

    ###########################################################################################
    ###########################################################################################
    ###########################################################################################
    ###########################################################################################
    ###########################################################################################
    ###########################################################################################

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

    CREATE TYPE role AS ENUM ('Student', 'TA', 'Instructor');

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
    number                 INTEGER,
    test_id                INTEGER REFERENCES tests(test_id),
    user_id                INTEGER REFERENCES users(user_id),
    );

    CREATE TABLE test_states (
    test_state_id          SERIAL PRIMARY KEY,
    date                   TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    test_instance_id       INTEGER REFERENCES test_instances(test_instance_id),
    open                   BOOLEAN,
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
    question_id_list     INTEGER REFERENCES questions(question_id) ARRAY,
    );

    CREATE TABLE question_instances (
    question_instance_id   SERIAL PRIMARY KEY,
    date                   TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    test_instance_id       INTEGER REFERENCES test_instances(test_instance_id),
    test_question_id       INTEGER REFERENCES test_questions(test_question_id),
    question_id            INTEGER REFERENCES questions(question_id),
    variant_seed           VARCHAR(20),
    params                 JSONB,
    trueAnswer             JSONB,
    options                JSONB,
    );

    CREATE TYPE grading_mode AS ENUM ('check', 'score');

    CREATE TABLE submissions (
    submission_id            SERIAL PRIMARY KEY,
    date                     TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    question_instance_id     INTEGER REFERENCES question_instances(question_instance_id),
    submittedAnswer          JSONB NOT NULL,
    grading_mode             GRADING_MODE NOT NULL,
    overrideScore            REAL,
    practice                 BOOLEAN NOT NULL,
    );

    CREATE TABLE gradings (
    grading_id         SERIAL PRIMARY KEY,
    date               TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    submission_id      INTEGER REFERENCES submissions(submission_id),
    score              REAL,
    feedback           JSONB,
    );

    CREATE TABLE test_scores (
    test_score_id        SERIAL PRIMARY KEY,
    date                 TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    test_instance_id     INTEGER REFERENCES test_instances(test_instance_id),
    points               INTEGER,
    score_perc           INTEGER,
    max_points           INTEGER,
    max_score_perc       INTEGER,
    );

    CREATE TABLE question_scores (
    question_score_id     SERIAL PRIMARY KEY,
    date                  TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    grading_id            INTEGER REFERENCES gradings(grading_id),
    test_score_id         INTEGER REFERENCES test_scores(test_score_id),
    points                INTEGER,
    max_points            INTEGER,
    );

    CREATE TABLE question_views (
    question_view_id      SERIAL PRIMARY KEY,
    date                  TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    question_id           INTEGER REFERENCES questions(question_id),
    auth_user_id          INTEGER REFERENCES users(user_id),
    );
