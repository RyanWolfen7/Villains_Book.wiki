**SOP for Reviewing Code**

1. Spot check code on GitHub:
     - Kick-back if there are any obvious errors
2. Fetch the branch under view:
     - Run rspec and check tests are passing and the test coverage is high (80% min)
     - Run rubocop and fix any linting issues using ``rubocop -a ``
     - Load server and manually test the application
     - When satisfied notify the team that reviewed it
3. Merge with master branch and let rest of team know master has been updated
4. Update Waffle

