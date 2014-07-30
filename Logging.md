Sketchy supports two application loggers: `sketchy_logger` and `celery_logger` which are defined in the `sketchy/logger.py` file.  

The Sketchy log will contain errors for non-celery related errors.  The Celery log file will contain all task based error messages related to celery.  The Celery logger is also configured to log to the Celery console for debug purposes.  

Eventually more verbose logging options will be available for debug mode.  