# Running Unit Tests in Intellij Idea

Unit tests are meant to be run as part of the build system's code quality checks, and will be executed automatically whenever a Pull Request is submitted, as well as for the weekly Experimental builds.

However, unit tests can also benefit developers while actively working on the code by providing quick notification of breaking changes or invalid code, in two ways:

1. any syntax errors will be found prior to the tests running,
2. any logic errors deriving from code changes are likely to cause tests to fail, even if the code in question is not directly covered.

Note that the only way to _guarantee_ unit test coverage for new code is to [write unit tests](https://github.com/MegaMek/megamek/wiki/Writing-Unit-Tests) oneself!

## Running All Tests [Intellij Idea]

This is the simplest method of running unit tests for a given project: run all defined unit tests via the Gradle task.

1. Open the project you wish to test (or use the IDE you are already working in)
2. If you have not previously run any unit tests in this project, open the Gradle sidebar (elephant icon) and navigate to 'MegaMekRoot' -> 'Tasks' -> 'Verification'. 

<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_125333_Idea_test_prior_to_context_menu_open.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_125333_Idea_test_prior_to_context_menu_open.png" alt="Gradle Verification Menu" width="250"/></a>

3. Either double-click on 'run', or right-click 'run' and select one of the run options.

<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_125333_Idea_test_context_menu_open.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_125333_Idea_test_context_menu_open.png" alt="Gradle Verification Context Menu" width="250"/></a>

4. Observe the test run; tests will run serially (for thread safety in tests) and the results will show up in the Debug pane of the IDE (bottom for this picture):

<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_140638_mekhq_tests_starting.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_140638_mekhq_tests_starting.png" alt="Unit Tests Running in Idea" width="250"/></a>

5. Passing tests will display total test counts:

<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_140933_megamek_tests_passed.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_140933_megamek_tests_passed.png" alt="All Tests Passed" width="250"/></a>

6. Any failing tests will halt testing and display the failure for debugging:

<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_140806_mekhq_tests_failing.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_140806_mekhq_tests_failing.png" alt="Failed MekHQ Test" width="250"/></a>

7. To return the IDE to running the project rather than tests, there are three options:
7.a. Select "Run" from the Gradle dropdown next to the Run and Debug buttons;
7.b. Navigate to MegaMekRoot -> Tasks -> Application and double-click "run";
7.c. Navigate to MegaMekRoot -> Tasks -> Application and double-click "run";


<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_130343_Idea_return_to_run_vs_test_1.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_130343_Idea_return_to_run_vs_test_1.png" alt="Return to Run 1" width="250"/></a>

<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_130343_Idea_return_to_run_vs_test_2.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_130343_Idea_return_to_run_vs_test_2.png" alt="Return to Run 2" width="250"/></a>

<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_130343_Idea_return_to_run_vs_test_3.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_130343_Idea_return_to_run_vs_test_3.png" alt="Return to Run 3" width="250"/></a>

(The second and third are most useful after running many different individual tests, which pushes "Run" out of the dropdown box)

###

## Running A Single Test Suite

The process for running a specific test suite - all of the unit tests in one Java file - is similar, but it is easiest to navigate to the file via the file explorer, open the file, and start all tests within it from the class declaration level by right-clicking on the green (or red, if after a failure) icon next to the class declaration:

<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_151153_navigate_to_specific_test_suite.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_151153_navigate_to_specific_test_suite.png" alt="Running a Single Suite" width="250"/></a>

After the test has run once, it will be entered into the Gradle task dropbox at top right and can be re-run from there as well.

## Running A Single Unit Test

Similar to the above, but the simplest approach is to find the unit test function within the Java file and run it from that point, by right-clicking on the green (or red if after a failure) icon next to the function definition:

<a href="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_151324_run_specific_test_case.png"><img src="https://megamekwiki.s3.us-west-2.amazonaws.com/Screenshot_20240429_151324_run_specific_test_case.png" alt="Running a Single Unit Test" width="250"/></a>

After the test has run once, it will be entered into the Gradle task dropbox at top right and can be re-run from there as well.

# Running Unit Tests in Eclipse

(WIP)

## Running All Tests

(WIP)

## Running A Single Test Suite

(WIP)

## Running A Single Unit Test

(WIP)

# More Information

[About Unit Tests](https://github.com/MegaMek/megamek/wiki/About-Unit-Tests)

[Writing Unit Tests](https://github.com/MegaMek/megamek/wiki/Writing-Unit-Tests)