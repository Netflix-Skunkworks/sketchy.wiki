Sketchy has partial test coverage.

To run tests, you must install nose:

```python
pip install nose
```

Next navigate to the root of Sketchy and run the following command:

```bash
nosetests tests.py:SketchApiTestCase
```

The test file uses the `config-test.py` configuration file.  You need to ensure Celery and your broker are running, as Celery is not mocked out.  