DATABASE 415 Final Project – Phase1

(1) Team member 
•	Da Chen (dchen78)
•	Xiaoxiao Liu (xliu91)

(2) Domain:
      China Regional Air Pollution and Potential Major Causes
•	Real-time
•	Historical 
•	(Forecast)
•	Geographical comparisons
•	Influencing Factors (Major)
o	Wind Dispersion
o	Precipitation 
o	Topography
o	Number of automobile ownership
o	Number of local factories
o	Holidays

We hope through this database, we can provide real-time data of air quality for different cities in China. China’s air quality has been a long-discussing topic yet without many definitive conclusions. While collecting and displaying visualized rea-time data on air quality, our website also has functionalities such as historical comparison, city comparison, and searching for peak value. Following the mainstream method, we assume the level of pollutant PM2.5 can stand for haze level.

In addition to solely focusing on air quality, we will also provide some basic analytical relationship between air pollution levels and the commonly-believed factors: natural environment, source of emission and human behavior. 

For the natural environment aspect, we collect and display data related to wind condition, humidity, precipitation, temperature, air pressure and landform for each city. For emission source, we take two indexes to briefly represent the emission level of pollutant: the number of car ownership and number of factories in different cities.  Human behavior is a more controversial area in terms of effect on air pollution such as haze. We plan to only tentatively compare air pollution variation between workdays and holidays, during which usually more automobiles are used, and more emissions exists.

(3) Answer what questions (15 min)
•	How’s the air quality for now in different cities
•	How’s air quality changed in the past given time
•	The hourly forecasting of air quality for each city 
•	In the given time, the cities with the highest and the lowest air pollution 
•	Find the cities whose air qualities is in the level of a given range (ex ‘mid-level’)
•	The proportion of days over the year a city is polluted in a certain level
•	Which city has the most number of hazy days throughout the year
•	In the history of existing data, which city has the highest haze index
•	For each haze level, which cities has the most number of hazy days of that level
•	For each hour (or one certain hour of a day), the air quality index and wind speed 
•	For each hour (or one certain hour of a day), the air quality index and humidity 
•	For each hour (or one certain hour of a day), the air quality index and precipitation 
•	For each hour (or one certain hour of a day), the air quality index and air pressure
•	For each hour (or one certain hour of a day), the air quality index and temperature 
•	In which landform(s) the air pollution is more serious
•	What is the relationship between factory number and average AQI
•	What is the relationship between number of automobiles and average AQI
•	In which holiday(s), the air pollution is more serious

(4) Relation data model
	(relationships see attachment: Relational Table)

Schemas
•	City
City_code
City_name
Province
Longitude
Latitude

•	Pollution
City_name
Date
Time
Quality
Pm2_5
Pm2_5_24
AQI
Primary_pollutant

•	Pm2_5_level
Level
StartNum

•	Wind
City_name
Date
Time
Speed

•	Humidity
City_name
Date
Time
Humidity

•	Precipitation
City_name
Date
Time
precipitation

•	Air pressure
City_name
Date
Time
Air_Pressure

•	Temperature
City_name
Date
Time
Temperature

•	City_topography
City_name
Landform

•	NumberOfCarOwnership
City_name
Year
CarNumber

•	NumberOfFactories
City_name
Year
Factories

•	Festival
Date
Festival_Name

(5) SQL
	(see in attachment: phase1-sql)

(6) Data Source
	API 
•	City Air Quality API (Real-time synchronization):
http://pm25.in/
•	City Weather API (Real-time synchronization): http://openweathermap.org
•	Festival API:
https://www.timeanddate.com/holidays/
Dataset
•	City -landform:
http://data.stats.gov.cn/search.htm?s=%E5%9C%B0%E5%BD%A2
•	City-automobile ownership
http://data.stats.gov.cn/easyquery.htm?cn=C01&zb=A0G0I&sj=2014
•	City-factory amount
http://data.stats.gov.cn/search.htm?s=%E5%B7%A5%E5%8E%82%E6%95%B0%E9%87%8F

(7) Reports
      We will display visualized data with diagrams and graphs
•	Data visualization: E-CHARTS (tool) 
o	Bar graphs/Histograms
o	Pie charts
o	Line graphs
o	Maps
o	Thermodynamic diagrams

 (8) Advanced topics
      We plan to focus on the following advanced topics:
•	Advanced GUI using E-charts
•	Real-time data synchronization through online APIs
•	(JDBC/Distributed System…)
The data visualization and real-time data synchronization will be or main features.


(9) Database platform
Platform: 5.7 MySQL Community Server (GPL) on gradx server
(Intel(R) Xeon(R) CPU E5-2420 0 @ 1.90GHz; 32G memory)
	

