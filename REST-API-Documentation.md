# Response Time Measurement API

This API allows the Raspberry Pi Pico to upload user response time data to Firebase after collecting data from a game.

---

## Base URL

All API requests are made to the following base URL: https://ec463-miniproject-28784-default-rtdb.firebaseio.com/response_times.json

## Endpoint

### POST `/response_times.json`
Uploads user response time data to Firebase.

- **Method:** POST
- **Headers:** `Content-Type: application/json`

#### Request Body Example:
```json
{
  "average_response_time": 300,
  "min_response_time": 150,
  "max_response_time": 450,
  "score": 0.9,
  "misses": 1,
  "timestamps": [300, 150, 450]
}

Functions

connect_to_wifi()

Connects the Raspberry Pi Pico to WiFi using provided credentials.

scorer(t: list[int | None])

Processes the response time data and uploads it to Firebase.

	•	Uploads: JSON data containing average_response_time, min_response_time, max_response_time, score, misses, and timestamps.

Example Upload Code:

def scorer(t: list[int | None]) -> None:
    data = {
        "average_response_time": sum(t_good) / len(t_good) if t_good else None,
        "min_response_time": min(t_good) if t_good else None,
        "max_response_time": max(t_good) if t_good else None,
        "score": len(t_good) / len(t),
        "misses": t.count(None),
        "timestamps": t
    }
    try:
        response = urequests.post(database_api_url, headers={"Content-Type": "application/json"}, data=json.dumps(data))
        response.close()
    except Exception as e:
        print(f"Failed to upload to Firebase: {e}")

Error Handling

If data upload fails, the system prints the error message.
except Exception as e:
    print(f"Failed to upload to Firebase: {e}")