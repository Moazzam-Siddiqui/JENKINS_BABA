# Jenkins Python CI/CD Demo

This dependency-free project demonstrates a complete Jenkins pipeline for a
small Python command-line calculator.

## Run locally

    python3 app.py add 12 8
    python3 app.py divide 20 4

## Run the tests

    python3 -m unittest discover -s tests -p 'test_*.py' -v

Expected smoke-test output:

    Result: 20
