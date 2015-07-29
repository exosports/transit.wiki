Transit has an embedded test framework (located in `transit/test/`). This framework has access to individual functions for unit tests as well as the transit `main()` for integration tests.

### Running the Test Suite

To test the Transit/RT module, `cd` to the `transit` directory and run `make test`. The module will be recompiled and tested according to `test.c`.

### Test Structure

There are several layers within the framework. Here they are described from general to specific:

* `transit/test/test.c` is the test driver. When the Transit/RT module is compiled using the `TEST_TRANSIT` compiler directive, `main()` is located here.
  * `main()` has a setup function, `tr_setup_tests()`, which sets up the test suite.
  * Tests and test batches are called here.
  * `main()` also has a teardown function, `tr_finish_tests()`, which cleans up the test suite.
* *Test batches* are functions that act as collections of tests.
  * Each test batch begins with a setup function, `tr_setup_batch()`.
  * Tests and other batches can be called here.
  * Each test batch ends with a teardown function, `tr_finish_batch()', which acts as the return statement.
* *Tests* are functions that act as collections of assertions.
  * Each test is expected to return `NULL` at the end (unless an assertion returns otherwise).
  * Tests will run every assertion unless a skip (`tr_skip()`) or assertion failure occurs.
  * If an assertion fails, other assertions within that test will not be run, but future tests will.
* *Assertions* are specific checks to test the module.
  * There are many types of assertions (see below).
  * Each assertion has a message attached to describe what it means if the assertion fails.

### Writing Tests

Below is an example `main()`, test batch, passing test, and failing test. Example output is included.

    TR_TEST test_that_true_is_true () {
      tr_assert(1, "One is not true");
      return NULL;
    }

    TR_TEST test_that_false_is_true () {
      tr_assert(0, "Zero is not true");
      tr_assert(NULL, "NULL is not true");
    }

    TR_BATCH test_truth_values () {
      tr_setup_batch();
      tr_run_test(test_that_true_is_true);
      tr_run_test(test_that_false_is_true);
      tr_finish_batch();
    }

    int main (int argc, char **argv) {
      tr_setup_tests();
      tr_run_batch(test_truth_values);
      tr_finish_tests();
    }

The above creates the following output:

    Removing non-source files.
    Compiling src/argum.o.
    (...)
    Compiling test/test.o.
    Building executable "test_transit".
    Starting test suite.
    test_that_true_is_true: Pass
    test_that_false_is_true: Fail
      Zero is not true

    Summary | Tests: 2, Failures: 1

There are a few important things to note here:

* When `make test` is run, all compiled files are removed. Compilation is the first test!
* You can run the `test_transit` executable yourself, if you desire.
* When a test passes (i.e. none of its assertions fail), "Pass" is displayed beside the test name.
* Test names are flushed through the output buffer before the test itself is run. Thus, any error messages should be displayed beside their test names.
* If a test encounters a failed assertion (`tr_assert(0, "Zero is not true")`), the test terminates immediately. Note that the assertion labeled "NULL is not true" was not tested.
* Similarly, assertions are skipped if you use `tr_skip()`.

In an ideal world, tests would continue even in the event of a runtime error. Unfortunately, such error handling is not possible.

### Writing Assertions

Below is a comprehensive list of assertions you can use:

* `tr_assert(assertion, message)`: Tests the truth value of the given assertion, which is expected to be a boolean statement or value. If the test returns false, then the given message is returned as a failed assertion.
  * `tr_assert(1, "One is not true") #=> Pass`
  * `tr_assert(1 != 2, "One is equal to two") #=> Pass`
  * `tr_assert(func_that_returns_zero(), "Function returned zero") #=> Fail: Function returned zero`