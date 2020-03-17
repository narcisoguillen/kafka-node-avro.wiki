# Default 

By default this package will fetch the schemas against the registry on demand, it will fetch the latest version by the schema  `id` 
```
const Settings = {
  "kafka" : {
    "kafkaHost" : "localhost:9092"
  },
  "schema": {
    "registry" : "http://schemaregistry.example.com:8081"
  }
};
```
---

# Specify schema endpoints 
```
const Settings = {
  "kafka" : {
    "kafkaHost" : "localhost:9092"
  },
  "schema": {
    "registry" : "http://schemaregistry.example.com:8081",
    "endpoints" : {
      "byId"        : 'schemas/ids/{{id}}',
      "allVersions" : 'subjects/{{name}}-value/versions',
      "byVersion"   : 'subjects/{{name}}-value/versions/{{version}}'
    }
  }
};
```
---

# Specify schema alive endpoint
```
const Settings = {
  "kafka" : {
    "kafkaHost" : "localhost:9092"
  },
  "schema": {
    "registry" : "http://schemaregistry.example.com:8081"
  },
  "alive" : {
    "endpoint" : 'subjects'
  }
};
```
---

# Start with schema by name 

Fetch Schema on the [init](https://github.com/narcisoguillen/kafka-node-avro#init) mechanism by `name`.

It will fetch the latest version of `my.cool.topic` and **only** after being added to the schema pool it will resolve the [init](https://github.com/narcisoguillen/kafka-node-avro#init) promise. 
```
const Settings = {
  "kafka" : {
    "kafkaHost" : "localhost:9092"
  },
  "schema": {
    "registry" : "http://schemaregistry.example.com:8081",
    "topics"   : [{ "name" : "my.cool.topic" }]
  }
};
```
---
# Start with schema by id

Fetch Schema on the [init](https://github.com/narcisoguillen/kafka-node-avro#init) mechanism by `id`.

It will fetch the latest version and **only** after being added to the schema pool it will resolve the [init](https://github.com/narcisoguillen/kafka-node-avro#init) promise. 
```
const Settings = {
  "kafka" : {
    "kafkaHost" : "localhost:9092"
  },
  "schema": {
    "registry" : "http://schemaregistry.example.com:8081",
    "topics"   : [{ "id" : 1 }]
  }
};
```
---
# Start with schema by name and version 

Fetch Schema on the [init](https://github.com/narcisoguillen/kafka-node-avro#init) mechanism by `name` and specific `version`.

It will fetch `my.cool.topic` version `1` and **only** after being added to the schema pool it will resolve the [init](https://github.com/narcisoguillen/kafka-node-avro#init) promise. 
```
const Settings = {
  "kafka" : {
    "kafkaHost" : "localhost:9092"
  },
  "schema": {
    "registry" : "http://schemaregistry.example.com:8081",
    "topics"   : [{
      "name"    : "my.cool.topic",
      "version" : 1,
    }]
  }
};
```
---
# Start with schema by name, version and specify the key_fields

Fetch Schema on the [init](https://github.com/narcisoguillen/kafka-node-avro#init) mechanism by `name` , a specific `version`, and set the `key_fields`.

It will fetch `my.cool.topic` version `1` and **only** after being added to the schema pool it will resolve the [init](https://github.com/narcisoguillen/kafka-node-avro#init) promise. 

It will also set on the [send](https://github.com/narcisoguillen/kafka-node-avro#sendmessage) mechanism the `key` of `my.cool.topic` topic to be **message.foo/message.bar**
```
const Settings = {
  "kafka" : {
    "kafkaHost" : "localhost:9092"
  },
  "schema": {
    "registry" : "http://schemaregistry.example.com:8081",
    "topics"   : [{
      "name"       : "my.cool.topic",
      "version"    : 1,
      "key_fields" : ["foo", "bar"]
    }]
  }
};
```