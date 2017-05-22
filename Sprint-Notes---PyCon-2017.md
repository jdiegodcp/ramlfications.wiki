Notes for [freddrake](https://github.com/freddrake) and I during sprints for PyCon 2017


### Example/s

* need to know if we're `!include something.json` because:
    * don't know *what* data type (name) it is, and therefore get an unhashable value for RAML_DATA_TYPES
    * maybe need to parse external json/xml/raml/yaml included objects right after loading
        * per file-type validation
        * assert additional `properties` etc are not defined
        