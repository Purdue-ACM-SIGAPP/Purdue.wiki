This is the overall class design for the dining menus portion of the application. Starting at the "bottom".

# Data

### DiningUpdaterService

**Unimplemented**. The eventual goal of this service will be to call the tasks to download data and cache data every 12-24 hours so the user never has to see a loading screen.

### GetAllDiningMenusTask (and others)

These tasks have the sole purpose of downloading data from Purdue's API and returning that data through a callback interface. They will also return an exception (error) if something went wrong during the download and JSON parse.

### DiningData

This is the API layer which the UI uses to get the data. This class (does and will) manage storing in-memory caches of the data the first time they are accessed, as well as accessing a persistent storage layer when it is implemented for second tier caching, and finally accessing the Tasks to provide the data if all else fails.