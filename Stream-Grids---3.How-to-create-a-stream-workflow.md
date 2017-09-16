The following steps are involved in building a Stream Workflow:

### Source Configuration
This section allows the user to define the sources for the Streaming data. The supported sources currently are Kafka, Kinesis, MQTT, RabbitMQ, S3, Socket, Twitter.

Under Stream Jobs tab, click on 'Source Configuration'. This lists down all the existing connections defined so far. To create a new connection, follow these steps:
Click on Create Connection button.

![source_connections](https://github.com/sriharshaboda/openbdre.documentation/blob/master/source%20connections.JPG)

Choose a source from the dropdown view:

![source_dropdown](https://github.com/sriharshaboda/openbdre.documentation/blob/master/source%20dropdown.JPG)

Provide the source related configuration and click on 'Create Connection'

![kafka_properties](https://github.com/sriharshaboda/openbdre.documentation/blob/master/kafka%20properties.JPG)

This adds the connection to the list of connections displayed earlier.


### Message Configuration

This section allows the user to define the format and schema(fields and their datatypes) of the data that will be received from the streams. Each message created by the user will be tied to a Source configuration created in the earlier step. Supported formats are XML, JSON, Delimited, Avro, Regex, Fixed Width. User can also choose from an existing set of templates(Apache logs, Write Ahead logs, Twitter tweets etc). These templates internally contain the format and schema definition and user can easily add/remove/change the data fields/data types defined by the template.

Nested fields are also supported in JSON and XML formats. The following images illustrate the steps to define a JSON message and link it to the Kafka Source Configuration created above.

1) Select a source configuration and corresponding topic on the left side of the screen.

![msg_wizard_1](https://github.com/sriharshaboda/openbdre.documentation/blob/master/msg_wizard_1.JPG)

2) On the right side of the screen, provide the necessary input like Message Name (person_details), Use default Message (No), Message format (JSON).

![msg_wizard_1a](https://github.com/sriharshaboda/openbdre.documentation/blob/master/msg_wizard_1a.JPG)

3) Click 'next' to navigate to the next screen of the wizard. And upload a [sample.json](https://github.com/sriharshaboda/openbdre.documentation/blob/master/sample.json) and click on Upload file button.

![msg_wizard_2](https://github.com/sriharshaboda/openbdre.documentation/blob/master/msg_wizard_2.JPG)

4) Click 'next' to navigate to the next screen of the wizard, it shows a list of all the fields and their datatypes are automatically inferred. You can add/modify/remove the fields or their datatypes using the edit, add new record and trash buttons.

![msg_wizard_3](https://github.com/sriharshaboda/openbdre.documentation/blob/master/msg_wizard_3.JPG)



### Sink Configuration

This section allows the user to define the target for the Streaming data. Data would go through all the configured transformations and finally be persisted to a persistent store.
Under Stream Jobs tab, click on 'Sink Configuration'. This lists down all the existing connections defined so far. To create a new connection, follow these steps:
Click on Create Connection button.

![persistent_store](https://github.com/sriharshaboda/openbdre.documentation/blob/master/persistent_store.png)

Choose a persistent store/sink from the dropdown view:

![persistent_store_2](https://github.com/sriharshaboda/openbdre.documentation/blob/master/persistent_store_2.png)

Provide the sink related configuration and click on 'Create Connection'

![persistent_store_2a](https://github.com/sriharshaboda/openbdre.documentation/blob/master/persistent_store_2a.png)

This adds the connection to the list of connections displayed earlier.

You can repeat the same process for configuring an emitter also.

### Workflow Creation

Now we have created all the prerequisites needed to create a simple workflow. (1 source, 1 message, 1 persistent store). Let's create a simple workflow now. To do the same, click on 'Create Workflow' under 'Stream Jobs' tab.

![workflow_1](https://github.com/sriharshaboda/openbdre.documentation/blob/master/workflow_1.png)

You will be redirected to a grid, where you can drag and drop source/transformation/emitter/persistent store operators and join them.

![workflow_2](https://github.com/sriharshaboda/openbdre.documentation/blob/master/workflow_2.png)

Choose one of each source(Kafka)/transformation(Filter)/persistent store(Hive).

![workflow_3](https://github.com/sriharshaboda/openbdre.documentation/blob/master/workflow_3.png)

Now link the operators.

![workflow_4](https://github.com/sriharshaboda/openbdre.documentation/blob/master/workflow_4.png)

Double click on the source now to configure it. Choose the message you created earlier to link this source with the message.

![workflow_5](https://github.com/sriharshaboda/openbdre.documentation/blob/master/workflow_5.png)

Now double click on the Filter node, to configure the filter criterion, as shown below. Click save.

![workflow_6](https://github.com/sriharshaboda/openbdre.documentation/blob/master/workflow_6.png)

Now double click on the Persistent Store node to configure it and choose the corresponding connection we created and related configuration.Click save.

![workflow_6a](https://github.com/sriharshaboda/openbdre.documentation/blob/master/workflow_6a.png)

Now we have setup our workflow. Click on Actions->Go to Workflow page. This will redirect to a dashboard containing all stream workflows created in the cluster so far.

![workflow_7](https://github.com/sriharshaboda/openbdre.documentation/blob/master/workflow_7.png)

Similarly we can create workflows with complexity varying from above example to a workflow containing multiple sources/transformations/persistent stores. A few examples of complex workflows can look like this:

![lta_1](https://github.com/sriharshaboda/openbdre.documentation/blob/master/lta_1.png)

![bts_1](https://github.com/sriharshaboda/openbdre.documentation/blob/master/bts_1.png)


