~/coreutils/src/yes.c
-----


1. [[initialize_main]] (&argc, &argv);
1. [[set_program_name]] (argv[0]);
1. [[setlocale]]  (LC_ALL, "");
1. [[bindtextdomain]] (PACKAGE, LOCALEDIR);
1. [[textdomain]] (PACKAGE);
1. [[atexit]] (close_stdout);
1. [[parse_long_options]] (argc, argv, PROGRAM_NAME, PACKAGE_NAME, Version, usage, AUTHORS, (char const *) NULL);
1. [[getopt_long]] (argc, argv, "+", NULL, NULL)
1. [[full_write]] (STDOUT_FILENO, buf, bufused)