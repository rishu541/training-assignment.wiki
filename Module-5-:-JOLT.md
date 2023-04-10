## JOLT

JOLT stands for **JsOn Language Transform**

Jolt is a Java-based JSON to JSON transformation library that is used to transform JSON data from one structure to another. It provides a set of transformation specifications that can be used to map and manipulate JSON data in a declarative way.


### What is JSON?

JSON (JavaScript Object Notation) is a lightweight, text-based data interchange format. It is used to represent data objects in a structured way that can be easily parsed and manipulated by software programs. JSON is often used as an alternative to XML because it is more concise, easier to read, and can be parsed more quickly.

JSON data is made up of key-value pairs, which are enclosed in curly braces and separated by commas. The keys are strings, and the values can be strings, numbers, Boolean values, arrays, or other JSON objects. The data can be nested, with objects containing other objects, and arrays containing other arrays or objects.

Example of JSON representation

```json
{
  "key": "value"
}
```

### WHY JOLT

Jolt is particularly useful in situations where JSON data needs to be transformed into a different format or structure, such as when integrating with external systems or preparing data for consumption by downstream systems. It provides a way to define complex transformation logic in a simple, human-readable format that can be easily modified and maintained over time.


### Advantages and Disadvantages of JOLT

**jq**

jq is a command-line tool for processing and transforming JSON data. It provides a simple, powerful, and flexible way to manipulate JSON data from the command line, and can be used in a variety of scenarios where JSON data needs to be transformed in real-time.

**JSONPath**

JSONPath is a query language for JSON data that allows you to extract data from JSON documents. It is similar to XPath, which is used to query XML documents. JSONPath uses a dot notation syntax to navigate through the JSON data and extract the required data.

JSONPath can be used in a variety of programming languages, including Java, JavaScript, and Python. It is particularly useful when working with JSON data in RESTful web services and APIs.

**JsonSurfer**

JsonSurfer is a Java-based library that provides a simple and efficient way to extract data from JSON documents. It is built on top of Jackson, which is a popular Java-based JSON processing library.

JsonSurfer uses a streaming approach to parse JSON data, which allows it to handle large JSON documents efficiently without consuming too much memory. It provides a simple API that allows you to extract data from JSON documents using JSONPath expressions.

### Operation available in JOLT

Here is a list of operations available in JOLT:

#### **shift**

The shift operation is one of the most commonly used operations in Jolt. It allows you to restructure JSON data by shifting data from one location to another.

**Example of shift :**

input.json

```json
"user":{
    "name" : "Rishabh",
    "gmail" : "rishabh@gmail.com"
    }
```

spec.json

```json
[
  {
    "operation": "shift"
    "spec": {
      "client": {
        "firstName": "user.name",
        "email": "user.gmail"
      }
    }
  }
]
```

output.json

```json
{
  "user": {
    "firstName": "Rishabh",
    "email": "rishabh@gmail.com"
  }
}
```

`input.json` contains the JSON data that needs to be transformed. In this case, the JSON data contains a single object with two key-value pairs.

`spec.json` contains the transformation specification that defines how the JSON data should be transformed. In this case, the transformation specification contains a single shift operation that specifies that the value of the firstName key should be copied from the name key, and the value of the email key should be copied from the gmail key.

`output.json` contains the transformed JSON data. In this case, the transformed JSON data contains a single object with two key-value pairs.

`.dot` notation is used to specify the path to the source and destination keys. The source key is specified on the left side of the colon, and the destination key is specified on the right side of the colon.

### **default**

The default operation is used to set a default value for a key if the key is not present in the JSON data.

**Example of default :**

input.json

```json
{
  "user": {
    "name": "Rishabh"
  }
}
```

spec.json

```json
[
  {
    "operation": "default",
    "spec": {
      "user": {
        "email": "rishu@gmail.com"
      }
    }
  }
]
```

output.json

```json
{
  "user": {
    "name": "Rishabh",
    "email": "rishu@gmail.com"
  }
}
```

### **remove**

The remove operation is used to remove a key from the JSON data.

**Example of remove :**

input.json

```json
{
  "user": {
    "name": "Rishabh",
    "email": "rishu@gmail.com"
  }
}
```

spec.json

```json
{
  "operation": "remove",
  "spec": {
    "user": {
      "email": ""
    }
  }
}
```

output.json

```json
{
  "user": {
    "name": "Rishabh"
  }
}
```


### **cardinality**

The cardinality operation is used to transform JSON data into a different format. It is similar to the shift operation, but it allows you to specify a destination key that contains an array of values.

**Example of cardinality :**

input.json

```json
{
  "user": {
    "name": "Rishabh",
    "email": "rishu@gmail.com"
  }
}
```

spec.json

```json
[
  {
    "operation": "cardinality",
    "spec": {
      "user": {
        "*": {
          "name": "user[].name",
          "email": "user[].email"
        }
      }
    }
  }
]
```

output.json

```json
{
  "user": [
    {
      "name": "Rishabh",
      "email": "rishu@gmail.com"
    }
  ]
}
```

### **modify-default-beta**

The modify-default-beta operation is used to set a default value for a key if the key is not present in the JSON data. It is similar to the default operation, but it allows you to specify a default value using a function.

**Example of modify-default-beta :**

input.json

```json
{
  "user": {
    "name": "Rishabh"
  }
}
```

spec.json

```json
[
  {
    "operation": "modify-default-beta",
    "spec": {
      "user": {
        "email": "=concat('rishu', '@gmail.com')"
      }
    }
  }
]
```

output.json

```json
{
  "user": {
    "name": "Rishabh",
    "email": "rishu@gmail.com"
  }
}
```

### **modify-overwrite-beta**

The modify-overwrite-beta operation is used to modify the value of a key in the JSON data. It is similar to the shift operation, but it allows you to specify a function that will be used to modify the value of the key.

**Example of modify-overwrite-beta :**

input.json

```json
{
  "user": {
    "name": "Rishabh",
    "email": ""
  }
}
```

spec.json

```json
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "user": {
        "email": "=concat('rishu', '@gmail.com')"
      }
    }
  }
]
```

output.json

```json
{
  "user": {
    "name": "Rishabh",
    "email": "rishu@gmail.com"
  }
}
```

|                  | modify-default-beta | modify-overwrite-beta          |
| ---------------- | ------------------- | ------------------------------ |
| Field Exists     | ❌(no change)      | Field value changed to new one |
| Field Not Exists | New field created   | New field created              |


### **sort**

The sort operation is used to sort the values of an array.

**Example of sort :**

input.json

```json
{
  "user": [
    {
      "name": "Rishabh",
      "email": "rishu@gmail.com"
    },
    {
      "name": "Adi",
      "email": "adi@gmail.com"
    }
  ]
}
```

spec.josn

```json
[
  {
    "operation": "sort",
    "spec": {}
  }
]
```

output.json

```json
{
  "user": [
    {
      "name": "Adi",
      "email": "adi@gmail.com"
    },
    {
      "name": "Rishabh",
      "email": "rishu@gmail.com"
    }
  ]
}
```


### LHS AND RHS operations

The LHS and RHS operations are used to specify the source and destination keys in the transformation specification.

### **LHS**

The LHS operation is used to specify the source key in the transformation specification.

**RHS**

The RHS operation is used to specify the destination key in the transformation specification.

All the JSON content before `:` will be LHS and after `:` will be RHS.

One wildcard can have different functions depending on its use **(LHS e RHS)**, in addition, we can combine different wildcards in the same transformation.


### Wildcards in JOLT

### **\***

The \* wildcard is used to match any key in the JSON data.

In a json object which consists n numbers of key-value pairs, the **\*** wildcard will match all the keys.

### **\$**

References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.

### **\#**

If used in LHS, it has the function of entering values ​​manually in the output JSON.

In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

### **\@**

References the value of a field or object contained in the input JSON, but has different effects depending on its usage.

It is used in both LHS and RHS.

### **\$**

References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.

It is only used in the LHS.
