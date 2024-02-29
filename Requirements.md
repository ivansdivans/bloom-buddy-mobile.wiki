# Requirements
## MVP
### First-time usage (FTU)
- A user get a first-time-usage walkthrough of the application.
   - The FTU tells the user about all core features currently implemented in the app.
   - The user can skip the FTU.
   - The user gets an empty household with default configuration after completing or skipping the FTU.
   - The user is guided to the household screen after completing or skipping the FTU.
   - The user automatically sees the FTU only once after installing the application.
   - After completing or skipping the FTU for the first time, the user is prompted to configure their household.
- The user can re-trigger the FTU from the settings.

### Household
- A household holds a name, configuration data, a list of plants and a care schedule.
   - Configuration data exists out of: 
      - Amount of sunlight.
      - Air quality.
      - Humidity.
      - Average temperature. 
   - A household can have up to 5 plants.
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

### Plants
- A user can add a plant to their household by uploading or taking an image of it. 
   - The user can add a plant with an image-taking view.
      - The image-taking view provides feedback on how to position the camera on-screen.
   - The app will derive its data by using image classification.
- A user can add a plant to their household by manually inputting its data.
- A plant holds the following data: 
   - Common name.
   - Scientific name.
   - (Optional) nickname.
   - Location in household (north/east/south/west).
   - Picture.
   - Watering frequency.
   - Description.
   - Desired temperature.
   - Care intensity (very easy/easy/medium/hard/very hard).
   - Care taking instructions. 
   - Health status.

### Care schedule
- A user can generate a care schedule for their household.
   - A user can select what plants should be taking into consideration for the care schedule when generating it.
   - Local weather data is taken into consideration. 
- A user can navigate to their household's care schedule.
   - The care schedule is presented in a calendar-like format.
   - The care schedule has daily to-do items.
   - The days in the care schedule are colored from red to green, based on care-taking progress.
- A user can check and uncheck to-do items on the daily care-taking list.
- A user is prompted "How is your plant doing?" after each week of taking care of a plant on a per-plant basis. 
   - The user is prompted to edit the plant's health status.
   - The care schedule is updated when actual health status differs from stored health status.

## Future requirements
### Account management
- A user can create an account to track their progress and household.
   - An account exists out of an email address and a password.
      - The email address has to be unique.
      - The password needs to have between 8 and 32 characters and at least one special character.
- A user can log into their account to load their progress and household.
- A user can change their password.
- A user can delete their account. 

### First time usage (FTU)

### Household
- A user can ask for suggestions for new plants based on their household configuration. 

### Plants
- A user can see a plant's special features. These special features are:
   - Pet friendliness.
   - Bloom frequency.
   - (Length of) needles.
- A user can add a plant to their household by searching for it.
  - Plants can be search for by name.
  - Plants can be filtered to match household configuration.
  - Plants can be filtered for care intensity.

### Care schedule
- A user can see when to replant/repot a plant in their household's care schedule.
   - When to replant/repot is based on the plant's growth rate. 
- A user can edit their care schedule by selecting or deselecting plants.
- A user can export their care schedule to their calendar via .ical format.
- A user can turn on reminder notifications for their household's care schedule. 
- A user can see how much time is required to take care of a plant per day.

### Chat bot
- A user can interact with their plant via a chat interface. 

### Care taking help
- A user can navigate to a map view to see all plant/gardening stores in their area.