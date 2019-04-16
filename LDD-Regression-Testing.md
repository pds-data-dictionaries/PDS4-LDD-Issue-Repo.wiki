# Overview
Local Data Dictionary (LDD) stewards are expected to provide example labels that can be used for regression testing LDDs delivered for release. The number and complexity of examples developed are dependent upon the dictionary steward and what is determined to be a high-priority or is thought to be something that are critical to the dictionary. The following page describes some examples of regression tests as well as where/how these files should be provided to PDS Engineering Node to complete that testing.

* [Regression Test Data](#regression-test-data)
 * [Directory Layout](#directory-layout)
* [Delivery to EN](#delivery-to-en)

# Regression Test Data
Regression tests should be made up of PDS4 example products that either successfully or unsuccessfully validate using the [PDS Validate Tool](https://pds.nasa.gov/tools/about/validate/).

## Directory Layout
Regression tests files should be maintained in a directory structure as follows:
```
PDS4_SP_1100_1000_test/
├── fail/
│   ├── SP-Test1-VALID.log
│   ├── SP-Test1-VALID.xml
│   ├── SP-Test2-VALID.log
│   └── SP-Test2-VALID.xml
└── valid/
    ├── SP-Test1-VALID.xml
    └── SP-Test2-VALID.xml
```
where:
* `PDS4_SP_1100_1000_test` - this top level directory should be named using the format `PDS4_<namespace_id>_<IM_version>_<LDD_version>_test`
* `fail` - directory containing PDS4 XML labels that will fail validation against delivered dictionaries. Output from Validate Tool should go into .log files in order to compare output from EN Validate execution.
* `valid` - directory containing PDS4 XML labels that will complete successful validation against delivered dictionaries.

# Delivery to EN
The LDD Steward should deliver a ZIP of the top level directory following the format `PDS4_<namespace_id>_<IM_version>_<LDD_version>_test.zip` to the [PDS EN](mailto:pds_operator@jpl.nasa.gov).
