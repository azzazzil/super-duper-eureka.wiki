## Message History Report

***

### Summary
This report shows for **one vehicle**, the message history with selected sensors data. Each row can have the following data:
- Vehicle: ignition, status, and speed.
- Device: imei, sim, serial, type, and model.
- Driver: name, email, mobile, and phone.
- Location: map location, address, current geofences.
- Sensors: for now, two sensors were added. Temperature and Door sensors. one or more of these sensors are being shown if the selected vehicle has the module. So, if a vehicle has a temperature sensor but no door sensor, the sensor tab will show only temperature option to be selected. A vehicle can have multiple sensors from the same type. So, multiple columns can be displayed for temperature/door sensors, one for every sensor.
- CANBUS: total fuel used (liters), engine RPM, engine temperature (c), total engine hours. This option is shown if the vehicle has the CANBUS module.

### Data Retrieval
Data retrieved for this report depend on the following query.
We first create a CTE to get the messages for the vehicle in the selected date range
```
WITH 
vehicle_messages AS
  (SELECT m.id,
          m.device_time,
          m.ignition,
          m.speed,
          m.location,
          m.device_id,
          m.driver_id
    FROM message AS m
    WHERE m.device_time BETWEEN :startTime AND :endTime
    AND m.vehicle_id = :vehicleId)
```
Then we create a CTE to get the temperature sensors attached to the vehicle. We get the vehicle-temperature sensor configuration id as the identifier for this attached sensor, the sensor type id, and its name.
```
vehicle_temperature_sensors AS
   (SELECT vtsc.id,
   	   type_id,
           name
    FROM vehicle_temperature_sensor_config vtsc,
         temperature_sensor_type tst
    WHERE vehicle_id = :vehicleId
      AND vtsc.type_id = tst.id )
```
Then we create a CTE to get all temperature sensors records for the vehicle based on the device time. For every one unique device time, there might be multiple temperature records for different temperature sensors. But we need to retrieve one temperature value at most for a device time. For that, we join the data as json object an retrieve it with the following structure:
- If a vehicle at some device time, has two temperature records for two different sensors, with the vehicle temperature config IDs {1, 2}, with the temperature values {21, 17}, the row will has the following temperature value:
> - {"1": 21, "2": 17}
```
vehicle_temperature_records AS
   (SELECT tr.device_time,
           jsonb_object_agg(vts.id, tr.temperature) AS temperature
   FROM vehicle_temperature_sensors vts
    JOIN temperature_record tr ON vts.type_id = tr.type_id
    AND tr.vehicle_id = :vehicleId
    WHERE tr.device_time BETWEEN :startTime AND :endTime
    GROUP BY tr.device_time)
```
After that we are retrieving all the door sensors attached to the vehicle. The content of this CTE is similar to the one with the temperature sensors.
```
vehicle_doors_sensors AS
    (SELECT vodc.id,
    	    type_id,
            name
     FROM vehicle_one_door_config vodc,
          door_type dt
     WHERE vehicle_id = :vehicleId
       AND vodc.type_id = dt.id )
```
Temperature sensors records are stored one by one, i.e., for every sensors and every device time there might be a record. Door sensors' records are not the same. A door record represents the period the door was opened (a time range - from/to times). First we need to get these records where the device time is between `from` and `to` times.
```
vehicle_doors_records_ranged AS
    vehicle_doors_records_detailed AS
    (SELECT vm.device_time,
            array_agg(vdrr.id) AS open_doors
     FROM vehicle_messages vm,
          vehicle_doors_records_ranged vdrr
     WHERE vm.device_time BETWEEN vdrr.from_date AND vdrr.to_date
     GROUP BY vm.device_time)
```
Now we have a list of time ranges where the door was opened. Based on it, for every device time in a time range where a door was open, we take the id of the vehicle-sensor config. Now, we have for every device time the ids of the vehicle-sensor configs that where open in that device time, but every device time can have multiple rows as every row is for a sensor, so we group these values based on the device time in an array. In result, if a vehicle has two door sensors (a and b), and for some device time they were both opened, the row for this device time will be [a, b].
```
vehicle_doors_records_detailed AS
    (SELECT vm.device_time,
            array_agg(vdrr.id) AS open_doors
     FROM vehicle_messages vm,
          vehicle_doors_records_ranged vdrr
     WHERE vm.device_time BETWEEN vdrr.from_date AND vdrr.to_date
     GROUP BY vm.device_time)
```
Moving to the geofences retrieval. For every message we need to get the geounits that the vehicle was in. We get all company geounits of `GEOFENCE` and `CIRCLE` types that the location of the vehicle is within. We use the function `ST_WITHIN` to check if the vehicle is in the geofence or not.
```
vehicle_geounits AS
   (SELECT vm.device_time,
           array_agg(g.name) AS geounits
    FROM vehicle_messages vm,
         geounit g
    WHERE g.id IN
        (SELECT g.id
         FROM geounit g
         where g.company_id = :companyId)
      AND g.UNIT_TYPE IN ('GEOFENCE',
                          'CIRCLE')
      AND ST_WITHIN(ST_SETSRID(vm."location", :srid), g.GEOM)
    GROUP BY vm.device_time)
```
Every vehicle has one CANBUS device, so canbus data can be retrieved for every message time immediately.
```
vehicle_canbus as (
  	SELECT cr.device_time,
  		CAST (cr.arguments->>'totalFuelUsed' AS DOUBLE PRECISION) AS total_fuel_used,
  		CAST (cr.arguments->>'engineRpm' AS INTEGER) AS engine_rpm,
  		CAST (cr.arguments->>'engineTemperature' AS INTEGER) AS engine_temperature,
  		CAST (cr.arguments->>'totalEngineHours' AS DOUBLE PRECISION) AS total_engine_hours
  	FROM canbus_record cr 
  	WHERE cr.vehicle_id = :vehicleId
  	AND cr.device_time BETWEEN :startTime AND :endTime
  )
```
The last part is collecting the data. We full join the sensors data, so if a sensor has a record where no position data are found, we take this sensor record.
```
SELECT vm.id,
       vm.device_time,
       v.license,
       vm.ignition,
       vm.speed,
       d.imei,
       d.sim,
       d.serial,
       d.type,
       d.version,
       (p.first_name || ' ' || p.last_name) AS driver_name,
       p.email as driver_email,
       p.mobile as driver_mobile,
       p.phone as driver_phone,
       st_astext(vm.location) AS address
         ,vc.total_fuel_used
         ,vc.engine_rpm
         ,vc.engine_temperature
         ,vc.total_engine_hours
        ,array_to_string(vg.geounits, ',') AS geounits
        ,CAST(vtr.temperature AS TEXT) AS temperature_values
        ,array_to_string(vdrd.open_doors, ',') AS open_doors
FROM vehicle_messages AS vm
LEFT JOIN device AS d ON vm.device_id = d.id
LEFT JOIN vehicle AS v ON v.vehicle_id = :vehicleId
LEFT JOIN person AS p ON vm.driver_id = p.id
 FULL JOIN vehicle_temperature_records AS vtr ON vm.device_time = vtr.device_time
 LEFT JOIN vehicle_geounits AS vg ON vm.device_time = vg.device_time
 FULL JOIN vehicle_doors_records_detailed AS vdrd ON vm.device_time = vdrd.device_time
 FULL JOIN vehicle_canbus AS vc ON vm.device_time = vc.device_time
ORDER BY vm.device_time asc
```