# `core.Client.connect`
function use to create kafka client
```javascript
Client.connect = function(){
  return new Promise(function(resolve, reject){
    let client = new kafkaNode.KafkaClient(Settings.kafka);

    client.on('ready', ready => { return resolve(client); });
    client.on('error', reject);
  });
};
```