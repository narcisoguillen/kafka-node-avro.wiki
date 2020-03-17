This is what we get back after **init**

```javascript
KafkaAvro.init(Settings).then( Mechanisms => {
    // ..
} , error => {
  // ..
});
```

# `Mechanisms.schemas`
This is the [schema pool](https://github.com/narcisoguillen/kafka-node-avro/wiki/core.SchemaPool)

# `Mechanisms.send`
Send a message to a topic
```javascript
Mechanisms.send = function(){
  // logic
};
```

# `Mechanisms.addConsumer`
Create a new consumer
```javascript
Mechanisms.addConsumer = function(){
  // logic
};
```

# `Mechanisms.addProducer`
Create a new producer
```javascript
Mechanisms.addProducer = function(){
  // logic
};
```