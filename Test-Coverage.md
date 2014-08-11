Sketchy has partial test coverage.

To run tests, you must install the development requirements:

```python
cd Sketchy/
source sketchenv/bin/activate
pip install -r dev_requirements.txt
```

Next navigate to the root of Sketchy and run the following command:

```bash
nosetests tests.py:SketchApiTestCase
```

The test file uses the `config-test.py` configuration file.  You need to ensure Celery and your broker are running, as Celery is not mocked out.  