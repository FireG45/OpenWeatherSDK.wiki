Welcome to the OpenWeatherSDK documentation!

1. OpenWeatherSDK Documentation

   - [package io.github.fireg45.openweathersdk](#package-iogithubfireg45openweathersdk)
   - [public class OpenWeatherSDK](#public-class-openweathersdk)
   - [public static OpenWeatherSDK factory(String apiKey, OpenWeatherSDKMode mode)](#public-static-openweathersdk-factorystring-apikey-openweathersdkmode-mode)
   - [public void releaseSDKObject()](#public-void-releasesdkobject)
   - [public WeatherInfo getWeatherInfo(String cityName)](#public-weatherinfo-getweatherinfostring-cityname)
   - [public JSONObject getWeatherAsJsonObject(String cityName)](#public-jsonobject-getweatherasjsonobjectstring-cityname)
   - [public String getWeatherAsJsonString(String cityName)](#public-string-getweatherasjsonstringstring-cityname)
   - [private boolean weatherIsExpired(CachedWeather cachedWeather)](#private-boolean-weatherisexpiredcachedweather-cachedweather)
   - [private HttpRequest getRequest(String cityName)](#private-httprequest-getrequeststring-cityname)
   - [private WeatherInfo weatherRequestPolling(String cityName)](#private-weatherinfo-weatherrequestpollingstring-cityname)
   - [private WeatherInfo weatherRequestOnDemand(String city)](#private-weatherinfo-weatherrequestondemandstring-city)
   - [private WeatherInfo queryWeather(String cityName)](#private-weatherinfo-queryweatherstring-cityname)
   - [private WeatherInfo handleRequest(HttpRequest weatherRequest, String cityName)](#private-weatherinfo-handlerequesthttprequest-weatherrequest-string-cityname)
   - [private CachedWeather getCachedWeather(String cityName)](#private-cachedweather-getcachedweatherstring-cityname)
   - [private void cacheWeatherInfo(String city, WeatherInfo weatherInfo)](#private-void-cacheweatherinfostring-city-weatherinfo-weatherinfo)
   
2. OpenWeatherSDKMode Documentation

   - [package io.github.fireg45.openweathersdk](#package-iogithubfireg45openweathersdk)
   - [public enum OpenWeatherSDKMode](#public-enum-openweathersdkmode)
   - ON_DEMAND
   - POLLING

3. CachedWeather

   - [package io.github.fireg45.openweathersdk](#package-iogithubfireg45openweathersdk)
   - public class CachedWeather

4. Exceptions

   - [OpenWeatherSDKBadRequestException](#openweathersdkbadrequestexception)
   - [OpenWeatherSDKNotFoundException](#openweathersdknotfoundexception)
   - [OpenWeatherSDKServerException](#openweathersdkserverexception)
   - [OpenWeatherSDKTooManyRequestsException](#openweathersdktoomanyrequestsexception)
   - [OpenWeatherSDKUnauthorizedException](#openweathersdkunauthorizedexception)


# OpenWeatherSDK
# Documentation

## `package io.github.fireg45.openweathersdk`

The OpenWeatherSDK class provides functionality to retrieve weather information from the OpenWeatherMap API.

## `public class OpenWeatherSDK`

The OpenWeatherSDK class acts as interface for interacting with the OpenWeatherMap API.

## `public static OpenWeatherSDK factory(String apiKey, OpenWeatherSDKMode mode)`

Factory method to create or get (from pool) an instance of OpenWeatherSDK.

 * **Parameters:**
   * `apiKey` — The API key for accessing the OpenWeatherMap API.
   * `mode` — The mode of operation for the SDK. (Polling or On Demand)
 * **Returns:** An instance of OpenWeatherSDK.

## `public void releaseSDKObject()`

Releases the SDK object and removes it from the object pool.

## `public WeatherInfo getWeatherInfo(String cityName)`

Retrieves weather information for a specific city as a WeatherInfo object.

 * **Parameters:** `cityName` — The name of the city to retrieve weather info for.
 * **Returns:** WeatherInfo object containing weather information.

## `public JSONObject getWeatherAsJsonObject(String cityName)`

Retrieves weather information for a specific city as a JSONObject.

 * **Parameters:** `cityName` — The name of the city to retrieve weather info for.
 * **Returns:** Weather information as a JSONObject.

## `public String getWeatherAsJsonString(String cityName)`

Retrieves weather information for a specific city as a JSON string.

 * **Parameters:** `cityName` — The name of the city to retrieve weather info for.
 * **Returns:** Weather information as a JSON string.

## `private boolean weatherIsExpired(CachedWeather cachedWeather)`

Check if the cached weather information has expired.

 * **Parameters:** `cachedWeather` — The cached weather information.
 * **Returns:** True if the weather information has expired, false otherwise.

## `private HttpRequest getRequest(String cityName)`

Construct an HTTP request for the given city name.

 * **Parameters:** `cityName` — The name of the city for the weather request.
 * **Returns:** HttpRequest object for the city weather request.

## `private WeatherInfo weatherRequestPolling(String cityName)`

Perform a weather request in polling mode for the given city.

 * **Parameters:** `cityName` — The name of the city for the weather request.
 * **Returns:** WeatherInfo object containing weather information.

## `private WeatherInfo weatherRequestOnDemand(String city)`

Perform a weather request on-demand for the city.

 * **Parameters:** `city` — The name of the city for the weather request.
 * **Returns:** WeatherInfo object containing weather information.

## `private WeatherInfo queryWeather(String cityName)`

Query the weather information from the API for the given city.

 * **Parameters:** `cityName` — The name of the city for the weather query.
 * **Returns:** WeatherInfo object containing weather information.

## `private WeatherInfo handleRequest(HttpRequest weatherRequest, String cityName)`

Handle the HTTP request for weather information retrieval.

 * **Parameters:**
   * `weatherRequest` — The HttpRequest object for the weather request.
   * `cityName` — The name of the city for the weather request.
 * **Returns:** WeatherInfo object containing weather information.

## `private CachedWeather getCachedWeather(String cityName)`

Get the cached weather information for the given city.

 * **Parameters:** `cityName` — The name of the city for cached weather retrieval.
 * **Returns:** CachedWeather object containing cached weather information.

## `private void cacheWeatherInfo(String city, WeatherInfo weatherInfo)`

Cache the weather information for the city.

 * **Parameters:**
   * `city` — The name of the city for caching weather information.
   * `weatherInfo` — The WeatherInfo object to cache.

# OpenWeatherSDKMode
# Documentation

## `package io.github.fireg45.openweathersdk`

An enumeration representing the mode of operation for the OpenWeatherSDK.

## `public enum OpenWeatherSDKMode`

Enum defining the modes of operation for the OpenWeatherSDK.

## `ON_DEMAND,`

Represents the on-demand mode where weather information is retrieved only when requested.

## `POLLING }`

Represents the polling mode where weather information is retrieved for all cached cities.

# CachedWeather

package io.github.fireg45.openweathersdk;

import lombok.Data;
import io.github.fireg45.openweathersdk.dto.WeatherInfo;

/**
 * Represents a cached weather information along with timestamp.
 */
@Data
public class CachedWeather {
    private WeatherInfo weatherInfo;
    private long timestampInMillis;

    /**
     * Constructs a new CachedWeather object with the provided WeatherInfo.
     *
     * @param weatherInfo The weather information to be cached.
     */
    public CachedWeather(WeatherInfo weatherInfo) {
        this.weatherInfo = weatherInfo;
        timestampInMillis = System.currentTimeMillis();
    }
}

# Exceptions

## OpenWeatherSDKBadRequestException

# Documentation

## `public class OpenWeatherSDKBadRequestException extends RuntimeException`

Exception thrown when a bad request is made to the OpenWeatherSDK.

## `public OpenWeatherSDKBadRequestException(String message)`

Constructs a new OpenWeatherSDKBadRequestException with the specified detail message.

 * **Parameters:** `message` — The detail message.

## OpenWeatherSDKNotFoundException

# Documentation

## `public class OpenWeatherSDKNotFoundException extends RuntimeException`

Exception thrown when the OpenWeatherSDK resource is not found.

## `public OpenWeatherSDKNotFoundException(String message)`

Constructs a new OpenWeatherSDKNotFoundException with the specified detail message.

 * **Parameters:** `message` — The detail message.

## OpenWeatherSDKServerException

# Documentation

## `public class OpenWeatherSDKServerException extends RuntimeException`

Exception thrown when the OpenWeatherSDK encounters a server-side error.

## `public OpenWeatherSDKServerException(String message)`

Constructs a new OpenWeatherSDKServerException with the specified detail message.

 * **Parameters:** `message` — The detail message.

## OpenWeatherSDKTooManyRequestsException

# Documentation

## `public class OpenWeatherSDKTooManyRequestsException extends RuntimeException`

Exception thrown when the OpenWeatherSDK encounters too many requests error.

## `public OpenWeatherSDKTooManyRequestsException(String message)`

Constructs a new OpenWeatherSDKTooManyRequestsException with the specified detail message.

 * **Parameters:** `message` — The detail message.

## OpenWeatherSDKUnauthorizedException

# Documentation

## `public class OpenWeatherSDKUnauthorizedException extends RuntimeException`

Exception thrown when the OpenWeatherSDK encounters an unauthorized request.

## `public OpenWeatherSDKUnauthorizedException(String message)`

Constructs a new OpenWeatherSDKUnauthorizedException with the specified detail message.

 * **Parameters:** `message` — The detail message.
