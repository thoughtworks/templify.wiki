#### JSON
To make replacements in JSON files, you should use a similar XML configuration, but instead of using XPath, you should use JSONPath.
* `file:` Relative path to the JSON file from the project root.
* `query:` Within the placeholders tag, provide the JASONpath for the JSON file attribute that needs to be changed.
* `name:` It is the value that will be placed for the specified query field.

Usage example:
* Config
```yaml
mappings:
  - file: jsons/my_json.xml
    placeholders:
      - query: $['name']
        name: Cookiecutter.name
      - query: $['age']
        name: Cookiecutter.age
```
- Before:
```json
{
    "name": "David",
    "age": 30,
    "address": {
        "street": "123 Main St",
        "city": "New York",
        "state": "NY",
        "zip": "10001",
        "name": "David House"
    },
    "hobbies": [
        "Football",
        "Cooking",
        "Swimming"
    ],
    "languages": {
        "French": "Beginner",
        "German": "Intermediate",
        "Spanish": "Advanced"
    }
}
```
 - Expected result after running Cookie-Cutter Templater:
 ```json
 {
    "name": {{Cookiecutter.name}},
    "age": {{Cookiecutter.age}},
    "address": {
        "street": "123 Main St",
        "city": "New York",
        "state": "NY",
        "zip": "10001",
        "name": "David House"
    },
    "hobbies": [
        "Football",
        "Cooking",
        "Swimming"
    ],
    "languages": {
        "French": "Beginner",
        "German": "Intermediate",
        "Spanish": "Advanced"
    }
}
```