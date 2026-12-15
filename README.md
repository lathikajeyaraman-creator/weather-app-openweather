# weather-app-openweather
import os
import requests


def get_weather(city, api_key):
    current_url = "https://api.openweathermap.org/data/2.5/weather"
    params = {"q": city, "appid": api_key, "units": "metric"}

    response = requests.get(current_url, params=params)
    if response.status_code != 200:
        print(f"Error: Could not retrieve data for '{city}'. Check the city name or API key.")
        return

    data = response.json()
    temp = data["main"]["temp"]
    feels_like = data["main"]["feels_like"]
    humidity = data["main"]["humidity"]
    description = data["weather"][0]["description"].capitalize()

    print(f"\n--- Current Weather in {data['name']}, {data['sys']['country']} ---")
    print(f"Condition   : {description}")
    print(f"Temperature : {temp}°C (Feels like {feels_like}°C)")
    print(f"Humidity    : {humidity}%")

    forecast_url = "https://api.openweathermap.org/data/2.5/forecast"
    forecast_res = requests.get(forecast_url, params=params)

    if forecast_res.status_code == 200:
        forecast_data = forecast_res.json()
        print("\n--- Upcoming Forecast (Next 5 Days at 12:00 PM) ---")
        for item in forecast_data["list"]:
            if "12:00:00" in item["dt_txt"]:
                date = item["dt_txt"].split(" ")[0]
                f_temp = item["main"]["temp"]
                f_hum = item["main"]["humidity"]
                f_desc = item["weather"][0]["description"].capitalize()
                print(f"{date} | {f_temp}°C | Humidity: {f_hum}% | {f_desc}")


if __name__ == "__main__":
    API_KEY = os.getenv("OPENWEATHER_API_KEY") or "YOUR_OPENWEATHER_API_KEY"
    city_name = input("Enter city name: ").strip()
    if city_name:
        get_weather(city_name, API_KEY)
    else:
        print("City name cannot be empty.")
