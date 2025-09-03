<template>
  <div class="container my-5">
    <form class="card card-body d-flex flex-column gap-3 text-center" @submit.prevent="fetchWeatherData">
      <label for="city">City</label>
      <input type="text" id="city" class="form-control form-control-lg" placeholder="Enter city name" v-model="city" />  
      <small>Enter city name and get weather updates</small>
      <button type="submit" class="btn btn-primary btn-lg">Get Weather</button>
    </form>
  </div>
  <div class="container">
    <h1 class="text-center mb-4">
      <i class="bi bi-cloud-sun-fill me-2"></i>
      Weather Forecast
    </h1>
    <hr>
  <div class="weather-widget my-5">
    <!-- Loading State -->
    <div v-if="loading" class="text-center p-4">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading weather data...</span>
      </div>
      <p class="mt-2 text-muted">Fetching weather information...</p>
    </div>

    <!-- Error State -->
    <div v-else-if="error" class="alert alert-danger" role="alert">
      <i class="bi bi-exclamation-triangle-fill me-2"></i>
      Failed to load weather data. Please try again later.
    </div>

    <!-- Weather Data -->
    <div v-else-if="weatherData" class="weather-content">
      <!-- Current Weather Header -->
      <div class="current-weather bg-primary text-white rounded p-4 mb-3">
        <div class="d-flex gap-2">
          <div class="display-1">{{ getWeatherIcon(currentCondition.weatherCode) }}</div>
          <div class="row align-items-center w-100">
            <div class="col-md-8">
              <h2 class="mb-1">
                <i class="bi bi-geo-alt-fill"></i>
                {{ locationName }}
              </h2>
              <p class="mb-2 opacity-75">{{ currentCondition.localObsDateTime }}</p>
              <div class="d-flex align-items-center">
                <div class="temperature me-4">
                  <span class="display-4 fw-bold">{{ currentCondition.temp_C }}°C</span>
                  <small class="d-block">{{ currentCondition.temp_F }}°F</small>
                </div>
                <div class="weather-desc">
                  <h5 class="mb-1">{{ getWeatherIcon(currentCondition.weatherCode) }} {{
                    currentCondition.weatherDesc[0].value }}</h5>
                  <small>Feels like {{ currentCondition.FeelsLikeC }}°C</small>
                </div>
              </div>
            </div>
            <div class="col-md-4 text-end">
              <div class="weather-stats">
                <div class="stat-item mb-2">
                  <i class="bi bi-droplet-fill text-info"></i>
                  <span class="ms-1">{{ currentCondition.humidity }}% Humidity</span>
                </div>
                <div class="stat-item mb-2">
                  <i class="bi bi-wind text-light"></i>
                  <span class="ms-1">{{ currentCondition.windspeedKmph }} km/h {{ currentCondition.winddir16Point
                    }}</span>
                </div>
                <div class="stat-item">
                  <i class="bi bi-eye-fill text-warning"></i>
                  <span class="ms-1">{{ currentCondition.visibility }} km visibility</span>
                </div>
              </div>
            </div>
          </div>

        </div>

      </div>

      <!-- Weather Details Cards -->
      <div class="row mb-3">
        <div class="col-md-3 col-6 mb-3">
          <div class="card h-100 text-center">
            <div class="card-body">
              <i class="bi bi-thermometer-half text-danger fs-2"></i>
              <h6 class="card-title mt-2">Pressure</h6>
              <p class="card-text fw-bold">{{ currentCondition.pressure }} mb</p>
            </div>
          </div>
        </div>
        <div class="col-md-3 col-6 mb-3">
          <div class="card h-100 text-center">
            <div class="card-body">
              <i class="bi bi-sun-fill text-warning fs-2"></i>
              <h6 class="card-title mt-2">UV Index</h6>
              <p class="card-text fw-bold">{{ currentCondition.uvIndex }}</p>
            </div>
          </div>
        </div>
        <div class="col-md-3 col-6 mb-3">
          <div class="card h-100 text-center">
            <div class="card-body">
              <i class="bi bi-cloud-drizzle-fill text-primary fs-2"></i>
              <h6 class="card-title mt-2">Precipitation</h6>
              <p class="card-text fw-bold">{{ currentCondition.precipMM }} mm</p>
            </div>
          </div>
        </div>
        <div class="col-md-3 col-6 mb-3">
          <div class="card h-100 text-center">
            <div class="card-body">
              <i class="bi bi-cloud-fill text-secondary fs-2"></i>
              <h6 class="card-title mt-2">Cloud Cover</h6>
              <p class="card-text fw-bold">{{ currentCondition.cloudcover }}%</p>
            </div>
          </div>
        </div>
      </div>

      <!-- 3-Day Forecast -->
      <div class="forecast-section">
        <h4 class="mb-3">
          <i class="bi bi-calendar-week me-2"></i>
          3-Day Forecast
        </h4>
        <div class="row">
          <div v-for="(day, index) in weatherForecast" :key="index" class="col-md-4 mb-3">
            <div class="card">
              <div class="card-body">
                <h6 class="card-title">{{ formatDate(day.date) }}</h6>
                <div class="d-flex justify-content-between align-items-center">
                  <div class="forecast-temp">
                    <div class="fw-bold text-danger">{{ day.maxtempC }}°C</div>
                    <div class="text-muted">{{ day.mintempC }}°C</div>
                  </div>
                  <div class="forecast-icon fs-1">
                    {{ getWeatherIcon(day.hourly[4].weatherCode) }}
                  </div>
                </div>
                <div class="mt-2">
                  <small class="text-muted d-flex align-items-center">
                    <i class="bi bi-sun me-1"></i>
                    Sunrise: {{ day.astronomy[0].sunrise }}
                  </small>
                  <small class="text-muted d-flex align-items-center">
                    <i class="bi bi-moon me-1"></i>
                    Sunset: {{ day.astronomy[0].sunset }}
                  </small>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Hourly Forecast for Today -->
      <div class="hourly-section mt-4">
        <h4 class="mb-3">
          <i class="bi bi-clock me-2"></i>
          Today's Hourly Forecast
        </h4>
        <div class="row">
          <div v-for="(hour, index) in todayHourly" :key="index" class="col-md-3 col-4 mb-3">
            <div class="card text-center">
              <div class="card-body p-2">
                <small class="text-muted">{{ formatHour(hour.time) }}</small>
                <div class="fs-4 my-1">{{ getWeatherIcon(hour.weatherCode) }}</div>
                <div class="fw-bold">{{ hour.tempC }}°</div>
                <small class="text-muted">{{ hour.chanceofrain }}% rain</small>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
  </div>

  
</template>

<script>
export default {
  name: 'WeatherWidget',
  data() {
    return {
      city: '',
      weatherData: null,
      loading: false,
      error: false
    }
  },
  computed: {
    currentCondition() {
      return this.weatherData?.current_condition?.[0] || {};
    },
    locationName() {
      const area = this.weatherData?.nearest_area?.[0];
      if (area) {
        return `${area.areaName[0].value}, ${area.country[0].value}`;
      }
      return 'Current Location';
    },
    weatherForecast() {
      return this.weatherData?.weather?.slice(0, 3) || [];
    },
    todayHourly() {
      const today = this.weatherData?.weather?.[0]?.hourly || [];
      return today.filter((hour, index) => index % 2 === 0).slice(0, 6); // Show every 2nd hour, max 6
    }
  },
  methods: {
    async fetchWeatherData() {
      this.loading = true;
      this.error = false;

      try {
        const response = await fetch(`https://wttr.in/${this.city}?format=j1`);
        if (!response.ok) {
          throw new Error('Failed to fetch weather data');
        }
        this.weatherData = await response.json();
      } catch (err) {
        console.error('Weather fetch error:', err);
        this.error = true;
      } finally {
        this.loading = false;
      }
    },

    getWeatherIcon(weatherCode) {
      const weatherIcons = {
        113: '☀️', // Sunny/Clear
        116: '🌤️', // Partly cloudy
        119: '☁️', // Cloudy
        122: '☁️', // Overcast
        143: '🌫️', // Haze/Mist
        176: '🌦️', // Patchy rain possible
        179: '🌨️', // Patchy snow possible
        182: '🌧️', // Patchy sleet possible
        185: '🌧️', // Patchy freezing drizzle possible
        200: '⛈️', // Thundery outbreaks possible
        227: '🌨️', // Blowing snow
        230: '❄️', // Blizzard
        248: '🌫️', // Fog
        260: '🌫️', // Freezing fog
        263: '🌦️', // Patchy light drizzle
        266: '🌧️', // Light drizzle
        281: '🌧️', // Freezing drizzle
        284: '🌧️', // Heavy freezing drizzle
        293: '🌦️', // Patchy light rain
        296: '🌧️', // Light rain
        299: '🌦️', // Moderate rain at times
        302: '🌧️', // Moderate rain
        305: '🌧️', // Heavy rain at times
        308: '🌧️', // Heavy rain
        311: '🌧️', // Light freezing rain
        314: '🌧️', // Moderate or heavy freezing rain
        317: '🌨️', // Light sleet
        320: '🌨️', // Moderate or heavy sleet
        323: '🌨️', // Patchy light snow
        326: '❄️', // Light snow
        329: '🌨️', // Patchy moderate snow
        332: '❄️', // Moderate snow
        335: '🌨️', // Patchy heavy snow
        338: '❄️', // Heavy snow
        350: '🌧️', // Ice pellets
        353: '🌦️', // Light rain shower
        356: '🌧️', // Moderate or heavy rain shower
        359: '🌧️', // Torrential rain shower
        362: '🌨️', // Light sleet showers
        365: '🌨️', // Moderate or heavy sleet showers
        368: '🌨️', // Light snow showers
        371: '❄️', // Moderate or heavy snow showers
        374: '🌨️', // Light showers of ice pellets
        377: '🌨️', // Moderate or heavy showers of ice pellets
        386: '⛈️', // Patchy light rain with thunder
        389: '⛈️', // Moderate or heavy rain with thunder
        392: '⛈️', // Patchy light snow with thunder
        395: '⛈️'  // Moderate or heavy snow with thunder
      };

      return weatherIcons[weatherCode] || '🌤️';
    },

    formatDate(dateString) {
      const date = new Date(dateString);
      const today = new Date();
      const tomorrow = new Date(today);
      tomorrow.setDate(tomorrow.getDate() + 1);

      if (date.toDateString() === today.toDateString()) {
        return 'Today';
      } else if (date.toDateString() === tomorrow.toDateString()) {
        return 'Tomorrow';
      } else {
        return date.toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' });
      }
    },

    formatHour(timeString) {
      const hour = parseInt(timeString) / 100;
      if (hour === 0) return '12 AM';
      if (hour < 12) return `${hour} AM`;
      if (hour === 12) return '12 PM';
      return `${hour - 12} PM`;
    }
  },

  mounted() {
    this.fetchWeatherData();
  }
}
</script>

<style scoped>
.weather-widget {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.current-weather {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.temperature {
  line-height: 1;
}

.weather-stats .stat-item {
  font-size: 0.9rem;
}

.card {
  border: none;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease;
}

.card:hover {
  transform: translateY(-2px);
}

.forecast-temp {
  text-align: left;
}

.forecast-icon {
  opacity: 0.8;
}

.hourly-section .card {
  min-height: 120px;
}

@media (max-width: 768px) {
  .current-weather .display-4 {
    font-size: 2.5rem;
  }

  .weather-stats {
    margin-top: 1rem;
    text-align: left !important;
  }
}
</style>