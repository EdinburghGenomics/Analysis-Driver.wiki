This project has two test suites: unit tests and integration tests.

## Unit tests
These are located in `Analysis-Driver/tests`, and are run using Pytest:

    $ path/to/python_env/bin/pip install -r Analysis-Driver/requirements.txt
    $ path/to/python_env/bin/py.test Analysis-Driver/tests

## Integration tests
These are end-to-end tests where the pipeline is run on test input data and observed outputs are compared with expected values. These are also run via Pytest, however some additional infrastructure needs to be set up as well.

### Testing environment
This should be identical to setting up a production environment, with the exception of the Lims. This should include:
- input/output data directories for runs and samples
- any desired logging and notifications
- configurations for executor, Fastq-Filterer, ncbi_cache and pipeline QC
- locations of third-party software dependencies
- reference genomes

For more information, see Analysis-Driver/etc/example_analysisdriver.yaml

No Lims or relevant configurations are required because the integration tests patch all of the pipeline's interactions with `egcg_core.clarity`.

### Test data
Output data will always depend on input data, so ideally we would have some standard input data for these tests. Unfortunately, our test data is too big to publish (even our trimmed-down run input data is over 6Gb). To generate test data, we recommend the following:

- take a BCL dataset from a HiSeqX run and trim it down to contain only the first tile for each cycle/lane (see [this gist](https://gist.github.com/mwhamgenomics/5f4d843e01a8b3d119b24d5089e64cc0))
- run the pipeline's demultiplexing on this data to generate fastqs, which can then be used as input data for the pipeline's sample processing


### Rest API
The pipeline should have configurations for the Rest API as normal, however the Rest API and its underlying database should be set up from scratch each time the tests are run. We recommend using Docker images.

#### Docker images
Our first image is for the Rest API's NoSQL database. This is simply the official `mongo` image set up with some test data. The test data should contain the correct run elements marked as 'useable', so that the demultiplexing pipeline can pick up the 'run' test data.

The Rest API itself is a little more elaborate. It sets up a Python interpreter and a configured instance of EdinburghGenomics/Reporting-App with an apiuser and port 4999 exposed.

These two images should be run on the same Docker network so the Rest API can access the database:
    $ docker run -d --name egcg-staging-database --net=analysis_driver_integration integration_test_database
    $ docker run -d --name egcg-reporting-app --net=analysis_driver_integration egcg_reporting_app

The Rest API image relies on the database container having the name 'egcg-staging-database'. It is advisable to have determined names for the containers in any case so they can be stopped and removed after the tests have been run.

One final detail is to find the IP address of the Rest API container (this cannot be determined before running the image):
    $ docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <rest_api_container_id>

This should return the container's IP address, which should be used as the Rest API's hostname in the pipeline config file.

### Running the integration test
The integration test's running environment is now ready. Firstly, there should be a config file containing a notification config and some expected output data:

    # integration_test.yaml
    notification:
        mailhost: <hostname>
        port: <post>
        sender: <sender_email>
        recipients: [<recipient_email>]
        email_template: /path/to/report.html

    demultiplexing:
        md5s:
            sample_1_R1.fastq.gz: <md5sum>
            # ...
    bcbio:
        md5s:
            filename.txt: <md5sum>
            # ...
        qc:
            rest_api_field: <bam_reads>
            # ...

For more information on writing the config, see references to `integration_cfg` in Analysis-Driver/integration_tests/integration_test.py.

With the above Docker containers running, the tests can now be run with:
    PYTHONPATH=path/to/Analysis-Driver ANALYSISDRIVERCONFIG=path/to/analysisdriver.yaml INTEGRATIONCONFIG=path/to/integration_test.yaml path/to/python Analysis-Driver/integration_tests/integration_test.py

This will patch the pipeline's Lims component, run each test function, check for expected output data, and produce an email report:

    Analysis Driver integration test

    Pipeline test finished. Start time: 04/01/2017 12:23:16, finish time: 04/01/2017 16:05:53. Pytest output:
    ============================= test session starts ==============================
    platform linux -- Python 3.4.4, pytest-3.0.5, py-1.4.31, pluggy-0.4.0
    rootdir: integration_tests, inifile: 
    collected 2 items

    Analysis-Driver/integration_tests/integration_test.py ..

    ========================= 2 passed in 13356.41 seconds =========================


### Future developments
- The steps involved in setting up the integration tests are complicated, but can be automated further. We have our own scripts for setting up tests, and intend to push these to the repository.
- Not all of the pipeline is yet tested, and we intend to add to the integration tests in the future.
