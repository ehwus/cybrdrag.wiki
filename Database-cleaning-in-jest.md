We had an issue with async functions resulting in the database not dropping in time before the next test was run. This resulted in a different expected result.

We needed to use 'resolve' in the test, to ensure that it's being resolved inside the test before moving on.

Here's an article which gave us some help: [resolve](https://dev.to/paulasantamaria/testing-with-jest-async-await-314e)