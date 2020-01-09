# conMqttPass.h

### void mqtt_connect_message(uint8_t *, char *, char *, char *);
Implemented as : void mqtt_connect_message(uint8_t * mqtt_message, char * client_id, char * username,  char * password ).
This function prepares the message (character array) needed to establish an MQTT connection.

 
### void mqtt_publish_message(uint8_t *, char *, char *);
Implemented as : void mqtt_publish_message(uint8_t * mqtt_message, char * topic, char * message).
This function prepares the value need to be transmitted in MQTT format.

### void mqtt_disconnect_message(uint8_t *);
Implemented as : void mqtt_disconnect_message(uint8_t * mqtt_message).
This function prepares the MQTT disconnect message.
