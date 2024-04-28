List the current progress made in the project (must be kept up to date, as the project progresses.

`import json
from datetime import datetime

class WeatherSensor:
    def __init__(self, sensor_id):
        self.sensor_id = sensor_id

    def collect_data(self):
        # Simulate collecting data from the sensor
        # Replace this with actual data collection logic
        data = {
            "temperature": 25.5,
            "humidity": 60,
            "tvoc": 300,
            "pressure": 1013.25,
            "timestamp": str(datetime.now())
        }
        return data

def synchronize_data(sensor_data):
    synced_data = {}
    reference_time = None

    for sensor_id, data in sensor_data.items():
        timestamp = datetime.strptime(data["timestamp"], "%Y-%m-%d %H:%M:%S.%f")

        if reference_time is None:
            reference_time = timestamp
            time_offset = 0
        else:
            time_offset = (timestamp - reference_time).total_seconds()

        synced_data[timestamp.isoformat()] = {
            "sensor_id": sensor_id,
            "time_offset": time_offset,
            "data": data
        }

    return synced_data

if __name__ == "__main__":
    # Simulating sensor data
    sensor1 = WeatherSensor("sensor1")
    sensor2 = WeatherSensor("sensor2")
    sensor3 = WeatherSensor("sensor3")

    sensor_data = {
        "sensor1": sensor1.collect_data(),
        "sensor2": sensor2.collect_data(),
        "sensor3": sensor3.collect_data()
    }

    # Synchronize sensor data
    synced_data = synchronize_data(sensor_data)

    # Output synchronized data
    print(json.dumps(synced_data, indent=2))`
