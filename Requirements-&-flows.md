# Requirements
## MVP
### First-time usage (FTU)
- A user get a first-time-usage walkthrough of the application.
   - The FTU tells the user about all core features currently implemented in the app.
   - The user can skip the FTU.
   - The user gets an empty household with default configuration after completing or skipping the FTU.
   - The user is guided to the homescreen after completing or skipping the FTU.
   - The user automatically sees the FTU only once after installing the application.
   - After completing or skipping the FTU for the first time, the user is prompted to configure their household.
- The user can re-trigger the FTU from the settings.

### Household
- A household holds a name, configuration data, a list of plants and a care schedule.
   - Configuration data exists out of: 
      - Amount of sunlight.
      - Air quality.
      - Humidity.
   - A household can have up to 100 plants.
   - A household has one care schedule.
- A user gets an empty household with a default configuration.
  - Name: "My household".
  - Sunlight = average, air quality = average (AQI), humidity = 77%.
  - 0 Plants.
  - Empty care schedule.
- A user can navigate to the household overview to see their household.
   - The household overview displays the name of the household.
   - The household overview displays the plants in the household.
   - The user can edit their household from the household view. 
- A user can edit their household.
- A user can delete their household.
- A user can ask for suggestions for new plants based on their household configuration. 

### Plants
- A user can add a plant to their household by uploading an image of it. 
   - The app will generate its data by using image classification.
- A user can add a plant to their household by manually inputting its data.
- A user can add a plant to their household by searching for it.
  - Plants can be search for by name.
  - Plants can be filtered to match household configuration.
  - Plants can be filtered for watering frequency.
- A plant holds the following data: 
   - Common name.
   - Scientific name.
   - (Optional) nickname.
   - Picture.
   - Watering frequency.
   - Description.
   - Care taking instructions. 

### Care schedule
- A user can generate a care schedule for their household.
   - A user can select what plants should be taking into consideration for the care schedule when generating it.
   - Local weather data is taken into consideration. 
- A user can navigate to their household's care schedule.
   - The care schedule is presented in a calendar-like format.
- A user can edit their care schedule by selecting or deselecting plants.
- A user can export their care schedule to their calendar via .ical format.
- A user can turn on reminder notifications for their household's care schedule. 

# User flows