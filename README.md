# Next-Stop-Next-Home
In my application, I used 8 different APIs:

Open-Meteo Geocoding API: used to search for different cities and retrieve information such as population, country, region, coordinates and time zone.
Unsplash API: used to retrieve images of different cities.
Open-Meteo Historical Weather API: used to retrieve historical weather data from 2016 to 2025, which I use in my own algorithm to calculate climate patterns.
Geoapify API: used to retrieve information about different facilities and attractions, such as hospitals, schools, kindergartens, museums, restaurants and parks.
REST Countries API: used to retrieve general information about different countries, such as population, capital, languages, currency and geographical location.
World Bank API: used to retrieve different country statistics, such as inflation, unemployment, GDP, population growth and other indicators.
Apify (Numbeo Scraper): used to retrieve information about the cost of living and different expenses in a specific city.
Frankfurter API: used to retrieve currency exchange rates and convert prices into different currencies when comparing cities.
About my application

In my application, you can find a place where you might want to live. The main idea is to combine different types of information in one application, so users do not have to search for everything separately.

Below I go through each element one by one:

Home Page
On the home page, you can see a search bar, a questionnaire, and a section where you can discover popular cities, which I manually selected. The questionnaire allows users to find their ideal city based on their personal preferences, such as climate, language, geographical location, population size and important facilities.

For this feature, I developed my own recommendation algorithm, where each category has a different weight. Based on the user's answers, the algorithm calculates a matching score for each available city and shows the best match and two alternative cities.

image image image
Explore Page
The second page is the Explore page. You can get there by clicking the search button on the home page or simply clicking Explore in the navigation bar. When you search for a city, the application retrieves information about different cities using the Open-Meteo Geocoding API and retrieves images using the Unsplash API.

The search results show the city's name, country, region and population. You can click on a specific city card, and it will redirect you to a page with more detailed information about that city.

image image image
City Details Page
This page shows detailed information about a specific city. At first, it shows images of the city and a city overview with some basic information, such as population, country, region and time zone.

Then, it shows climate patterns using my own algorithm to process historical weather data. I retrieve weather data for 10 years, from 2016 to 2025, and calculate different climate statistics, such as average temperature, rainy and snowy days, sunshine hours, precipitation and monthly temperatures. After that, there is a facilities and attractions section where you can check different important facilities, such as hospitals, schools, kindergartens, universities, museums, restaurants, parks and others. The application retrieves facilities within a 5 km radius of the city's coordinates.

Then, it shows country information, including some basic information such as capital, languages, population, currency, government type and others. Lastly, it shows country statistics, which include 18 different indicators divided into the following categories:

Economy and employment
Finance and taxation
Healthcare and safety
Education and infrastructure
Demographics
Some of the indicators include inflation, unemployment, total reserves, GDP per capita, life expectancy, access to electricity and population growth. I think those indicators are especially important when a person is trying to find a new city to live.

image image image image image image
About country section:

image image image image
Compare Cities Page
There is also a Compare Cities page, where you can search for two different cities and retrieve information about their cost of living.

The information is displayed in a side-by-side table, showing different expenses in both cities, such as groceries, restaurants, transportation, accommodation and utilities. It is also possible to change the currency, so users can compare prices in the same currency instead of comparing prices in different local currencies.

image  image image image image
Saved Cities Page
There is also a Saved Cities page, where you can see all your previously saved cities. To save a city, users need to create an account or log in. Each user has their own list of saved cities, which is stored in the database. Users can also remove cities from their saved list or click on a saved city to see more detailed information about it.

image image
A user can also conduct a questionnaire to find their ideal city.
image image image image image image image
If user is not logged in they can not see their ideal city

image
But after they log in the top-3 picks appearing for them: image image

Log in/Log out/Register
image image
My application supports mobile Below, there are images of mobile version of my app.
image image image image image image image

Technologies Used

For my frontend, I used React with TypeScript, Vite, React Router and CSS. I also used SurveyJS to create the questionnaire. For my backend, I used Ruby on Rails and SQLite to store information about users, saved cities and candidate cities for the recommendation algorithm.

How to run my application

Install the required technologies
Ruby
Bundler
Node.js and npm
SQLite
Set up API keys
Create a .env file inside the backend folder and add your API keys: UNSPLASH_ACCESS_KEY, GEOAPIFY_API_KEY, REST_COUNTRIES_API_KEY, APIFY_API_TOKEN

Run the backend
cd backend bundle install bin/rails db:prepare bin/rails server

Run the frontend In a separate terminal run this
cd frontend npm install npm run dev

Ambition

For the ambition part of my project, I implemented 8 APIs in total. My main goal was not only to retrieve information from different APIs but also to process and combine the data that it makes sense for users and will be convenient to navigate. I also developed my own weather analysis algorithm that processes 10 years of historical weather data, calculates climate statistics and generates a weather description. Moreover, I made a survey using an external library SurveyJS that users can take, and based on their answers, my recommendation algorithm will find their ideal city out of 10 predefined cities. Another feature was a cost-of-living comparison between two cities, with the ability to convert prices into different currencies.
