This module will be responsible for acquiring the measurements from all the sensors using the API provided by the BSP. All the acquired measurements will be collected and used to calculate some form of average value of each sensor, which will be transmitted to the network.

The API for this module can be found in _sensors.h_ file.

# API

```c
typedef enum
{
    SENSOR_ID_AIR_QLT = 0,
    SENSOR_ID_AIR_QLT_MAX,
    SENSOR_ID_TEMP_AVG_EXTERNAL = 10,
    SENSOR_ID_TEMP_MAX_INTERNAL,
    SENSOR_ID_HUM_AVG_EXTERNAL = 20,
    SENSOR_ID_HUM_MAX_INTERNAL,
    SENSOR_ID_SOUND_LVL_AVG = 30,
    SENSOR_ID_SOUND_LVL_MAX
} sensor_id_t;

typedef enum
{
    SENSORS_OP_SUCCESS = 0,
    SENSORS_OP_FAIL = 1,
} sensors_op_result_t;

typedef enum io_context_keys config_key_t;

typedef void (*audit_event_cb_t)(void *userdata, uint8_t audit_type);

/**
 * @brief Initializes all the sensors that will be sampled
 *
 * @return sensors_op_result_t
 */
sensors_op_result_t UAIR_sensors_init(void);

/**
 * @brief Clears all the collected data for all sensors
 */
void UAIR_sensors_clear_measures(void);

/**
 * @brief Clears all the collected data for a specific sensor
 *
 * @param id sensor identifier
 */
void UAIR_sensors_clear_measures_id(sensor_id_t id);

/**
 * @brief Reads the current measure (based on collected data) of a specific sensor
 *
 * @param id sensor identifier
 * @param value read measure
 */
sensors_op_result_t UAIR_sensors_read_measure(sensor_id_t id, uint16_t* value);

/**
 * @brief Set config parameter
 *
 * @param key key for the affected parameter
 * @param value new value for the affected parameter
 */
void UAIR_sensors_set_config_param_uint8(config_key_t key, uint8_t value);

/**
 * @brief Set config parameter
 *
 * @param key key for the affected parameter
 * @param value new value for the affected parameter
 */
void UAIR_sensors_set_config_param_uint16(config_key_t key, uint16_t value);

/**
 * @brief Subscribe for audit events of all sensors
 *
 * @param cb callback to be invoked whenever an audit event is emmitted
 * @param value new value for the affected parameter
 */
void UAIR_sensors_audit_register_listener(void* userdata, audit_event_cb_t cb);

/**
 * @brief Subscribe for audit events of a specific sensor
 *
 * @param cb callback to be invoked whenever an audit event is emmitted
 * @param id sensor identifier
 */
void UAIR_sensors_audit_register_listener_id(void* userdata, audit_event_cb_t cb, sensor_id_t id);
```

The api provides the following functionality:
- initialisation control for the sampling process of each sensor
- manual reset of collected data for each sensor
- configuration support for each sensor (ex. sample resolution)
- audit support for each sensor

**(Note: Although the is an _API_ method to manually flush any collected data, this is also automatically done whenever the method UAIR_sensors_read_measure is invoked)**