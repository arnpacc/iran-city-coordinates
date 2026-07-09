# iran-city-coordinates
A highly accurate JSON dataset of latitude and longitude coordinates for cities across Iran, verified from reliable sources.


# Iran City Coordinates

A comprehensive and highly accurate JSON dataset of Iranian provinces and cities, including verified geographic coordinates (latitude and longitude).

The dataset is designed for GIS, mapping, geolocation, navigation, and software development.

## Features

* 🇮🇷 Covers all provinces and cities in Iran
* 📍 Highly accurate latitude and longitude coordinates
* ✅ Verified using reliable real-world sources
* 📦 Lightweight and easy-to-use JSON format
* 🏷️ Province slug and telephone area code included

## Data Structure

```json
{
  "province": "Ardabil",
  "slug": "ardabil",
  "latitude": 38.48532760,
  "longitude": 47.89112090,
  "calling_code": "045",
  "cities": [
    {
      "name": "Ardabil",
      "latitude": 38.2402,
      "longitude": 48.2908
    },
    {
      "name": "Parsabad",
      "latitude": 39.6462,
      "longitude": 47.9186
    }
  ]
}
```

## Fields

| Field                | Description                      |
| -------------------- | -------------------------------- |
| `province`           | Province name (Persian)          |
| `slug`               | URL-friendly province identifier |
| `latitude`           | Province center latitude         |
| `longitude`          | Province center longitude        |
| `calling_code`       | Province telephone area code     |
| `cities`             | List of cities in the province   |
| `cities[].name`      | City name (Persian)              |
| `cities[].latitude`  | City latitude                    |
| `cities[].longitude` | City longitude                   |

## Use Cases

* GIS applications
* Maps and navigation
* Geolocation services
* Mobile and web applications
* Data analysis
* Research projects

## License

This project is licensed under the MIT License.
